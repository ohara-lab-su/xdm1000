# XDM1000 ドキュメント

[![en](https://img.shields.io/badge/lang-en-red.svg)](https://ohara-lab-su.github.io/xdm1000/en/)
[![ja](https://img.shields.io/badge/lang-ja-yellow.svg)](https://ohara-lab-su.github.io/xdm1000/ja/)

[![GitHub](https://img.shields.io/badge/GitHub-ohara--lab--su%2Fxdm1000-181717?logo=github)](https://github.com/ohara-lab-su/xdm1000/)
[![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-Documentation-222222?logo=githubpages&logoColor=white)](https://ohara-lab-su.github.io/xdm1000/ja/)
[![Ohara Lab](https://img.shields.io/badge/Ohara%20Lab-Home-4B5563?logo=homeassistant&logoColor=white)](https://ohara-lab-su.github.io/)

`xdm1000` は OWON のデジタルマルチメーター XDM1000／XDM1241 を
Python から制御する。電圧や抵抗などの測定項目とレンジを設定し、測定値を取得する。

`Xdm1000Ctrl` で測定項目を選び、1回だけ測る場合は `meas()` を使う。
時間変化を調べる場合は、測定間隔などを設定して `meas_continue()` で連続測定を開始し、
`get_result()` で結果を読み出す。

装置との通信には SCPI を用いる。測定処理を別プロセスで動かすことも、
FastAPI サーバーを介して別の PC から操作することもできる。

(setup)=
## インストール

Python 3.7 以上で `pip install xdm1000-py` を実行します。

```{toctree}
:maxdepth: 2
:caption: マニュアル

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
:caption: APIリファレンス

api/index
```

## 版別の変更点

0.2.11 からは `device-proxy-factory>=0.0.1` も自動で導入されます。
