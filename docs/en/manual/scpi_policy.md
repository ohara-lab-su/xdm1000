[![en](https://img.shields.io/badge/lang-en-red.svg)](https://ohara-lab-su.github.io/xdm1000/en/manual/scpi_policy.html) [![ja](https://img.shields.io/badge/lang-ja-blue.svg)](https://ohara-lab-su.github.io/xdm1000/ja/manual/scpi_policy.html)

# SCPI Design Policy

The SCPI driver remains a thin mapping of instrument commands to Python methods. Higher-level concepts such as cached mode, range, measurement interval, and worker execution belong to the control layer. `CONFigure:*` remains available in the low-level driver; the controller uses separate function, range, autorange and rate operations. The controller reads the primary display via `MEAS1?`.

## SCPI versus controller responsibilities

The driver sends `write()` and `query()` requests. Use `set_mode()`,
`set_range()`, `set_auto_range()` and `set_integration_speed()` on the
controller before `meas()` or `meas_continue()`.

## Configuration and function/range

```text
FUNCtion "..."    # function
RANGE <value>     # range
AUTO              # enable autoranging
RATE <F|M|S>      # integration speed
```

## RATE

`RATE` controls integration speed (F, M or S). Set the time between samples
separately with `set_continue_interval()`.

## Measurement commands

`meas_main()` reads the primary display. The driver also exposes `meas_raw()`
and `meas()` for `MEAS?`, which can include a secondary value.
