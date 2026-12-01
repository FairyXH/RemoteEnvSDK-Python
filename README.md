<div align="center">
  <h1>RemoteEnvSDK</h1>
  <p>RemoteEnvServer 的类型化 Python 客户端：采集端上传、消费端订阅，JSON Envelope 与 WebSocket 细节对调用方透明</p>
  <img alt="Python" src="https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white"> <img alt="WebSocket" src="https://img.shields.io/badge/Transport-WebSocket-010101?logo=socketdotio&logoColor=white"> <img alt="Version" src="https://img.shields.io/badge/SDK-0.2.0-blue">
</div>

<p align="center">
🇨🇳 <a href="./README.md">简体中文</a> | 🇺🇸 <a href="./README.en.md">English</a>
</p>

## 目录

- [简介](#简介)
- [特性](#特性)
- [环境要求](#环境要求)
- [安装](#安装)
- [快速开始](#快速开始)
- [使用说明](#使用说明)
- [API 参考](#api-参考)
- [配置](#配置)
- [项目结构](#项目结构)
- [常见问题](#常见问题)
- [贡献](#贡献)
- [许可证](#许可证)

## 简介

RemoteEnvSDK 是 RemoteEnvServer 的 Python 客户端。业务代码只使用 Python 包对象，JSON Envelope、认证握手、心跳、重连等协议细节封装在 SDK 内部。

两种角色共用 `RemoteEnvSDK`：

- **Collector（采集端）**：用 token + device_id 连接，把环境数据包上传到服务端。
- **Consumer（消费端）**：用 token 连接，获取设备列表、订阅数据类型、读取最新数据。

完整中文开发者手册见 [`docs/README_CN.md`](docs/README_CN.md)，协议分析见 [`docs/protocol-analysis.md`](docs/protocol-analysis.md)。

## 特性

| 特性 | 说明 |
|---|---|
| 双角色 | `connect_collector()` / `connect_client()` 共用同一入口类 |
| 八类标准数据包 | `WiFi_ / Bluetooth_ / Cell_ / GPS_ / GNSS_ / Sensor_ / Environment_ / Other_Package` |
| 类型化字段 | 所有标准字段都是显式 keyword-only 参数 |
| 自动填充 | SDK 自动生成 `timestamp`、`device_id` 与按类型的持久 `sequence` |
| 自增序列持久化 | `SequenceStore` 写入 `~/.remote_env_sdk_sequences.json`（可覆盖） |
| custom 字段 | 原样保留；与标准字段冲突时抛 `RemoteEnvValidationError` |
| `None` 省略 | 值为 `None` 的字段不进入载荷 |
| 多包上传 | `upload()` 一次接收多达 8 个包，逐包发送 |
| 订阅与读取 | `subscribe` / `unsubscribe` / `get_data`（支持超时、fresh 语义） |
| 回调隔离 | `on_data(callback)` 中回调异常不影响接收线程 |
| 自动重连 | 非预期断线触发指数重连，并恢复 Consumer 订阅 |
| 心跳 | 使用应用层 `heartbeat` 消息，默认 15 秒 |
| TLS 默认开启 | `ssl_verify(False)` 仅用于受控测试端点 |
| 不落盘 token | Token 不写入源码、不写日志 |

```mermaid
graph TD
  APP[业务代码] --> SDK[RemoteEnvSDK]
  SDK --> COL[collector 通道]
  SDK --> CON[consumer 通道]
  COL --> TR[WebSocketTransport]
  CON --> TR
  TR --> SRV[RemoteEnvServer]
  SDK --> SEQ[SequenceStore<br/>JSON 文件]
  SDK --> PKG[八类 Package]
```

> [!NOTE]
> 上图为角色与模块关系示意（experimental），未展开重连与心跳线程。

## 环境要求

- Python ≥ 3.10（`requires-python`，代码使用 `str | None` 等 PEP 604 语法）
- 运行依赖：`websocket-client>=1.8`
- 测试依赖（可选）：`pytest>=8`

## 安装

```bash
pip install -e .
```

开发期若不想安装，可把 `src/` 加入 `PYTHONPATH`：

```powershell
$env:PYTHONPATH = "src"
```

## 快速开始

### 采集端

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

### 消费端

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

## 使用说明

### 多包上传

```python
sdk.upload(
    wifi_package=wifi,
    bluetooth_package=bluetooth,
    cell_package=cell,
    gps_package=gps,
)
```

`upload()` 会为每个非 `None` 的包发送一帧 `environment_data`，返回服务端 ACK 结果列表。至少要有一个包，否则抛 `RemoteEnvUploadError`。

### 读取语义

| 调用 | 行为 |
|---|---|
| `get_data(..., timeout=10)` | 最多等 10 秒；超时抛 `RemoteEnvTimeoutError` |
| `get_data(..., timeout=0)` | 立即返回当前缓存；无缓存抛 `RemoteEnvTimeoutError` |
| `get_data(..., timeout=None)` | 无限等待 |
| `get_data(..., fresh=True)` | 等待比当前更新的 `sequence` |

### 回调

```python
def on_package(pkg):
    print(pkg.items)

client.on_data(on_package)
```

回调异常被 SDK 隔离，不会中断接收线程。

### TLS 与测试端点

```python
sdk = RemoteEnvSDK("wss://<YOUR_SERVER_HOST>/envser/ws")
sdk.ssl_verify(False)      # 仅限受控测试
sdk.connect_collector()
```

`ssl_verify` 只影响新建连接；生产环境保持默认 `True`。

### 协议行为

- 规范类型：`wifi`、`bluetooth`、`cell`、`gps`、`gnss`、`sensor`、`environment`、`other`。
- Consumer 订阅使用服务端要求的 `data_types` 数组。
- 接收器处理鉴权结果、设备列表、ACK、数据、错误与 pong。
- 非预期断线触发指数重连，并恢复订阅。

## API 参考

完整清单见 [`docs/API.md`](docs/API.md)。核心入口：

| 名称 | 签名 | 返回 | 说明 |
|---|---|---|---|
| `RemoteEnvSDK` | `(server_url, *, sequence_path=None, transport_factory=None, connect_timeout=10.0, heartbeat_interval=15.0, ssl_verify=True)` | SDK 实例 | 构造 |
| `set_collector_token` | `(token: str, device_id: str) -> RemoteEnvSDK` | `self` | 设置采集端凭据 |
| `connect_collector` | `() -> None` | `None` | 连接采集端通道 |
| `upload` | `(*, wifi_package=None, ..., other_package=None, timeout=10.0) -> list[dict]` | ACK 列表 | 上传数据包 |
| `set_client_token` | `(token: str) -> RemoteEnvSDK` | `self` | 设置消费端凭据 |
| `connect_client` | `() -> None` | `None` | 连接消费端通道 |
| `get_device_list` | `() -> list[dict]` | 设备列表 | 查询设备 |
| `subscribe` | `(device_id: str, data_type: str \| list[str] \| None = None) -> dict` | 服务端响应 | 订阅 |
| `unsubscribe` | `(device_id, data_type=None) -> dict` | 服务端响应 | 取消订阅 |
| `get_data` | `(device_id: str, data_type: str, timeout: float \| None = 10, fresh: bool = False) -> Package` | `Package` | 读取数据 |
| `on_data` | `(callback: Callable[[Package], None]) -> RemoteEnvSDK` | `self` | 注册回调 |
| `ssl_verify` | `(enabled: bool) -> RemoteEnvSDK` | `self` | 开关 TLS 校验 |
| `disconnect_collector` / `disconnect_client` | `() -> None` | `None` | 断开 |

## 配置

| 项 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `server_url` | str | 必填 | WebSocket 地址，如 `wss://<HOST>/envser/ws` |
| `sequence_path` | str \| None | `~/.remote_env_sdk_sequences.json` | 序列持久化路径 |
| `connect_timeout` | float | `10.0` | 连接超时（秒） |
| `heartbeat_interval` | float | `15.0` | 心跳间隔（秒） |
| `ssl_verify` | bool | `True` | 是否校验 TLS 证书与主机名 |

测试用环境变量（真实联调时由运维提供，仓库不含凭据）：

| 变量 | 说明 |
|---|---|
| `REMOTE_ENV_COLLECTOR_TOKEN` | 采集端 token |
| `REMOTE_ENV_CLIENT_TOKEN` | 消费端 token |

## 项目结构

```text
RemoteEnvSDK/
├── src/remote_env_sdk/
│   ├── __init__.py      # 公共导出
│   ├── sdk.py           # RemoteEnvSDK 门面 + 内部 _Client
│   ├── collector.py     # 采集端逻辑
│   ├── consumer.py      # 消费端逻辑
│   ├── models.py        # 八类 Package
│   ├── transport.py     # WebSocketTransport
│   ├── constants.py     # SequenceStore / 校验 / now_ms
│   └── exceptions.py    # 异常体系
├── docs/                # 中文手册 + 协议分析
├── examples/            # collector / client / 多包 / 离线包示例
├── tests/               # test_models / test_protocol
├── main.py
└── pyproject.toml
```

## 常见问题

- **`ModuleNotFoundError: remote_env_sdk`**：未安装包且 `PYTHONPATH` 未指向 `src`。执行 `pip install -e .`。
- **`RemoteEnvAuthenticationError`**：未设置 token 或 `device_id`；采集端两者都必需。
- **`RemoteEnvConnectionError`**：在连接就绪前调用了 `upload()`；确认 `connect_collector()` 已成功返回。
- **`RemoteEnvUploadError: at least one package is required`**：`upload()` 未传任何包。
- **custom 键冲突**：`custom` 中不能出现与标准字段同名的键，否则抛 `RemoteEnvValidationError`。
- **序列号回退**：`SequenceStore` 以毫秒时间戳与「上次值 + 1」取最大值，跨进程共享同一文件时请避免并发写。
- **证书错误**：默认校验 TLS；仅受控测试端点才用 `ssl_verify(False)`。

## 贡献

- 新增字段必须保持 keyword-only，并在 `models.py` 的 `add_*` 中同步。
- 修改协议前先更新 `docs/protocol-analysis.md`。
- 运行测试：`python -m pytest -q`；语法检查：`python -m compileall -q src tests`。
- 仓库不含任何凭据；真实联调需自行提供 `REMOTE_ENV_*` 环境变量。

## 许可证

未声明 License（`pyproject.toml` 无 `license` 字段，根目录无 LICENSE 文件）。
