# IC-705 USB コントローラー (for CW)

> **新しい版があります: [IC-705 USB/Bluetooth コントローラー](https://nqf18003.github.io/ic705-controller/)**
> USB・Bluetooth の両方に対応し、設定は初回に引き継ぎます。今後の更新は新しい版だけです。

**▶ 使う（公開ページ）: https://nqf18003.github.io/ic705-usb-controller/**

**⬇ ダウンロード（パソコン用 zip。インターネットが無くても使える）: https://github.com/nqf18003/ic705-usb-controller/releases/latest**

[English is below](#ic-705-usb-controller-for-cw-1)

Icom IC-705 に USB ケーブルでつなぎ、ブラウザーから操作するシンプルなウェブページです。インストールは要りません。
[IC-705 Bluetooth コントローラー](https://nqf18003.github.io/ic705-bt-controller/) の USB 版で、画面とできることは同じです。

## 使えるもの
- パソコンの Chrome・Edge（Web Serial）
- Android の Chrome（WebUSB）
- Firefox・Safari・iPhone・iPad では使えません。

## できること
- 周波数の表示・コピー、つまみで周波数を合わせる（本体の TS と連動）、ダイヤルロック
- バンドの切り替え（本体がバンドごとに持つ 3 つの記憶を読んで並べます）
- RIT・ΔTX（±500 Hz）
- CW: スピード・キーの種類・ブレークイン、モールスの文章を送る（入力欄と定型文 4 つ。本当に電波が出ます）
- 送信出力、モード・フィルター（FIL1〜3・帯域幅）、受信（P.AMP・NOTCH・NB・NR）
- 日本語・英語の切り替え、表示する項目の選択、1 列・2 列の切り替え

## はじめてつなぐとき
1. IC-705 とパソコン（または Android）を USB ケーブルでつなぐ（本体の [USB] 端子）。
   パソコンには Icom の USB ドライバーを入れておく（Icom のホームページから。版 1.91 以上。古い版では Chrome が固まることがありました）。
2. 本体の MENU → SET → 外部端子 → CI-V で、「CI-V USB ポート」は「[REMOTE] から切断」、「CI-V USB エコーバック」は OFF（どちらも初期設定）。
3. 「CI-V USB ボーレート」がオート（初期設定）なら、ページは 115200 bps のままでよい。数字を決めているときは、接続ボタンの上で同じ数字を選ぶ。
4. パソコン: 「接続」を押し、COM ポートの一覧から **「IC-705 Serial Port A (CI-V)」** を選ぶ（Port B は GPS などの出力用で、操作できません）。
5. Android: 「接続」を押して IC-705 を選び、USB の使用を許可する。

- 本体の CI-V アドレスは初期値の A4 のままにしてください。
- 同じ COM ポートは 1 つのソフトしか使えません。WSJT-X・HAMLOG・RS-BA1 などが使っている間はつながりません。
- つないだとき、ページは DTR・RTS をオフにします（USB SEND などの設定で送信にならないように）。
- 「デモ」ボタンで、無線機が無くても画面を試せます。

## インターネットにつながらない所で使うには（オフライン）
**A. ホーム画面に追加する（Android・パソコン）**
1. インターネットにつながる所で、公開ページを Chrome で開きます。
2. Chrome のメニュー（︙）→「ホーム画面に追加」または「アプリをインストール」を押します（ストアからアプリを入れるわけではありません）。
3. 次からは、ホーム画面（パソコンはデスクトップなど）のアイコンから開きます。インターネットにつながっているときに開くと、新しい版に自動で入れ替わります。

**B. zip をダウンロードする（パソコンだけ）**
1. [Releases](https://github.com/nqf18003/ic705-usb-controller/releases/latest) から `ic705-usb-controller-….zip` をダウンロードします。
2. zip を右クリック →「すべて展開」で展開し、中の `index.html` をダブルクリックして Chrome か Edge で開きます。
- フォルダの中のファイルは、ばらばらにしないでください。定型文などは公開ページとは別に保存されます。自動では新しい版になりません。

## データの行き先
- 無線機へ USB で CI-V の命令を送るだけです。外のサービスへは何も送りません。
- 定型文・表示の設定などは、この端末のブラウザーの中（localStorage）に覚えます。

## ライセンス
MIT License（[LICENSE](LICENSE)）

---

# IC-705 USB Controller (for CW)

> **A new version is available: [IC-705 USB/Bluetooth Controller](https://nqf18003.github.io/ic705-controller/)**
> It supports both USB and Bluetooth, and carries over your settings on first use. Only the new version will be updated.

**▶ Open the page: https://nqf18003.github.io/ic705-usb-controller/**

**⬇ Download (zip for PC, works without internet): https://github.com/nqf18003/ic705-usb-controller/releases/latest**

A simple web page to control the Icom IC-705 over a USB cable from a browser. No installation needed.
This is the USB version of the [IC-705 Bluetooth Controller](https://nqf18003.github.io/ic705-bt-controller/), with the same screen and features.

## Supported
- Chrome / Edge on a PC (Web Serial)
- Chrome on Android (WebUSB)
- Not supported: Firefox, Safari, iPhone, iPad.

## First-time connection
1. Connect the IC-705 to the PC (or Android) with a USB cable. On a PC, install the Icom USB driver (version 1.91 or later; older versions could freeze Chrome).
2. On the radio: MENU → SET → Connectors → CI-V. CI-V USB Port = "Unlink from [REMOTE]", CI-V USB Echo Back = OFF (both defaults).
3. If CI-V USB Baud Rate is Auto (default), keep 115200 bps on the page. Otherwise choose the same rate above the Connect button.
4. PC: press "Connect" and choose **"IC-705 Serial Port A (CI-V)"** (Port B is for GPS output and cannot control the radio).
5. Android: press "Connect", choose the IC-705 and allow USB access.

- Keep the CI-V address at the default A4.
- Only one program can use a COM port at a time.
- The page turns DTR/RTS off when it connects (so that USB SEND settings do not key the radio).
- Use "Demo" to try the screen without a radio.

## Using without internet
- **A. Add to Home screen (Android / PC)**: open the public page with internet, then Chrome menu (⋮) → "Add to Home screen" or "Install app".
- **B. zip (PC only)**: download `ic705-usb-controller-….zip` from [Releases](https://github.com/nqf18003/ic705-usb-controller/releases/latest), extract it and double-click `index.html` to open it in Chrome or Edge.

## Where data goes
- The page only sends CI-V commands to the radio over USB. Nothing is sent to outside services.
- Presets and display settings are stored in this browser (localStorage).

## License
MIT License ([LICENSE](LICENSE))
