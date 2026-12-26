[![en](https://img.shields.io/badge/lang-en-red.svg)](https://ohara-lab-su.github.io/xdm1000/en/manual/scpi_layer_overview.html) [![ja](https://img.shields.io/badge/lang-ja-blue.svg)](https://ohara-lab-su.github.io/xdm1000/ja/manual/scpi_layer_overview.html)

# SCPI Driver Overview

`xdm1000_scpi.py` wraps ASCII SCPI commands over a pyserial connection configured as 8-N-1 with no flow control. It implements `write`, `query`, typed query helpers, identification, reset, measurement configuration and data retrieval. It does not manage long-running acquisition or controller state. The controller's primary measurement reads `MEAS1?` via `meas_main()`.

## Responsibilities

Use `write()` for commands and `query()` for replies. `query_float()` and
`query_int()` convert numeric replies. `idn()` identifies the instrument,
`reset()` resets it and `remote()` and `local()` switch control modes.

## Serial communication

```python
serial.Serial(
    port=port,
    baudrate=baudrate,
    bytesize=serial.EIGHTBITS,
    parity=serial.PARITY_NONE,
    stopbits=serial.STOPBITS_ONE,
    timeout=timeout,
    write_timeout=timeout,
    xonxoff=False,
    rtscts=False,
    dsrdtr=False,
)
```

## Relationship with the controller

`set_mode()` and `set_range()` update controller state. The controller also
coordinates the worker, runs `meas_continue()` and stores the readings for
`get_result()`.
