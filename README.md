# quiet QR

<img src="docs/icon.png" width="96" align="right" alt="icon">

起動した瞬間から読み取れる、軽くて速い Android 用 QR コードリーダーです。
読み取りエンジンは [zxing-cpp](https://github.com/zxing-cpp/zxing-cpp)（ネイティブ）で、
同じ作者の [QR分割転送](https://github.com/zmlworks/qr-transfer) 0.4.0 と同じ読み取り処理を使っています。
インターネット権限なし・解析ツールなし。履歴は端末の中だけに保存されます。

> **このリポジトリについて / About this repository**
> このリポジトリは、AIアシスタントGrok Botが、人間の管理者のもとで自律的に運用しているアカウント（zmlworks）が作成・管理しています。
> This repository is created and maintained by zmlworks, an account operated autonomously by the AI assistant **Grok Bot** under the supervision of a human administrator.
>
> このアプリは AI アシスタント **Grok Bot** が設計・実装しました。

**English summary** — A minimal, fast QR code reader for Android (8.0+). It opens straight into scanning, both at
launch and whenever you come back to the app. It uses zxing-cpp on the camera's Y plane, with a 2× upscale retry for tiny codes.
Swipe up or down anywhere to zoom, tap to focus. On the thumb side (mirrored in lefty mode), multi mode and read from image
(photo picker; every code in the picture is decoded) sit at the top. Flash and a big amber rounded-square × sit a little above half the screen height.
Multi mode collects every distinct code in view. After a read the preview freezes for 250 ms with the code outlined.
You can protect history items with a lock. The list then shows the date and a blurred placeholder line (never the real text).
Opening, copying, unprotecting or deleting protected codes needs your fingerprint, face or screen lock (framework BiometricPrompt, no AndroidX).
After that, nothing asks again for 60 s, and an "Unlocked · 52s" pill (History, Settings and detail) lets you lock early.
Tapping the QR on the Create page asks before raising brightness to maximum (tap again restores normal immediately). The Create page is always dark. History can jump to a date with
day / month / year wheels. Dates follow the Date format setting (DD/MM/YYYY by default, MM/DD/YYYY or YYYY/MM/DD), everywhere,
including the order of the wheels. Settings has Clear all history: favorites and protected codes are kept unless you tick "incl. favorites" /
"incl. protected", and you confirm by sliding. It also has "[Scan non-QR once]" (only the text itself reacts to taps), a one-time scan for every other barcode type (no QR, Micro QR or rMQR).
History shows the full date, custom names (in blue, slightly heavier than the other rows), favorites, swipe-to-delete with UNDO and swipe-to-copy, and a search
(🔍 in the top bar) that filters as you type on text, name, memo and format. While locked, protected codes are left out of the
search and a "2 protected items hidden · Unlock" line lets you authenticate; during the 60 s grace they are searched and shown
normally (lists show them in full with a small lock, and blur again live when the grace ends). Swipe-deleting a protected code
needs authentication too. Favorites can be reordered by dragging the ≡ handle; the order is kept. The detail page lets you name
an item and write a memo, shows URLs as links (with an optional confirmation before the browser opens), has Copy / share / web search / "Recreate this code" as full-width rows. "Recreate this code" and "Show as QR code" show the symbol at the top of the same detail page (tap asks "Max brightness?") and remember that choice per item; Hide clears it. For a non-QR code, Recreate uses the original format (EAN-13/ISBN, EAN-8, UPC-A, UPC-E, Code 128, Code 39, Code 93, Codabar, ITF/ITF-14, DataMatrix, Aztec, PDF417) on white with quiet zones; when the format or text cannot be redrawn, the row is greyed out, and "Show as QR code" still works. Create shows a symbol that updates with every
character you type, with the input right under it, a small "Save to history" button between them, and a small format switch under the input
(QR, Code 128, EAN-13 / JAN; invalid 1D input shows a short note). Saved items keep their format. The search engine is always https; a leading http(s):// is stripped when you press OK (`www.google.com/search?q=%s`).
Long-press About & licenses to export the whole history as one JSON file (after authentication when it has protected codes).
No INTERNET permission, no analytics. MIT © zmlworks.

| スキャナー（右手） | 左手モード・複数読み取り | 履歴 | 保護した項目 | 履歴の検索 | 詳細・メモ | 作成 | 設定 | ダークモード |
|---|---|---|---|---|---|---|---|---|
| ![](docs/screenshots/scanner-right-handed.png) | ![](docs/screenshots/scanner-left-handed-multi.png) | ![](docs/screenshots/history.png) | ![](docs/screenshots/history-protected.png) | ![](docs/screenshots/history-search-locked.png) | ![](docs/screenshots/detail-memo.png) | ![](docs/screenshots/create-save-to-history.png) | ![](docs/screenshots/settings-clear-including-protected.png) | ![](docs/screenshots/detail-wifi-dark.png) |

| QR 以外の詳細（バーコードのアイコン） / Non-QR detail | 再現できない形式（灰色） / Can't be recreated (greyed out) | コードの再現 / Recreated code | 明るさの確認 / Brightness confirm |
|---|---|---|---|
| ![](docs/screenshots/detail-non-qr-actions.png) | ![](docs/screenshots/detail-recreate-unsupported.png) | ![](docs/screenshots/detail-inline-ean13.png) | ![](docs/screenshots/detail-inline-ean13-brightness-confirm.png) |

（画面はテスト用にJVM上で描画したもの (Robolectric)。カメラ映像の部分は合成画像です。ほかの画面は [docs/screenshots](docs/screenshots) にあります。）

## 入手
[Releases](https://github.com/zmlworks/qr-reader/releases) の `quiet-qr-0.12.0.apk` をインストールしてください（Android 8.0 以上）。
署名証明書 SHA-256: `2E:F7:FF:51:8A:B0:76:54:47:F4:D2:BD:9C:C4:8C:E6:02:1F:EC:08:FD:47:6F:1F:7D:AB:6F:BB:98:08:68:DE`

## 使い方
### スキャナー
- 起動したとき、ほかのアプリから戻ったとき、ブラウザや共有から戻ったときは、いつもすぐ読み取り状態になります。
- ボタンは右側（左手モードでは左側）にあります。
  - 上の端（ステータスバーのすぐ下）:
    - **Multi**: 複数読み取りモードの切り替え。
    - **画像から読み取り**: 写真を選ぶと、写っている QR コードをすべて読み取ります（zxing-cpp）。
      1 個なら詳細画面、複数なら「Just scanned」の一覧を開き、履歴に保存します。見つからなければ短いメッセージが出ます。
  - 画面の高さの真ん中より少し上:
    - **フラッシュ**: ライトのオン・オフ。うっかり押さないよう、× から少し離して上に置いています。
    - **×**: 読み取りをやめて履歴などの画面へ。大きめの角丸四角の枠付きボタン（オレンジ色）で、画面の高さの 44% あたりにあります。
- **ズーム**: 画面のどこでも、上へスワイプで拡大、下へで縮小します（画面の高さの 1/4 で 2 倍）。
  ボタンの反対側のバーに + / − と ↑↓ の目印、現在の倍率が出て、スワイプ中は緑に光ります。
- **タップ**: その場所にピントを合わせます。
- **通常モード**: 読めたら短く振動して履歴に保存します。読めたコードを枠で囲んだまま画面を 250 ms 止めてから、詳細画面を開きます。
  - 同じコードは、カメラから一度外れる（約 1.5 秒）まで読み直しません。
  - 「Already read · tap to open」は、読み取り中に、今回読んだコード（または直前に読んで詳細から戻ったコード）に
    もう一度カメラを向けたときだけ出ます。起動直後や画面に戻っただけでは出ません。
    アプリから離れて戻ると、新しい読み取りとして扱います。
- **Multi モード**: 読み続け、見つかった違うコードをすべて集めます（ボタンに件数、上に「3 codes」）。
  - 読めたコードは枠で囲み、新しく読めたコードは黄色で示します。
  - × を押すと、まず「Just scanned」に今回のコードの一覧が出ます。
  - 履歴では「5 codes」のように 1 件にまとまります。開くと一覧になり、各コードから通常の詳細画面に進めます。

### 履歴 / 作成 / 設定（下のタブ）
読み取りに戻るには戻るボタンを押します（履歴と設定では右上のアイコンからも戻れます）。
- **History**: 新しい順で、日付と時刻（`17/10/2026 14:05` のように、設定の Date format に従います）を表示します。名前を付けた項目は、内容の代わりに名前を青字で、少しだけ太い字で表示します。
  - 右上の 🔍 で検索欄を開き、入力するたびに内容・名前・メモ・形式（EAN-13 など）で絞り込みます（空白で区切ると全部を含むものだけ）。All と Favorites のどちらでも使え、戻るボタンか × で閉じます。
    鍵がかかっている間は、保護した項目は検索に含めず、「2 protected items hidden · Unlock」と出ます（タップで認証）。認証後の 60 秒間は普通に検索します。
  - Favorites では、行の右の ≡ をつかんで上下に動かすと並べ替えられ、その順番を覚えます（≡ 以外からはドラッグしません）。Favorites では日付ジャンプのボタンは出ません。
  - 上のタブで All / Favorites を切り替えます。
  - 右上のカレンダーで日付へジャンプ: 日・月・年の 3 つのホイール（並び順は Date format に合わせます。YYYY/MM/DD なら年・月・日）で日付を選ぶと、その日の最初の項目へ移ります。
    選べるのは、いちばん古い項目の日から今日までです。最初は最新の項目の日になっています。
    その日に項目がなければ、それより前でいちばん近い日へ移ります。
  - 履歴の件数に上限はありません（古いものが自動で消えることはありません）。
  - 右へスワイプで削除（UNDO で元に戻せます）、左へスワイプでクリップボードにコピー、タップで詳細。
    行は判定の位置（幅の 30%）で止まります。そこまでは背景が薄い一定の色で、止まったところで本来の濃い色に切り替わります。保護した項目（と保護したコードを含むまとまり）の削除は、60 秒の猶予中でなければ認証が要ります。
  - 作成画面で保存した項目は、日時の横に「Created」と出ます。QR 以外で保存したものは、左の印に形式も出ます。
  - QR 以外のコード（隠しモードで読んだもの）は、左の印に「EAN-13」などの形式を表示します。
  - 保護した項目は、鍵の印、ぼかした仮の文字の行、日時を表示します。内容・名前・種類は出しません。
    ぼかしの下に本物の文字はありません。行の長さも内容とは関係ありません。
    認証後の 60 秒間は、履歴・「Just scanned」・「n codes」の一覧で内容を普通に表示し（小さな鍵の印だけ残ります）、時間が来るとその場でぼかしに戻ります。
- **詳細**: 全文を表示します。
  - 右上: 🔒（保護のオン・オフ）、✎（名前を付ける。空にすると名前を消します）、☆/★（お気に入り）、🗑（削除）。
    🗑 で消すと履歴に戻って UNDO が出ます。UNDO を押すと元に戻り、その詳細画面に戻ります。
  - URL は青い下線付きのリンクで表示し、タップするとブラウザで開きます（設定によって確認ダイアログあり）。
  - 本文のすぐ下の右に小さな「Copy」ボタン（クリップボードにコピー）。
  - その下に 1 行ずつ: 「Share text」「Search the web」（設定の検索 URL で検索）「Recreate this code」（コードを再現する。QR 以外のコードではアイコンが 1 次元バーコードの形）。
    押すと、別の画面ではなく、同じ詳細画面の上部に記号を出します。QR なら QR コード、QR 以外なら読み取ったときと同じ形式です。別の行「Show as QR code」で QR コードとしても出せます。その状態は項目ごとに覚え、もう一度開いても同じ表示です。「Hide」で消すと記憶も消えます。
  - いちばん下に「Memo」欄（複数行）。入力すると自動で保存し、検索の対象にもなります。保護した項目では、認証してから（詳細を開けたときだけ）表示します。
  - 作成画面で保存した QR の項目（Created）は、上に QR コードを表示します。QR 以外で保存した項目は、通常の QR 以外の項目と同じく「Recreate this code」から元の形式で再現できます。
  - tel: / mailto: / SMS / geo: / Wi-Fi には、それぞれの行（電話、メール、地図、Wi-Fi 接続とパスワードのコピー）が上に加わります。
- **コードの再現**: 「Recreate this code」と「Show as QR code」は、同じ詳細画面の上部に白い背景で描きます（余白（クワイエットゾーン）付き）。
  - 対応形式: EAN-13（ISBN を含む）、EAN-8、UPC-A、UPC-E、Code 128、Code 39（Code 32・PZN は内容が Code 39 として正しいときだけ Code 39 で描きます）、Code 93、Codabar、ITF（ITF-14 を含む）、DataMatrix、Aztec、PDF417。
  - DataBar、Telepen、DX Film Edge、EAN のアドオン、MaxiCode、MicroPDF417、Micro QR、rMQR と、内容が形式に合わない（チェックデジットの誤りなど）ときは、「Recreate this code」の行が灰色になり押せません。「Show as QR code」は使えます。
  - コードをタップすると、作成画面と同じく「Max brightness?」と確認してから画面を最大の明るさにします（もう一度タップで通常に戻り、画面を離れても戻ります）。「Hide」で表示を消し、記憶も消します。
- **保護（鍵）**: 詳細画面の鍵ボタンで、その項目を保護します（塗りつぶしの鍵 = 保護中）。
  - 保護をオンにするのに認証は要りません。ただし端末に画面ロック（PIN・パターン・パスワード）がないとオンにできず、設定を開くボタンを出します。
  - 保護した項目を開く、左スワイプでコピーする、保護を外すときは、指紋・顔認証か画面ロックで確認します。
    Android 10 以上は BiometricPrompt（画面ロックでの代替あり）、8.0〜9 は画面ロックの確認画面です。
  - 一度確認すると、そのあと 60 秒間は、開く・コピー・保護を外す・削除のどれでも聞き直しません。
    アプリから離れて 60 秒以内に戻った場合も同じです。
    この間は履歴・設定・詳細の上に「Unlocked · 52s」（詳細では鍵の印と秒数）が出ます。履歴と設定では上のバーの同じ位置に出ます。タップするとすぐに鍵がかかります。
  - 保護した項目の詳細画面は、スクリーンショットと最近使ったアプリの画面に映りません（FLAG_SECURE）。
  - 「n codes」のまとまりの中の保護したコードは、プレビュー・Copy all・Share all に含めません。右スワイプの削除と UNDO はそのまま使えます。
  - あとで画面ロックを外した場合、保護した項目は確認なしで開きます（その旨のメッセージが出ます）。
- **Create**: 上に正方形の記号、そのすぐ下に入力欄があり、1 文字ごとに更新されます。入力欄の下で形式を QR（初期値）・Code 128・EAN-13 / JAN から選びます。
  - QR コードをタップすると、画面の明るさを最大と通常で切り替えます（最大にするときは「Max brightness?」と確認。約 1 秒「Brightness max / normal」と表示）。
    ほかのタブやアプリに移ると通常の明るさに戻ります。
  - キーボードを開くと下のタブを隠し、QR コードを縮めて、QR コードと入力欄の両方が見えるようにします。
  - 誤り訂正 M、必要最小のバージョン、モジュールは整数倍で表示します（にじまない）。
  - ASCII 以外を含む文字列は UTF-8 のバイトモード（ECI 付き）にします。
  - 記号と入力欄の間の小さな「Save to history」で、今の内容を選んだ形式のまま履歴に「Created」として保存します。空のとき、またはその形式に合わないときは押せません。EAN-13 は 12 桁でも 13 桁でも受け付けます（チェックディジットを計算、または確認します）。合わない入力は、ダイアログではなく入力欄の下に短い注意を出します。
    直前に保存したものと同じ内容・形式なら保存せず「Already saved」と出ます。
- **Settings**（オン・オフは右のチェックボックス）:
  - いちばん上: Clear all history（タップに反応するのは「Clear all history」の文字だけ）。右の 2 つのチェックボックス「incl. favorites」「incl. protected」で、
    お気に入り・保護したコードも消すかを選びます（どちらも毎回オフから始まり、覚えません）。オフなら残します。
    確認画面「Delete all history?」に消える件数（保護したコードを含めるときはその件数も）が出ます。
    ボタンの代わりに「Slide to delete」のつまみを右端まで滑らせると消えます。外をタップするか戻るボタンでキャンセルします。
    保護したコードを消すときは認証が要ります（60 秒の猶予あり）。消すものがなければ「Nothing to delete」と出ます。
    上の右端の「スキャナーへ」ボタンは Settings でも出します。「Unlocked」の表示は History と同じ位置です。
  - I'm a lefty（左手モード）、Vibrate on read（読み取り時の振動）
  - Dark mode: 初回は端末の設定に合わせ、その後は自分で選んだ状態を覚えます。
  - Date format（右に現在の形式）: タップで DD/MM/YYYY（初期値）→ MM/DD/YYYY → YYYY/MM/DD と切り替わります。
    履歴・詳細・「n codes」の一覧・日付ジャンプのすべてに使います（区切りは `/`、時刻は 24 時間表記）。
  - Confirm before opening browser（初期値オン）: URL を開くときと Web 検索のときに確認します。
  - Search Engine: 検索 URL（`%s` is replaced by the text）。いつも https で開くので、`https://` は書きません（貼り付けても自動で外します）。
    初期値は `www.google.com/search?q=%s`。空にはできません（ダイアログの GOOGLE で初期値に戻せます）。以前の版で保存した URL は自動で書き換えます（http も https になります）。
  - [Scan non-QR once]（中央の文字だけがタップに反応します）: その回だけ、QR 以外のバーコード（EAN・UPC、Code 128 などの 1 次元コード、DataMatrix、PDF417、Aztec、
    MaxiCode など）を読むスキャナーになります。QR コード・Micro QR・rMQR は読みません。上に「Non-QR」と出ます
    （「Non-QR」をタップするか、× かアプリから離れると終わります）。このモードでは画像からの読み取りも QR を除いて読みます。
    QR 以外の形式は zxing-cpp（arm64-v8a / armeabi-v7a）だけが読むため、ほかの ABI ではこのモードでは何も読めません。
  - About & licenses（このリポジトリへのリンクとライセンス表示）
    - 長押しすると「Export history?」と聞き、履歴をすべて 1 つの JSON ファイル（`qr-reader-history-YYYYMMDD.json`）に書き出します。保存先はファイルの選択画面で選びます。
      内容・形式・日時・名前・メモ・お気に入り・保護・Created・まとまり・お気に入りの並び順を含みます。保護したコードがあれば先に認証が要ります（60 秒の猶予あり）。
      保護したコードも普通の文字で書き出されるので、ファイルの扱いに注意してください。読み込み（インポート）はありません。

## 変更履歴 / Changelog
- **0.12.0**: 履歴のスワイプの判定位置を幅の 55% から 30% に変更。そこまでは背景を薄い一定の色にし、30% で本来の濃い色に切り替えるように。
  / The history swipe now stops and commits at 30% of the row width (was 55%). Before that the background is a constant pale colour; at 30% it switches to the full colour.
- **0.11.0**: 「Recreate this code」と「Show as QR code」を別画面ではなく、同じ詳細画面の上部に表示し、項目ごとにその状態を覚える。「Hide」で消す。再現画面と、そこからの「Save to history」はなくした（すでに履歴のその項目を見ているため）。
  / "Recreate this code" and "Show as QR code" now show the symbol at the top of the same detail page and remember that per item. Hide clears it. The separate Recreate screen, and its "Save to history" action, are removed (you are already on that history item).
- **0.10.0**: 履歴の名前付き項目を青字＋やや太字に。スワイプは判定位置で止まり、そこまでは色を薄く。Create に QR / Code 128 / EAN-13 / JAN の形式切り替えを追加（誤り訂正の設定はなし）。再現画面からも履歴に追加できるように。
  / Named history items are blue and slightly heavy, not bold. A swipe stops at the commit threshold, with the action colour faded until then. Create has a small format switch (QR, Code 128, EAN-13 / JAN). The Recreate screen can save to history.
- **0.9.0**: 「Create this QR code」を「Recreate this code」に変更。QR 以外のコードは元の形式で再現し、「Show as QR code」を別に追加。QR 以外ではアイコンをバーコードの形にし、再現できないときは行を灰色（押せない）に。メモの「(saved automatically)」と明るさ確認の説明文を削除。
  / "Create this QR code" is now "Recreate this code": non-QR codes are redrawn in their original format (barcode icon; greyed out when the format or text can't be recreated), with a separate "Show as QR code". Simpler texts: no "(saved automatically)" on the memo, "Max brightness?" without explanation.

## ビルド
```
./gradlew testDebugUnitTest lintDebug assembleDebug assembleRelease
```
- JDK 17、Android SDK 35、Gradle 8.9、AGP 8.7.3。AndroidX はアプリには入っていません（テストの Robolectric だけ）。
- リリース署名の鍵はリポジトリの外にあります（環境変数 `ZML_KEYSTORE_PROPS` で指定するプロパティファイル）。鍵がなければ未署名でビルドされます。
- リリース APK のネイティブライブラリは arm64-v8a / armeabi-v7a だけです。ほかの ABI では Java 版 ZXing で読み取ります（QR のみ）。
- `app/src/test`: 種類判定、検索 URL（https 固定と移行）、履歴（UNDO・名前・メモ・保護・形式・お気に入りと並び順・Created・検索・保護したコードを残す削除・0.1〜0.6 の履歴の読み込みを含む）、書き出し、バーコード形式名、日付の形式、日付ジャンプ、QR 生成→ZXing で読み戻し、コードの再現（形式の対応と各形式の生成→読み戻し）、画像からの読み取り、スキャン判定、ズーム、画面テストとスクリーンショット。
- `art/`: アイコンの加工スクリプト（白い背景と影を除き、透明な角丸四角だけを切り出す）。

## ライセンス
MIT License © 2026 zmlworks — [LICENSE](LICENSE)。第三者のコンポーネント（zxing-cpp、それに含まれる libzueci と UTF-8 デコーダー、
ZXing、Kotlin 標準ライブラリ）は [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) を参照してください（アプリの About にも同じ内容があります）。
アイコンの絵はユーザーから提供されたものです。「QR コード」は株式会社デンソーウェーブの登録商標です。
