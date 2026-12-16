# QuecPython Qth SDK Guide

The Qth SDK connects QuecPython devices to Quectel Cloud for device connectivity and Thing Model data exchange. This guide covers SDK versions imported with `from usr import Qth`. APIs, return values, events, and supported firmware may vary; consult the documentation for your SDK version.

> Property IDs, types, and values below are examples. Replace them with those defined in **your product's Thing Model**. The example `cloud_config.json` is an application configuration file, not an SDK requirement.

## 1. Prerequisites

1. Create a product, device, and Thing Model in Quectel Cloud. Record the product's Product Key (PK) and Product Secret (PS).
2. Verify that the module, QuecPython firmware, and Qth SDK versions are compatible. For cellular devices, ensure the SIM and data service are available.
3. Upload the complete SDK to `/usr/Qth/`, preserving its structure, including `__init__.mpy` and the other SDK files. `.mpy` compatibility may depend on the firmware version.
4. Upload the application script and its configuration to `/usr/`, then run it using a method supported by your firmware and development tool.

Typical device layout:

```text
/usr/
├── Qth/
│   ├── __init__.mpy
│   └── other SDK files
├── cloud_config.json
└── qth_demo.py
```

Ensure network connectivity is available before using the SDK. Cloud access also requires the correct server address and product credentials. If a dedicated APN is required, configure it according to your module, firmware, and SDK documentation.

## 2. Configuration

The following JSON format is defined by this example application. Enter your actual parameters in `/usr/cloud_config.json`:

```json
{
  "QTH_PRODUCT_KEY": "<product PK>",
  "QTH_PRODUCT_SECRET": "<product PS>",
  "QTH_SERVER": ""
}
```

When `QTH_SERVER` is empty, the example does not call `setServer` and uses the SDK's default server settings. If your product requires a specific server, provide its address. **Never put real secrets in examples, public repositories, or logs.**

## 3. Connect and Report Data

Create an application script, for example `/usr/qth_demo.py`. This example assumes the cloud Thing Model has a **floating-point property with ID 1** and uses mode `1`; adjust both for your product and SDK version.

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
        raise ValueError("Set the product PK and PS first")

    # The network should be ready; successful initialization is not a cloud connection.
    if not Qth.init():
        raise RuntimeError("Qth.init failed")
    if not Qth.setProductInfo(pk, ps):
        raise RuntimeError("Qth.setProductInfo failed")

    cb_result = Qth.setEventCb({"devEvent": on_device_event})
    print("[QTH] Callback registration result:", cb_result)

    server = cfg.get("QTH_SERVER", "")
    if server and not Qth.setServer(server):
        raise RuntimeError("Qth.setServer failed")
    if not Qth.start():
        print("[QTH] start did not return success; check SDK logs and events")

    started = utime.ticks_ms()
    while not Qth.state():
        if utime.ticks_diff(utime.ticks_ms(), started) >= 60000:
            print("[QTH] Connection timed out")
            return
        utime.sleep_ms(1000)

    # This sends real test data; verify the value and Thing Model ID first.
    payload = {1: 25.5}
    accepted = Qth.sendTsl(1, payload)
    print("[QTH] Submission result:", accepted)


main()
```

Run it in the device serial tool. `example.exec` is provided by the debugging tool:

```python
example.exec('/usr/qth_demo.py')
```

The example sends one report; it does not implement periodic retries or offline buffering. **A successful submission does not mean the cloud has confirmed storage.** Verify using the SDK's acknowledgement mechanism and the cloud device or property records. Before running it again, stop the original application to avoid multiple scripts initializing or operating the SDK simultaneously.

## 4. Main APIs

The following interfaces and calling forms appear in the official API reference or example linked below. Confirm return values, valid arguments, and call order for your SDK version.

| API | Purpose |
| --- | --- |
| `Qth.init()` | Initialize the SDK |
| `Qth.setProductInfo(pk, ps)` | Set the product PK and PS |
| `Qth.setServer(url)` | Configure a server address when required |
| `Qth.setEventCb(event_dict)` | Register device event and Thing Model callbacks |
| `Qth.start()` / `Qth.stop()` | Start / stop the connection |
| `Qth.state()` | Query device connection state |
| `Qth.sendTsl(mode, value)` | Submit Thing Model data keyed by property ID |
| `Qth.sendTrans(mode, value)` | Send transparent data |
| `Qth.ackTsl(mode, value, pkgId)` | Respond to a Thing Model read request |
| `Qth.ackTslServer(mode, serverId, value, pkgId)` | Respond to a service request |
| `Qth.otaRequest()` / `Qth.otaAction(action)` | Request or act on an OTA update |

`mode`, OTA action values, callback parameters, and response requirements **are not universal constants**. Consult the documentation for your SDK version rather than copying values from another product. Distinguish initialization results, connection status, submission results, and cloud acknowledgements.

## 5. Receive Thing Model Data

The official example uses `recvTsl` to receive Thing Model data and `readTsl` to handle read requests. The following illustrates the calling form; first verify the product's Thing Model, property permissions, and SDK version:

```python
def on_device_event(event, result):
    print("[QTH] event={}, result={}".format(event, result))


def on_recv_tsl(values):
    print("[QTH] Received Thing Model data:", values)
    # Validate IDs, types, and values against the product's Thing Model.


def on_read_tsl(ids, pkg_id):
    values = {}
    for prop_id in ids:
        if prop_id == 1:          # Example: current value of property 1
            values[prop_id] = 25.5
    result = Qth.ackTsl(1, values, pkg_id)
    print("[QTH] Read response submission result:", result)


# Register all required callbacks before Qth.start().
Qth.setEventCb({
    "devEvent": on_device_event,
    "recvTsl": on_recv_tsl,
    "readTsl": on_read_tsl
})
```

This snippet builds on the `from usr import Qth` and initialization flow in section 3. Replace that example's single `devEvent` registration with this registration; do not reinitialize an active connection. Implement the meaning of `ids` and `pkg_id`, error handling, and responses to unsupported IDs according to your SDK documentation and product requirements. Avoid time-consuming work in callbacks; the application must implement its own business actions and safety checks.

Complete OTA, transparent data, and service-call workflows depend on the product, firmware, and SDK version. Do not call `otaAction` or execute cloud-supplied data without first validating authentication, permissions, parameters, and upgrade policy.

## 6. Troubleshooting

| Symptom | What to check |
| --- | --- |
| Cannot import `Qth` | SDK directory and files, upload location, and `.mpy`/firmware compatibility |
| Initialization or configuration fails | Configuration path, JSON, PK/PS, server address, SDK return values, and exceptions |
| Connection remains unavailable | SIM, network registration, data service, DNS, server reachability, product/device status, and SDK event logs |
| Submission fails | Connection state, SDK version, send mode, Thing Model IDs, data types, and value ranges |
| Submission succeeds but cloud data is missing | Target device, Thing Model and permissions, SDK acknowledgements, and cloud message records; submission is not storage confirmation |
| Downlink data is not received | Callback registration before startup, target device, property permissions, connectivity, and callback format for the SDK version |

Keep error codes, timestamps, and version information when troubleshooting, but do not disclose the PK, PS, or other sensitive information.

## 7. References

- [QuecPython Qth usage example](https://iot-cloud-docs.quectelcn.com/document/quecPythonSpeediness02)
- [Qth SDK API documentation](https://iot-cloud-docs.quectelcn.com/document/quecPythonSpeediness01)

For the electronic scale's Thing Model and save/report behavior, see the [project README](./README.md#移远云配置). Those rules are application-specific, not general SDK limitations.
