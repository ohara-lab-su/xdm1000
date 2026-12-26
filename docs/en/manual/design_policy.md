[![en](https://img.shields.io/badge/lang-en-red.svg)](https://ohara-lab-su.github.io/xdm1000/en/manual/design_policy.html) [![ja](https://img.shields.io/badge/lang-ja-blue.svg)](https://ohara-lab-su.github.io/xdm1000/ja/manual/design_policy.html)

# Design Policy

The design separates SCPI commands, instrument control, long-running acquisition and FastAPI exposure. `config` values take precedence over constructor arguments for port, baud rate and timeout. In process mode the worker handles serial communication; direct mode executes in the caller process. The controller records the current measurement settings.

## Basic principles

`remote()`, `local()`, `query()` and `write()` belong to `Xdm1000Scpi`.
`Xdm1000Ctrl` coordinates readings. The FastAPI adapter publishes selected
controller operations through `ese774_frame`.

## Configuration precedence

Both classes read `PORT`, `TIMEOUT` and `BAUDRATE` from `config` when supplied.

## Process mode

With `use_process=True`, the worker owns serial I/O. With `False`, the
measurement loop runs on the calling thread and blocks until it ends.

## Measurement-setting cache

Changing mode clears the stored range and autorange settings. Select the
mode first. For a fast DC voltage measurement with automatic ranging, use

```python
dmm.set_mode("voltage_dc")
dmm.set_auto_range(True)
dmm.set_integration_speed("F")
```

## Long-running measurements

Set a duration with `set_continue_duration()` or a sample count with
`set_continue_count()`. Without either limit, `meas_continue()` raises
`ValueError`. In worker mode acquisition continues after the job ID returns.
Call `wait_until_done()` before retrieving the final data with `get_result()`.
The former `start_continuous_meas()` and `start_statistics_mode()` methods
are absent from the current controller.
