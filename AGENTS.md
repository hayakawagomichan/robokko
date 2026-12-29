# AGENTS.md

M5Stack ATOM S3R（ESP32-S3、画面つき）でSG90サーボを動かすロボットのファームウェアと、3Dプリント部品のリポジトリです。
利用者は電子工作やプログラミングが初めての場合があります。やさしい言葉で、1つずつ案内してください。

## 書き込みを頼まれたとき

ビルドと書き込みにはPlatformIO Core（`pio` コマンド）を使います。VS Codeや拡張機能は不要です。

1. **つなぐ前に確認する。** サーボとバッテリーを外し、ATOM S3RだけをUSBでつないでいるか、利用者に確認します。書き込むと、本体に入っている元のプログラムは置き換わります。
2. **置き場所を確認する。** Windowsでは、途中に日本語などの全角文字があるとビルドに失敗します。`C:\robokko` のような英数字だけの場所に置きます。
3. **`pio` を用意する。** 次の順に探し、最初に見つかったものを使います。
   - `pio --version`
   - `~/.platformio/penv/Scripts/pio.exe`（Windows）、`~/.platformio/penv/bin/pio`（Mac・Linux）
   - どちらもなければ、このフォルダに仮想環境を作って入れます。Python自体がないときは、利用者に確認してから入れます。
     - Windows：`python -m venv .venv`、`.venv\Scripts\python -m pip install platformio`、以後は `.venv\Scripts\pio`
     - Mac・Linux：`python3 -m venv .venv`、`.venv/bin/python -m pip install platformio`、以後は `.venv/bin/pio`
4. **ビルドする。** `pio run` を実行します。初回は道具のダウンロードに時間がかかります。
5. **接続先を探す。** `pio device list` を実行し、Hardware IDに `303A` を含むポートを選びます。候補が複数あるか、見つからないときは、推測で選ばずに利用者に確認します。
6. **書き込む。** `pio run -t upload --upload-port <ポート>` を実行します。
7. **結果を確かめる。** コマンドの終了コードが0で、`SUCCESS` と出ていることを確認します。そのあと、画面に顔が出ているかを利用者に聞きます。
8. **次を案内する。** USBを抜いてから配線するよう伝えます。配線は `README.md`、組み立ては `docs/assembly.md` にあります。

## うまくいかないとき

- **ポートが出ない：** データ通信対応のUSBケーブルかを確認し、別のケーブルや端子を試します。
- **書き込みが始まらない：** 本体のリセットボタンを約2秒長押しし、緑のLEDがついたら離します。ポート番号が変わることがあるので、手順5からやり直します。
- そのほかは `docs/troubleshooting.md` を見ます。

## コードを変えるとき

- 動作は `src/main.cpp`、顔は `include/img_*.h`（128×128、RGB565）、ボードとライブラリの設定は `platformio.ini` にあります。
- サーボの信号はG2です。角度の範囲（`SWEEP_MIN_ANGLE`〜`SWEEP_MAX_ANGLE`）を広げると、部品に当たってサーボが壊れることがあります。変えるときは先に利用者へ伝えます。
- 利用者に頼まれないかぎり、ライブラリのバージョンと `lib_deps` の順番は変えません。M5GFXはPlatformIOの配布元に0.2.30がないため、GitHubから取得しています。
- 変更後は `pio run` が通ることを確かめます。

## 利用条件

非商用に限って利用できます。改造や再配布を頼まれたときは、先に `LICENSE.md` を確認します。
