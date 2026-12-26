[![en](https://img.shields.io/badge/lang-en-red.svg)](https://ohara-lab-su.github.io/xdm1000/en/manual/fastapi_layer.html) [![ja](https://img.shields.io/badge/lang-ja-blue.svg)](https://ohara-lab-su.github.io/xdm1000/ja/manual/fastapi_layer.html)

# FastAPI Exposure Layer

The FastAPI adapter exposes selected `Xdm1000Ctrl` methods through `ese774_frame`. API specifications are declared in `server_fastapi/spec.py`; request/response models live in `models/common.py`, routing in `routers/xdm1000_router.py`, and synchronous/asynchronous clients in `clients/`. Raw SCPI operations are not published.

## Layout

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

## API specification

Each `ApiSpec` in `xdm1000_api_spec` uses POST and object name `xdm1000`.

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

## Request and response models

The `RangeRequest` in `spec.py` accepts one of the three fields below.
Other requests come from `models/common.py`. The response models for
`idn` and `is_running` are `StringResponse` and `BoolResponse`. The other
operations use `response_model=None`.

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

## Router

`Xdm1000Router` passes `device_instance`, `api_spec`, `logger` and `log_level` to `DeviceRouter`.

## Clients

`SyncXdm1000Client` and `AsyncXdm1000Client` use the same specification.
Supply `base_url` or `server_host` and `server_port`. The older `server_ip`
argument is used when `server_host` is absent. For missing values the clients read
`SERVER_HOST` (formerly `SERVER_IP`) and `SERVER_PORT` from `config`.

## Excluded APIs

```text
remote
local
write
query
query_float
query_int
raw SCPI commands
_reset_scpi_internal
```
