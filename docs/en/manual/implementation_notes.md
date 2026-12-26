[![en](https://img.shields.io/badge/lang-en-red.svg)](https://ohara-lab-su.github.io/xdm1000/en/manual/implementation_notes.html) [![ja](https://img.shields.io/badge/lang-ja-blue.svg)](https://ohara-lab-su.github.io/xdm1000/ja/manual/implementation_notes.html)

> **Version note:** Discussion of statistics mode here concerns a previous implementation. The documented current `Xdm1000Ctrl` API does not include `start_statistics_mode()`. Do not treat that section as current usage guidance.


# Implementation Notes

## Excluded controller methods

Use the SCPI driver for `remote()`, `local()`, `query()` and `write()`.

## Restrictions during acquisition

The controller rejects new measurements and configuration changes with
`DeviceBusyError` before queueing them. State, results and stop requests
remain available.

## Stopping

`stop()` signals the worker event or sets the direct-mode flag. The loop
checks it between readings. A pending serial read can delay completion.

## Continuous acquisition timestamps

The host records `host_time_*` with `time.time()`. Use `read_elapsed` and
`t_rel_*` from `time.perf_counter()` for durations and relative times.

## Statistics caveats

In the former statistics mode the worker queried `CALCulate:AVERage:ALL?`.
The instrument's reset and start conditions were uncertain, so its mean
could include samples outside the requested duration. Direct mode instead
computed the minimum, maximum and mean of host-collected `MEAS1?` readings.

## RATE and sampling interval

`set_integration_speed()` converts the speed to uppercase and accepts F,
M or S. Other values raise `ValueError`. The driver passes `set_rate()`
values straight to `RATE`. Set the interval in seconds separately with
`set_continue_interval()`.

## SERVER_HOST and SERVER_IP

Both clients check `server_host`, then its older alias `server_ip`, then
the configuration's `SERVER_HOST` with `SERVER_IP` as a fallback. When both
keys appear in YAML, `Config` sets both attributes from `SERVER_HOST`.

## Configuration path resolution

The constructor and `load_yaml()` resolve relative paths from the calling
file. They use different stack depths in `inspect.stack()` to locate it.
