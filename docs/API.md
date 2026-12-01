# RemoteEnvSDK — API 参考

- 包名：`remote_env_sdk`，版本 `0.2.0`
- 依赖：`websocket-client>=1.8`，Python ≥ 3.10
- 全部符号来自 `src/remote_env_sdk/` 的实际定义

---

## 1. `RemoteEnvSDK`

文件：`src/remote_env_sdk/sdk.py`

### 构造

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

### 采集端

| 方法 | 签名 | 返回 | 说明 |
|---|---|---|---|
| `set_collector_token` | `(token: str, device_id: str) -> RemoteEnvSDK` | `self` | 校验并保存采集端凭据 |
| `connect_collector` | `() -> None` | `None` | 缺 token/device_id 时抛 `RemoteEnvAuthenticationError` |
| `disconnect_collector` | `() -> None` | `None` | 断开 |
| `upload` | `(*, wifi_package=None, bluetooth_package=None, cell_package=None, gps_package=None, gnss_package=None, sensor_package=None, environment_package=None, other_package=None, timeout: float = 10.0) -> list[dict[str, Any]]` | ACK 列表 | 未连接抛 `RemoteEnvConnectionError`；无包抛 `RemoteEnvUploadError` |

### 消费端

| 方法 | 签名 | 返回 | 说明 |
|---|---|---|---|
| `set_client_token` | `(token: str) -> RemoteEnvSDK` | `self` | 设置消费端凭据 |
| `connect_client` | `() -> None` | `None` | 连接消费端通道 |
| `disconnect_client` | `() -> None` | `None` | 断开 |
| `get_device_list` | `() -> list[dict[str, Any]]` | 设备列表 | 查询在线设备 |
| `subscribe` | `(device_id: str, data_type: str \| list[str] \| None = None) -> dict[str, Any]` | 服务端响应 | `data_type` 省略时订阅全部 |
| `unsubscribe` | `(device_id: str, data_type: str \| list[str] \| None = None) -> dict[str, Any]` | 服务端响应 | 取消订阅 |
| `get_data` | `(device_id: str, data_type: str, timeout: float \| None = 10, fresh: bool = False) -> Package` | `Package` | 超时抛 `RemoteEnvTimeoutError` |
| `on_data` | `(callback: Callable[[Package], None]) -> RemoteEnvSDK` | `self` | 注册数据回调 |

### 通用

| 方法 | 签名 | 返回 | 说明 |
|---|---|---|---|
| `ssl_verify` | `(enabled: bool) -> RemoteEnvSDK` | `self` | 只影响新建连接；非 bool 抛 `TypeError` |

---

## 2. 数据包

文件：`src/remote_env_sdk/models.py`

所有包继承 `Package`，提供：

| 成员 | 说明 |
|---|---|
| `to_dict() -> dict[str, Any]` | 序列化为协议字典 |
| `serialize() -> dict[str, Any]` | `to_dict` 的别名 |
| `items` | 当前包内条目列表（各子类实现） |
| `__len__` | 条目数量 |

### 2.1 `WiFi_Package`

```python
WiFi_Package()
```

| 方法 | 签名 |
|---|---|
| `add_wifi` | `(*, ssid=None, bssid=None, signal_dbm=None, rssi=None, frequency_mhz=None, channel=None, band=None, security: list[str] \| None = None, hidden=None, timestamp=None, custom: dict \| None = None) -> WiFi_Package` |

### 2.2 `Bluetooth_Package`

| 方法 | 签名 |
|---|---|
| `add_bluetooth` | `(*, address=None, address_type=None, name=None, is_connected=None, is_paired=None, rssi=None, tx_power=None, manufacturer_id=None, manufacturer_data=None, service_uuids: list[str] \| None = None, service_data: dict[str, str] \| None = None, raw=None, rawHex=None, rawLength=None, timestamp=None, custom=None) -> Bluetooth_Package` |

### 2.3 `Cell_Package`

| 方法 | 签名 |
|---|---|
| `add_cell` | `(*, radio=None, technology=None, mcc=None, mnc=None, lac=None, tac=None, cid=None, pci=None, arfcn=None, rssi=None, signal_dbm=None, rsrp=None, rsrq=None, asu=None, custom=None) -> Cell_Package` |

构造字段：`observed_at`、`network_type`、`sim_slot`、`is_connected`、`registered`、`serving`、`neighbors`。

### 2.4 `GPS_Package`

| 方法 | 签名 |
|---|---|
| `add_gps` | `(*, timestamp=None, latitude: float, longitude: float, altitude_m=None, accuracy_m=None, custom=None) -> GPS_Package` |

`latitude` / `longitude` 为必填关键字参数。

### 2.5 `GNSS_Package`

| 方法 | 签名 |
|---|---|
| `add_gnss` | `(*, svid: int, satellite_type: str = "unknown", azimuth_deg=None, elevation_deg=None, frequency_mhz=None, snr_db=None, almanac=None, ephemeris=None, used=None, custom=None) -> GNSS_Package` |

构造字段：`fix_at`、`constellation`、`satellites`。

### 2.6 `Sensor_Package`

| 方法 | 签名 |
|---|---|
| `add_sensor` | `(*, timestamp: int, x=None, y=None, z=None, value=None, custom=None) -> Sensor_Package` |

### 2.7 `Environment_Package`

| 方法 | 签名 |
|---|---|
| `add_reading` | `(name: str, *, value: float, unit: str, custom: dict \| None = None) -> Environment_Package` |

### 2.8 `Other_Package`

| 方法 | 签名 |
|---|---|
| `add_field` | `(name: str, value: Any) -> Other_Package` |

---

## 3. 异常体系

文件：`src/remote_env_sdk/exceptions.py`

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

| 异常 | 触发场景 |
|---|---|
| `RemoteEnvConnectionError` | 未连接即调用需要连接的接口 |
| `RemoteEnvAuthenticationError` | 缺少 token / device_id |
| `RemoteEnvTimeoutError` | `get_data` 等待超时 |
| `RemoteEnvProtocolError` | 服务端消息不符合协议 |
| `RemoteEnvUploadError` | 上传参数不合法（如无包） |
| `RemoteEnvSubscriptionError` | 订阅失败 |
| `RemoteEnvServerError` | 服务端返回错误 |
| `RemoteEnvValidationError` | 字段校验失败；同时是 `ValueError` |

---

## 4. 序列与校验

文件：`src/remote_env_sdk/constants.py`

| 名称 | 签名 | 说明 |
|---|---|---|
| `now_ms` | `() -> int` | 毫秒时间戳 |
| `SequenceStore` | `(path: str \| Path \| None = None)` | 默认 `~/.remote_env_sdk_sequences.json` |
| `SequenceStore.next` | `(device_id: str, data_type: str) -> int` | 取 `max(now_ms(), last + 1)` 并原子写回 |
| `validate_identifier` | `(name: str, value: str, maximum: int = 128) -> None` | 非空且 ≤ 128 字符，否则抛 `RemoteEnvValidationError` |

---

## 5. 传输层

文件：`src/remote_env_sdk/transport.py`

`WebSocketTransport(url, ssl_verify=...)` 是默认真实传输实现，实现 `send` / 接收循环 / 断线回调。可通过 `transport_factory` 注入自定义实现（测试用替身）。

| 成员 | 说明 |
|---|---|
| `WebSocketTransport` | 基于 `websocket-client` |
| `transport_factory` | 构造参数，签名为 `Callable[[str], WebSocketTransport]`；注入后 `ssl_verify()` 不再重建默认传输 |

---

## 6. 协议要点

| 项 | 值 |
|---|---|
| 规范数据类型 | `wifi`、`bluetooth`、`cell`、`gps`、`gnss`、`sensor`、`environment`、`other` |
| 采集帧 | `environment_data` |
| 心跳 | 应用层 `heartbeat` 消息，默认 15 秒 |
| 订阅字段 | `data_types` 数组 |
| 重连 | 非预期断线指数退避，成功后恢复订阅 |
| 接收消息类型 | 鉴权结果、设备列表、ACK、数据、错误、pong |
