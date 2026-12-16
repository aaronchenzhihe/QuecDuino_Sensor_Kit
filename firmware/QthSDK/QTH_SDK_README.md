# QuecPython Qth SDK 通用使用说明

Qth SDK 用于让 QuecPython 设备接入移远云，完成设备连接、物模型数据交互等操作。本指南适用于采用 `from usr import Qth` 形式的 SDK；具体接口、返回值、事件和支持的固件可能随 SDK 版本变化，请以实际版本文档为准。

> 文中的属性 ID、类型和数值只是示例，必须替换为**自己产品的物模型**。`cloud_config.json` 是本文示例的应用配置文件，并非 SDK 固定要求。

## 1. 接入准备

1. 在移远云创建产品、设备和物模型，记录产品的 Product Key（PK）和 Product Secret（PS）。
2. 确认模组、QuecPython 固件和 Qth SDK 版本相互兼容；蜂窝网络设备需确认 SIM 卡及数据业务可用。
3. 将完整 SDK 上传到设备的 `/usr/Qth/`，保持原有目录结构，包括 `__init__.mpy` 和其他 SDK 文件。`.mpy` 文件可能依赖固件版本，不能保证跨版本通用。
4. 将应用脚本及其配置文件上传到 `/usr/`，按固件和工具支持的方式运行。

典型目录：

```text
/usr/
├── Qth/
│   ├── __init__.mpy
│   └── 其他 SDK 文件
├── cloud_config.json
└── qth_demo.py
```

使用 SDK 前，确保网络已可用。连接云端还需要服务器地址和产品凭据正确；如需专用 APN，按对应模组、固件和 SDK 文档配置。

## 2. 准备配置

下面是应用自行约定的 JSON 格式。将实际参数填写到设备的 `/usr/cloud_config.json`：

```json
{
  "QTH_PRODUCT_KEY": "<产品 PK>",
  "QTH_PRODUCT_SECRET": "<产品 PS>",
  "QTH_SERVER": ""
}
```

`QTH_SERVER` 为空时，下面的示例不调用 `setServer`，使用 SDK 的默认服务器设置；若产品需要指定服务器，填写对应地址。**不要将真实密钥写入示例、公开仓库或日志。**

## 3. 连接与上报示例

创建应用脚本，例如 `/usr/qth_demo.py`。本例假设云端已创建 **ID 为 1、类型为浮点数**的属性，并使用模式 `1`；请按实际物模型和 SDK 版本调整。

```python
import ujson
import utime
from usr import Qth


def on_device_event(event, result):
    print("[QTH] event={}, result={}".format(event, result))


def main():
    with open("/usr/cloud_config.json", "r") as f:
        cfg = ujson.loads(f.read())

    pk = cfg["QTH_PRODUCT_KEY"]
    ps = cfg["QTH_PRODUCT_SECRET"]
    if not pk or not ps or pk.startswith("<") or ps.startswith("<"):
        raise ValueError("请先填写产品 PK 和 PS")

    # 网络应已就绪；初始化成功不等于云端已经连接。
    if not Qth.init():
        raise RuntimeError("Qth.init 失败")
    if not Qth.setProductInfo(pk, ps):
        raise RuntimeError("Qth.setProductInfo 失败")

    cb_result = Qth.setEventCb({"devEvent": on_device_event})
    print("[QTH] 注册回调结果:", cb_result)

    server = cfg.get("QTH_SERVER", "")
    if server and not Qth.setServer(server):
        raise RuntimeError("Qth.setServer 失败")
    if not Qth.start():
        print("[QTH] start 未返回成功，请检查 SDK 日志和连接事件")

    started = utime.ticks_ms()
    while not Qth.state():
        if utime.ticks_diff(utime.ticks_ms(), started) >= 60000:
            print("[QTH] 等待连接超时")
            return
        utime.sleep_ms(1000)

    # 示例会向真实设备上报，请确认测试数据和物模型 ID 正确。
    payload = {1: 25.5}
    accepted = Qth.sendTsl(1, payload)
    print("[QTH] 上报提交结果:", accepted)


main()
```

在设备串口工具中运行（`example.exec` 由所用调试工具提供）：

```python
example.exec('/usr/qth_demo.py')
```

示例只发送一次，不实现定时重发或离线缓存。**提交成功不等于云平台已确认入库**：还需按 SDK 的回执机制以及云端设备/属性记录核实。重复运行前，先停止原应用，避免多个脚本同时初始化或操作 SDK。

## 4. 主要接口

以下接口及调用形式可在文末官方接口存根或官方示例中找到。实际返回值、有效参数和调用顺序以当前使用的 SDK 版本为准。

| 接口 | 用途 |
| --- | --- |
| `Qth.init()` | 初始化 SDK |
| `Qth.setProductInfo(pk, ps)` | 设置产品 PK、PS |
| `Qth.setServer(url)` | 配置服务器地址，可按平台要求使用 |
| `Qth.setEventCb(event_dict)` | 注册设备事件、物模型数据等回调 |
| `Qth.start()` / `Qth.stop()` | 启动 / 停止连接 |
| `Qth.state()` | 查询设备连接状态 |
| `Qth.sendTsl(mode, value)` | 提交物模型数据，`value` 按物模型 ID 组织 |
| `Qth.sendTrans(mode, value)` | 透传数据 |
| `Qth.ackTsl(mode, value, pkgId)` | 响应物模型读取请求 |
| `Qth.ackTslServer(mode, serverId, value, pkgId)` | 响应服务请求 |
| `Qth.otaRequest()` / `Qth.otaAction(action)` | OTA 请求与处理操作 |

`mode`、OTA 操作值及不同回调的参数和响应要求**不是通用常量**，不要直接套用其他产品的值。具体查阅对应版本文档；尤其应区分初始化返回、连接状态、发送提交结果和平台回执。

## 5. 接收物模型数据

官方示例使用 `recvTsl` 回调接收物模型数据，使用 `readTsl` 处理读取请求。以下为接口形式示例；必须先核对产品物模型、属性的读写权限和 SDK 版本：

```python
def on_device_event(event, result):
    print("[QTH] event={}, result={}".format(event, result))


def on_recv_tsl(values):
    print("[QTH] 收到物模型数据:", values)
    # 根据产品物模型检查 ID、类型和取值后执行对应操作。


def on_read_tsl(ids, pkg_id):
    values = {}
    for prop_id in ids:
        if prop_id == 1:          # 示例：属性 1 的当前值
            values[prop_id] = 25.5
    result = Qth.ackTsl(1, values, pkg_id)
    print("[QTH] 读取响应提交结果:", result)


# 在 Qth.start() 之前，将需要的回调一起注册。
Qth.setEventCb({
    "devEvent": on_device_event,
    "recvTsl": on_recv_tsl,
    "readTsl": on_read_tsl
})
```

此片段接续第 3 节的 `from usr import Qth` 和初始化流程；将其注册替换原来的单一 `devEvent` 注册，不要直接在运行中的连接上重复初始化。`ids` 和 `pkg_id` 的具体语义、异常处理及如何响应不支持的 ID，应按所用 SDK 文档和产品要求实现。不要在回调内执行耗时工作；实际业务动作及安全校验由应用自行实现。

OTA、透传和服务调用的完整流程因产品、固件及 SDK 版本而异。不要未经验证就调用 `otaAction` 或直接执行云端下发的数据，应先确认认证、权限、参数和升级策略。

## 6. 故障排查

| 现象 | 检查方向 |
| --- | --- |
| 无法导入 `Qth` | SDK 目录和模块是否完整、上传位置是否正确、`.mpy` 与固件是否兼容 |
| 初始化或设置失败 | 配置文件路径、JSON、PK/PS、服务器地址；查看 SDK 具体返回值和异常 |
| 长时间未连接 | SIM 卡、网络注册、数据业务、DNS、服务器可达性、产品与设备状态；检查 SDK 事件日志 |
| 提交失败 | 先查连接状态，再核对 SDK 版本、发送模式、物模型 ID、数据类型和取值范围 |
| 提交成功但平台无数据 | 核对目标设备、产品物模型与权限、SDK 回执及平台消息记录；提交成功不代表入库成功 |
| 收不到下发数据 | 检查回调是否在启动前注册、云端目标设备、属性权限、网络连接及实际 SDK 回调格式 |

排查时请保留错误码、时间和版本信息，但不要公开 PK、PS 等敏感内容。

## 7. 参考资料

- [QuecPython 官方 Sensorhub 的 Qth 使用示例](https://iot-cloud-docs.quectelcn.com/document/quecPythonSpeediness02)
- [Qth SDK API 文档入口](https://iot-cloud-docs.quectelcn.com/document/quecPythonSpeediness01)
