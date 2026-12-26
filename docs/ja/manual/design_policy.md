[![en](https://img.shields.io/badge/lang-en-red.svg)](https://ohara-lab-su.github.io/xdm1000/en/manual/design_policy.html) [![ja](https://img.shields.io/badge/lang-ja-blue.svg)](https://ohara-lab-su.github.io/xdm1000/ja/manual/design_policy.html)

# 設計方針

本ライブラリは、SCPI コマンド送受信、測定器としての上位操作、長時間測定、FastAPI 公開を分離する。

## 基本方針

- `xdm1000_scpi.py` は低レベル SCPI ドライバである。
- `xdm1000_ctrl.py` は測定器として扱う上位制御クラスである。
- `xdm1000_worker.py` は `use_process=True` の長時間測定と SCPI 実行を担う子プロセス側実装である。
- `server_fastapi/` は `Xdm1000Ctrl` を ese774_frame で透過公開する別レイヤである。
- `remote()` / `local()` / `query()` / `write()` は SCPI 層の責務であり、ctrl 層には公開しない。

## config 優先規則

`Xdm1000Scpi` と `Xdm1000Ctrl` は、`config` が渡された場合に `PORT`、`TIMEOUT`、`BAUDRATE` を config から取得する。config とコンストラクタ引数が同時に指定された場合は config を優先する。

## use_process

`Xdm1000Ctrl` は `use_process` を持つ。

- `use_process=True`: worker process を起動し、SCPI 通信を子プロセスへ隔離する。
- `use_process=False`: 同一プロセスで `Xdm1000Scpi` を直接生成する。長時間測定は呼び出し元スレッドをブロックする。

## 測定設定キャッシュ

測定モードを切り替えると、前のレンジとオートレンジの記録は解除されます。
直流電圧をオートレンジ、高速で測る場合は、モードを先に設定します。

```python
dmm.set_mode("voltage_dc")
dmm.set_auto_range(True)
dmm.set_integration_speed("F")
```

## 長時間測定

`set_continue_duration()` で時間、または `set_continue_count()` で点数を指定してから
`meas_continue()` を呼びます。どちらも未設定なら `ValueError` が発生します。
子プロセスを使う場合はジョブ ID を受け取った後も測定が続きます。
`wait_until_done()` で完了を待ち、`get_result()` で結果を取得します。
旧 API の `start_continuous_meas()` と `start_statistics_mode()` は現行の
`Xdm1000Ctrl` にはありません。
