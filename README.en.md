<div align="center">
  <h1>RemoteEnvSDK</h1>
  <p>A typed Python client for RemoteEnvServer: collectors upload, consumers subscribe, while JSON envelopes and WebSocket details stay internal</p>
  <img alt="Python" src="https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white"> <img alt="WebSocket" src="https://img.shields.io/badge/Transport-WebSocket-010101?logo=socketdotio&logoColor=white"> <img alt="Version" src="https://img.shields.io/badge/SDK-0.2.0-blue">
</div>

<p align="center">
🇨🇳 <a href="./README.md">简体中文</a> | 🇺🇸 <a href="./README.en.md">English</a>
</p>

## Table of Contents

- [Introduction](#introduction)
- [Features](#features)
- [Requirements](#requirements)
- [Installation](#installation)
- [Quick Start](#quick-start)
- [Usage](#usage)
- [API Reference](#api-reference)
- [Configuration](#configuration)
- [Project Structure](#project-structure)
- [FAQ](#faq)
- [Contributing](#contributing)
- [License](#license)

## Introduction

RemoteEnvSDK is the Python client for RemoteEnvServer. Application code works only with Python package objects; JSON envelopes, auth handshakes, heartbeats, and reconnect logic live inside the SDK.

Two roles share `RemoteEnvSDK`:

- **Collector**: connects with a token + device_id and uploads environment data packages.
- **Consumer**: connects with a token, lists devices, subscribes to data types, and reads the latest data.

The full Chinese developer manual is [`docs/README_CN.md`](docs/README_CN.md); protocol analysis is in [`docs/protocol-analysis.md`](docs/protocol-analysis.md).

## Features

| Feature | Description |
|---|---|
| Dual role | `connect_collector()` / `connect_client()` on one facade class |
| Eight canonical packages | `WiFi_ / Bluetooth_ / Cell_ / GPS_ / GNSS_ / Sensor_ / Environment_ / Other_Package` |
| Typed fields | Every standard field is an explicit keyword-only parameter |
| Auto-filled fields | The SDK generates `timestamp`, `device_id`, and a durable per-type `sequence` |
| Durable sequence | `SequenceStore` persists to `~/.remote_env_sdk_sequences.json` (overridable) |
| Custom fields | Preserved verbatim; a key colliding with a standard field raises `RemoteEnvValidationError` |
| `None` omitted | Fields whose value is `None` never enter the payload |
| Multi-package upload | `upload()` accepts up to 8 packages and sends one frame each |
| Subscribe and read | `subscribe` / `unsubscribe` / `get_data` with timeout and fresh semantics |
| Isolated callbacks | Exceptions in `on_data(callback)` do not disturb the receiver thread |
| Auto reconnect | Unexpected disconnects trigger exponential reconnect and restore consumer subscriptions |
| Heartbeat | Application-level `heartbeat` message, 15 s by default |
| TLS on by default | `ssl_verify(False)` is for controlled test endpoints only |
| Tokens never persisted | Tokens are not written to source or logs |

```mermaid
graph TD
  APP[Application] --> SDK[RemoteEnvSDK]
  SDK --> COL[collector channel]
  SDK --> CON[consumer channel]
  COL --> TR[WebSocketTransport]
  CON --> TR
  TR --> SRV[RemoteEnvServer]
  SDK --> SEQ[SequenceStore<br/>JSON file]
  SDK --> PKG[Eight Package types]
```

> [!NOTE]
> The diagram sketches roles and modules (experimental); reconnect and heartbeat threads are not expanded.

## Requirements

- Python ≥ 3.10 (`requires-python`; the code uses PEP 604 syntax such as `str | None`)
- Runtime dependency: `websocket-client>=1.8`
- Test dependency (optional): `pytest>=8`

## Installation

```bash
pip install -e .
```

To avoid installing during development, put `src/` on `PYTHONPATH`:

```powershell
$env:PYTHONPATH = "src"
```

## Quick Start

### Collector

```python
from remote_env_sdk import RemoteEnvSDK, WiFi_Package

sdk = RemoteEnvSDK("wss://<YOUR_SERVER_HOST>/envser/ws")
sdk.set_collector_token("<YOUR_COLLECTOR_TOKEN>", "SDKTest")
sdk.connect_collector()

wifi = WiFi_Package()
wifi.add_wifi(
    ssid="SDK-Test-1",
    bssid="00:11:22:33:44:55",
    custom={"sdk_test": True},
)
wifi.add_wifi(ssid="SDK-Test-2", bssid="AA:BB:CC:DD:EE:FF")

result = sdk.upload(wifi_package=wifi)
print(result)
```

### Consumer

```python
from remote_env_sdk import RemoteEnvSDK

client = RemoteEnvSDK("wss://<YOUR_SERVER_HOST>/envser/ws")
client.set_client_token("<YOUR_CLIENT_TOKEN>")
client.connect_client()

print(client.get_device_list())
client.subscribe("SDKTest", "wifi")
data = client.get_data("SDKTest", "wifi", timeout=10)
print(data.items)
```

## Usage

### Multi-Package Upload

```python
sdk.upload(
    wifi_package=wifi,
    bluetooth_package=bluetooth,
    cell_package=cell,
    gps_package=gps,
)
```

`upload()` sends one `environment_data` frame per non-`None` package and returns the server ACK results. At least one package is required, otherwise `RemoteEnvUploadError` is raised.

### Read Semantics

| Call | Behavior |
|---|---|
| `get_data(..., timeout=10)` | Waits up to 10 s; raises `RemoteEnvTimeoutError` on timeout |
| `get_data(..., timeout=0)` | Returns the current cache immediately; raises if empty |
| `get_data(..., timeout=None)` | Waits indefinitely |
| `get_data(..., fresh=True)` | Waits for a newer `sequence` than the current one |

### Callbacks

```python
def on_package(pkg):
    print(pkg.items)

client.on_data(on_package)
```

Callback exceptions are isolated by the SDK and never break the receiver thread.

### TLS and Test Endpoints

```python
sdk = RemoteEnvSDK("wss://<YOUR_SERVER_HOST>/envser/ws")
sdk.ssl_verify(False)      # controlled testing only
sdk.connect_collector()
```

`ssl_verify` only affects new connections; keep the default `True` in production.

### Protocol Behavior

- Canonical types: `wifi`, `bluetooth`, `cell`, `gps`, `gnss`, `sensor`, `environment`, `other`.
- Consumer subscriptions use the server-required `data_types` array.
- The receiver handles auth results, device lists, ACKs, data, errors, and pong.
- Unexpected disconnects trigger exponential reconnect and restore subscriptions.

## API Reference

The full inventory is in [`docs/API.en.md`](docs/API.en.md). Core entry points:

| Name | Signature | Returns | Description |
|---|---|---|---|
| `RemoteEnvSDK` | `(server_url, *, sequence_path=None, transport_factory=None, connect_timeout=10.0, heartbeat_interval=15.0, ssl_verify=True)` | SDK instance | Constructor |
| `set_collector_token` | `(token: str, device_id: str) -> RemoteEnvSDK` | `self` | Set collector credentials |
| `connect_collector` | `() -> None` | `None` | Connect the collector channel |
| `upload` | `(*, wifi_package=None, ..., other_package=None, timeout=10.0) -> list[dict]` | ACK list | Upload packages |
| `set_client_token` | `(token: str) -> RemoteEnvSDK` | `self` | Set consumer credentials |
| `connect_client` | `() -> None` | `None` | Connect the consumer channel |
| `get_device_list` | `() -> list[dict]` | Device list | Query devices |
| `subscribe` | `(device_id: str, data_type: str \| list[str] \| None = None) -> dict` | Server response | Subscribe |
| `unsubscribe` | `(device_id, data_type=None) -> dict` | Server response | Unsubscribe |
| `get_data` | `(device_id: str, data_type: str, timeout: float \| None = 10, fresh: bool = False) -> Package` | `Package` | Read data |
| `on_data` | `(callback: Callable[[Package], None]) -> RemoteEnvSDK` | `self` | Register a callback |
| `ssl_verify` | `(enabled: bool) -> RemoteEnvSDK` | `self` | Toggle TLS verification |
| `disconnect_collector` / `disconnect_client` | `() -> None` | `None` | Disconnect |

## Configuration

| Item | Type | Default | Description |
|---|---|---|---|
| `server_url` | str | required | WebSocket URL, e.g. `wss://<HOST>/envser/ws` |
| `sequence_path` | str \| None | `~/.remote_env_sdk_sequences.json` | Sequence persistence path |
| `connect_timeout` | float | `10.0` | Connect timeout (seconds) |
| `heartbeat_interval` | float | `15.0` | Heartbeat interval (seconds) |
| `ssl_verify` | bool | `True` | Verify TLS certificate and hostname |

Test environment variables (provided by the operator for real integration; the repo holds no credentials):

| Variable | Description |
|---|---|
| `REMOTE_ENV_COLLECTOR_TOKEN` | Collector token |
| `REMOTE_ENV_CLIENT_TOKEN` | Consumer token |

## Project Structure

```text
RemoteEnvSDK/
├── src/remote_env_sdk/
│   ├── __init__.py      # Public exports
│   ├── sdk.py           # RemoteEnvSDK facade + internal _Client
│   ├── collector.py     # Collector logic
│   ├── consumer.py      # Consumer logic
│   ├── models.py        # Eight Package types
│   ├── transport.py     # WebSocketTransport
│   ├── constants.py     # SequenceStore / validation / now_ms
│   └── exceptions.py    # Exception hierarchy
├── docs/                # Chinese manual + protocol analysis
├── examples/            # collector / client / multi-package / offline package
├── tests/               # test_models / test_protocol
├── main.py
└── pyproject.toml
```

## FAQ

- **`ModuleNotFoundError: remote_env_sdk`**: the package is not installed and `PYTHONPATH` does not point at `src`. Run `pip install -e .`.
- **`RemoteEnvAuthenticationError`**: token or `device_id` is missing; the collector needs both.
- **`RemoteEnvConnectionError`**: `upload()` was called before the connection was ready; ensure `connect_collector()` returned.
- **`RemoteEnvUploadError: at least one package is required`**: no package was passed.
- **Custom key collision**: `custom` may not reuse a standard field name; otherwise `RemoteEnvValidationError`.
- **Sequence regression**: `SequenceStore` takes the max of the millisecond clock and "last + 1"; avoid concurrent writers sharing one file.
- **Certificate errors**: TLS is verified by default; use `ssl_verify(False)` only for controlled test endpoints.

## Contributing

- New fields must stay keyword-only and be mirrored in the matching `add_*` method in `models.py`.
- Update `docs/protocol-analysis.md` before changing the protocol.
- Tests: `python -m pytest -q`; syntax check: `python -m compileall -q src tests`.
- The repo contains no credentials; real integration requires `REMOTE_ENV_*` environment variables.

## License

No license declared (no `license` field in `pyproject.toml`, no LICENSE file at the root).
