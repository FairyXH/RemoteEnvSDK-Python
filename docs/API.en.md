# RemoteEnvSDK — API Reference

- Package: `remote_env_sdk`, version `0.2.0`
- Dependency: `websocket-client>=1.8`, Python ≥ 3.10
- Every symbol below comes from actual definitions in `src/remote_env_sdk/`

---

## 1. `RemoteEnvSDK`

File: `src/remote_env_sdk/sdk.py`

### Construction

```python
RemoteEnvSDK(
    server_url: str,
    *,
    sequence_path: str | None = None,
    transport_factory: Callable[[str], WebSocketTransport] | None = None,
    connect_timeout: float = 10.0,
    heartbeat_interval: float = 15.0,
    ssl_verify: bool = True,
)
```

### Collector Side

| Method | Signature | Returns | Description |
|---|---|---|---|
| `set_collector_token` | `(token: str, device_id: str) -> RemoteEnvSDK` | `self` | Validate and store collector credentials |
| `connect_collector` | `() -> None` | `None` | Raises `RemoteEnvAuthenticationError` without token/device_id |
| `disconnect_collector` | `() -> None` | `None` | Disconnect |
| `upload` | `(*, wifi_package=None, bluetooth_package=None, cell_package=None, gps_package=None, gnss_package=None, sensor_package=None, environment_package=None, other_package=None, timeout: float = 10.0) -> list[dict[str, Any]]` | ACK list | `RemoteEnvConnectionError` if not connected; `RemoteEnvUploadError` if no package |

### Consumer Side

| Method | Signature | Returns | Description |
|---|---|---|---|
| `set_client_token` | `(token: str) -> RemoteEnvSDK` | `self` | Store consumer credentials |
| `connect_client` | `() -> None` | `None` | Connect the consumer channel |
| `disconnect_client` | `() -> None` | `None` | Disconnect |
| `get_device_list` | `() -> list[dict[str, Any]]` | Device list | Query online devices |
| `subscribe` | `(device_id: str, data_type: str \| list[str] \| None = None) -> dict[str, Any]` | Server response | Omitting `data_type` subscribes to all |
| `unsubscribe` | `(device_id: str, data_type: str \| list[str] \| None = None) -> dict[str, Any]` | Server response | Unsubscribe |
| `get_data` | `(device_id: str, data_type: str, timeout: float \| None = 10, fresh: bool = False) -> Package` | `Package` | Raises `RemoteEnvTimeoutError` on timeout |
| `on_data` | `(callback: Callable[[Package], None]) -> RemoteEnvSDK` | `self` | Register a data callback |

### Common

| Method | Signature | Returns | Description |
|---|---|---|---|
| `ssl_verify` | `(enabled: bool) -> RemoteEnvSDK` | `self` | Affects new connections only; non-bool raises `TypeError` |

---

## 2. Packages

File: `src/remote_env_sdk/models.py`

All packages inherit `Package`:

| Member | Description |
|---|---|
| `to_dict() -> dict[str, Any]` | Serialize to a protocol dict |
| `serialize() -> dict[str, Any]` | Alias of `to_dict` |
| `items` | Entry list for the package (per subclass) |
| `__len__` | Entry count |

### 2.1 `WiFi_Package`

```python
WiFi_Package()
```

| Method | Signature |
|---|---|
| `add_wifi` | `(*, ssid=None, bssid=None, signal_dbm=None, rssi=None, frequency_mhz=None, channel=None, band=None, security: list[str] \| None = None, hidden=None, timestamp=None, custom: dict \| None = None) -> WiFi_Package` |

### 2.2 `Bluetooth_Package`

| Method | Signature |
|---|---|
| `add_bluetooth` | `(*, address=None, address_type=None, name=None, is_connected=None, is_paired=None, rssi=None, tx_power=None, manufacturer_id=None, manufacturer_data=None, service_uuids: list[str] \| None = None, service_data: dict[str, str] \| None = None, raw=None, rawHex=None, rawLength=None, timestamp=None, custom=None) -> Bluetooth_Package` |

### 2.3 `Cell_Package`

| Method | Signature |
|---|---|
| `add_cell` | `(*, radio=None, technology=None, mcc=None, mnc=None, lac=None, tac=None, cid=None, pci=None, arfcn=None, rssi=None, signal_dbm=None, rsrp=None, rsrq=None, asu=None, custom=None) -> Cell_Package` |

Constructor fields: `observed_at`, `network_type`, `sim_slot`, `is_connected`, `registered`, `serving`, `neighbors`.

### 2.4 `GPS_Package`

| Method | Signature |
|---|---|
| `add_gps` | `(*, timestamp=None, latitude: float, longitude: float, altitude_m=None, accuracy_m=None, custom=None) -> GPS_Package` |

`latitude` / `longitude` are required keyword arguments.

### 2.5 `GNSS_Package`

| Method | Signature |
|---|---|
| `add_gnss` | `(*, svid: int, satellite_type: str = "unknown", azimuth_deg=None, elevation_deg=None, frequency_mhz=None, snr_db=None, almanac=None, ephemeris=None, used=None, custom=None) -> GNSS_Package` |

Constructor fields: `fix_at`, `constellation`, `satellites`.

### 2.6 `Sensor_Package`

| Method | Signature |
|---|---|
| `add_sensor` | `(*, timestamp: int, x=None, y=None, z=None, value=None, custom=None) -> Sensor_Package` |

### 2.7 `Environment_Package`

| Method | Signature |
|---|---|
| `add_reading` | `(name: str, *, value: float, unit: str, custom: dict \| None = None) -> Environment_Package` |

### 2.8 `Other_Package`

| Method | Signature |
|---|---|
| `add_field` | `(name: str, value: Any) -> Other_Package` |

---

## 3. Exception Hierarchy

File: `src/remote_env_sdk/exceptions.py`

```text
RemoteEnvError
├── RemoteEnvConnectionError
├── RemoteEnvAuthenticationError
├── RemoteEnvTimeoutError
├── RemoteEnvProtocolError
├── RemoteEnvUploadError
├── RemoteEnvSubscriptionError
├── RemoteEnvServerError
└── RemoteEnvValidationError (also ValueError)
```

| Exception | Trigger |
|---|---|
| `RemoteEnvConnectionError` | Call needing a connection while disconnected |
| `RemoteEnvAuthenticationError` | Missing token / device_id |
| `RemoteEnvTimeoutError` | `get_data` wait timed out |
| `RemoteEnvProtocolError` | Server message violates the protocol |
| `RemoteEnvUploadError` | Invalid upload arguments (e.g. no package) |
| `RemoteEnvSubscriptionError` | Subscription failed |
| `RemoteEnvServerError` | Server returned an error |
| `RemoteEnvValidationError` | Field validation failed; also a `ValueError` |

---

## 4. Sequences and Validation

File: `src/remote_env_sdk/constants.py`

| Name | Signature | Description |
|---|---|---|
| `now_ms` | `() -> int` | Millisecond timestamp |
| `SequenceStore` | `(path: str \| Path \| None = None)` | Defaults to `~/.remote_env_sdk_sequences.json` |
| `SequenceStore.next` | `(device_id: str, data_type: str) -> int` | `max(now_ms(), last + 1)` with an atomic write-back |
| `validate_identifier` | `(name: str, value: str, maximum: int = 128) -> None` | Non-empty and ≤ 128 chars, else `RemoteEnvValidationError` |

---

## 5. Transport

File: `src/remote_env_sdk/transport.py`

`WebSocketTransport(url, ssl_verify=...)` is the default real transport, implementing send, receive loop, and disconnect callbacks. A custom implementation (test double) can be injected via `transport_factory`.

| Member | Description |
|---|---|
| `WebSocketTransport` | Built on `websocket-client` |
| `transport_factory` | Constructor argument, `Callable[[str], WebSocketTransport]`; once injected, `ssl_verify()` no longer rebuilds the default transport |

---

## 6. Protocol Notes

| Item | Value |
|---|---|
| Canonical data types | `wifi`, `bluetooth`, `cell`, `gps`, `gnss`, `sensor`, `environment`, `other` |
| Collector frame | `environment_data` |
| Heartbeat | Application-level `heartbeat` message, 15 s default |
| Subscription field | `data_types` array |
| Reconnect | Exponential backoff on unexpected disconnect; subscriptions restored |
| Inbound message kinds | Auth result, device list, ACK, data, error, pong |
