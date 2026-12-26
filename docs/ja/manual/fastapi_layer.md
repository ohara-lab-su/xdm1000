[![en](https://img.shields.io/badge/lang-en-red.svg)](https://ohara-lab-su.github.io/xdm1000/en/manual/fastapi_layer.html) [![ja](https://img.shields.io/badge/lang-ja-blue.svg)](https://ohara-lab-su.github.io/xdm1000/ja/manual/fastapi_layer.html)

# FastAPI 公開レイヤ

`server_fastapi/` は、`Xdm1000Ctrl` を ese774_frame の透過 API として公開するためのレイヤである。`xdm1000_ctrl.py` 自体は FastAPI に依存しない。

## 構成

```text
server_fastapi/
├── spec.py
├── models/
│   └── common.py
├── routers/
│   └── xdm1000_router.py
└── clients/
    ├── sync_xdm1000_client.py
    └── async_xdm1000_client.py
```

## spec.py

`spec.py` は `xdm1000_api_spec` を定義する。各要素は `ese774_frame.models.api_spec.ApiSpec` であり、`object_name="xdm1000"`、`method="post"` として公開される。

公開 API は次である。

```text
get_state
is_running
idn
set_mode
set_range
set_auto_range
set_integration_speed
set_continue_interval
set_continue_duration
set_continue_count
meas
meas_continue
get_result
stop
wait_until_done
```

## models/common.py

FastAPI 経由の request/response model を定義する。

`set_range` 用の `RangeRequest` は `spec.py` で定義され、値、番号、旧名のいずれか一つを指定します。
ほかの要求モデルは `models/common.py` にあります。

```text
ModeRequest(mode)
RangeRequest(value=None, index=None, range_value=None)
AutoRangeRequest(enabled)
IntegrationSpeedRequest(speed)
ContinueIntervalRequest(interval)
ContinueDurationRequest(duration=None)
ContinueCountRequest(count=None)
WaitRequest(wait=None)
ClearRequest(clear=False)
WaitUntilDoneRequest(poll_interval=0.2)
```

response model として `StringResponse`、`BoolResponse`、`DictResponse`、`OptionalDictResponse` も定義されている。ただし現状の `xdm1000_api_spec` では、`idn` は `StringResponse`、`is_running` は `BoolResponse` を指定し、多くの dict 返却 API は `response_model=None` としている。

## routers/xdm1000_router.py

`Xdm1000Router` は `ese774_frame.routers.device_router.DeviceRouter` の薄い派生クラスである。`device_instance`、`api_spec`、`logger`、`log_level` を親クラスへ渡す。

## clients

`SyncXdm1000Client` と `AsyncXdm1000Client` は、それぞれ ese774_frame の `SyncDeviceClient` / `AsyncDeviceClient` に `xdm1000_api_spec` と `object_name="xdm1000"` を設定する。

両クライアントは `config`、`server_host`（旧名 `server_ip`）、`server_port`、`base_url` を受け付けます。
接続先を省略すると設定の `SERVER_HOST`（旧名 `SERVER_IP`）と `SERVER_PORT` を参照します。

## 公開しない API

次は FastAPI 公開対象ではない。

```text
remote
local
write
query
query_float
query_int
raw SCPI 操作
_reset_scpi_internal
```
