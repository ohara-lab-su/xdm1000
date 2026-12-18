# XDM1000 Documentation

[![en](https://img.shields.io/badge/lang-en-red.svg)](https://ohara-lab-su.github.io/xdm1000/en/)
[![ja](https://img.shields.io/badge/lang-ja-yellow.svg)](https://ohara-lab-su.github.io/xdm1000/ja/)

[![GitHub](https://img.shields.io/badge/GitHub-ohara--lab--su%2Fxdm1000-181717?logo=github)](https://github.com/ohara-lab-su/xdm1000/)
[![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-Documentation-222222?logo=githubpages&logoColor=white)](https://ohara-lab-su.github.io/xdm1000/en/)
[![Ohara Lab](https://img.shields.io/badge/Ohara%20Lab-Home-4B5563?logo=homeassistant&logoColor=white)](https://ohara-lab-su.github.io/index.en.html)

Python control, SCPI, multiprocessing, and FastAPI documentation for OWON XDM1000/XDM1241.

(setup)=
## Installation

Run `pip install xdm1000-py` with Python 3.7 or later. Starting with 0.2.11,
this also installs `device-proxy-factory>=0.0.1`.

```{toctree}
:maxdepth: 2
:caption: Manuals

manual/architecture
manual/design_policy
manual/control_layer
manual/ctrl_api_reference
manual/scpi_layer_overview
manual/scpi_policy
manual/scpi_api_reference
manual/fastapi_layer
manual/implementation_notes
```

```{toctree}
:maxdepth: 3
:caption: API Reference

api/index
```
