Welcome to the RC24_ESP_NOW wiki!

## 🚀 技適対応・ESPマイコン換装用ラジコンファームウェア（ESP-NOW）

本プロジェクトは、先達の偉大な修理事例やノウハウをリサーチし、その成果を共有・発展させる精神に基づき、糸魚川で活動する私（おもちゃクリニックゆりかご 代表 ToyDr.わたなべ）の責任で公開しています。

安価なWi-Fi通信マイコン **ESP-WROOM-02 (ESP-02)** を活用し、技適マークのない古い2.4GHzラジコンを、日本の法律（電波法）に完全適合した「安心・安全なラジコン」へと蘇らせるためのプログラムです。
<p align="center">
<img width="60%" alt="250920_RC24" src="https://github.com/user-attachments/assets/2848ddc7-0e38-44e9-8e20-8f7d54332ac8" />
</p>

*※安価なESP-02のほか、入手容易なESP32-C3-WROOM-02でも使えるように、両方のスケッチを同梱しています。
なお私の開発環境は Arduino IDE 2.3.10、esp32ボードは 最初は `v3.2.1` でしたが、その後に `v3.3.12` を使っています。*


> [!NOTE]
> ### 📥 最新データのダウンロードについて（v1.2.0正式リリースまで）
> 開発元（名張市つつじが丘おもちゃ病院様）の公開ダウンロードファイルは随時更新されます。次のアップデートがあったときは、本リポジトリへの反映は しばらく様子を見て、安定後に **v1.2.0（安定版）** としてリリース予定です。
> 
>> それまでの間、最新の回路図およびプログラム一式をダウンロードするには、
> リポジトリ右上にある緑色の **`[ <> Code ]`** ボタンをクリックし、メニューの一番下にある **`Download ZIP`** から一括ダウンロードできます。
> 若しくは、[ここをクリックしてください。 ⬇️](https://github.com/ToyDr-W/RC24_ESP_NOW/archive/refs/heads/main.zip)
> ダウンロード（42.3 MBのZIPファイル）が直ちに開始されます。
>
> ---
>
> ### 📥 Downloading the Latest Data (Prior to v1.2.0 Official Release)
> The file made available for download by the developer (Nabari City Tsutsujigaoka Toy Hospital) is updated periodically. When a new update is released, it will not be immediately incorporated into this repository; instead, we will monitor it for a while, and once it has proven stable, we plan to release it as **v1.2.0 (stable version)**.
> 
> In the meantime, [please click here to download ⬇️](https://github.com/ToyDr-W/RC24_ESP_NOW/archive/refs/heads/main.zip) the latest circuit diagrams and the complete set of programs. The download (42.3 MB ZIP file) will begin immediately.
> 

---

## 📂 リポジトリの構成

本リポジトリには以下のデータが含まれています。

| フォルダ・ファイル名 | 内容 |
| :--- | :--- |
| `RC24NOW/` | ESP-02用のソースコード / ファームウェア（従来安定版） |
| `RC24NOW32/` | ESP32-C3用のソースコード / ファームウェア（従来安定版） |
| `RC24_ESP02_BDY_REV2/`<br>`RC24_ESP02_CTR_REV2/` | **ESP-02 改訂2版（ベータ版・最新推奨）**のソースコード |
| `RC24_ESP32C3_BDY_REV2/`<br>`RC24_ESP32C3_CTR_REV2/` | **ESP32-C3 改訂2版（ベータ版・最新推奨）**のソースコード |
| `RC24_ESP8684_BDY/`<br>`RC24_ESP8684_CTR/` | **ESP8684-WROOM-02C用（ベータ版）**のソースコード |
| `RC24_ESP02_BDY_REV/`<br>`RC24_ESP02_CTR_REV/` | ESP-02 改訂初版（旧検証版）のソースコード |
| `RC24_ESP32C3_BDY_REV/`<br>`RC24_ESP32C3_CTR_REV/` | ESP32-C3 改訂初版（旧検証版）のソースコード |
| `Circuit_Schematic/` | 電子回路図・書き込み配線図データ（REV / REV2 共通使用可） |
| `document/` | デバイス別調整マニュアル（電源監視・狭角スティック調整）・設定ガイド |
| `Original_Document/` | オリジナル開発元の解説資料・参考画像 |

---

## 🌟 このプログラムで「できること」（プロジェクトの特徴）

私を含めシニアドクターの方々が現場ですぐに応用できるよう、このプログラムが果たす役割をシンプルに整理しました。

*   **⚡ ボタン一発で自動ペアリング**
    *   送信機（コントローラー）と車体の電源を入れるだけで、お互いの電波を自動で見つけ出し、一瞬で接続が完了します。
*   **🚗 レバーの動きに合わせた滑らかな加減速（PWM制御）**
    *   プロポのレバーの傾き加減に合わせて、実車のようにゆっくり発進したり、スピードを上げたりする「無段階のスピード調整」ができます。
*   **🚀 多彩なギミックの操作（ターボ＆汎用出力）**
    *   前進・後進・右左折だけでなく、スピードが一気に上がる「ターボボタン」や、電飾・ギミック用の「汎用スイッチ（プッシュボタン操作）」を車体側へ出力できます。
*   **🛑 電波が切れたときの「自動ブレーキ機能」（暴走防止）**
    *   万が一、通信が途切れたり電波が届かなくなったりした場合は、プログラム内のタイマーが異常を検知し、**0.2秒以内にすべてのモーターを安全に緊急停止**させます。子どもたちの足元でラジコンが暴走する危険を未然に防ぎます。

### ✨ 改訂版（REV2 / ESP8684）で追加した臨床向け拡張機能

車体側の電源容量が小さいトイラジコンや、複数台が同時に走るおもちゃ病院の現場でも安心して使えるよう、以下の保護・最適化機能を追加しています（`REV2` および `ESP8684` 版共通）。

- **🔋 2段階の電源電圧監視・ローバッテリー保護**
  - 車体側の電源電圧（ESP32-C3 / ESP8684 は電池の直接分圧監視、ESP-02 は内蔵 `ESP.getVcc()` 監視）を常時チェックします。電圧が低下すると出力を50%に制限してLED点滅で知らせ、限界電圧に達すると自動停止して過放電やマイコンの瞬間リセットを防ぎます。
- **🔒 1対1の混信防止（RAM固定）＆3秒自動再接続**
  - 車体は最初に受信した送信機のMACアドレスを記憶し、他の送信機からの混信を無視します。電波が途絶えると **0.2秒** で安全停止し、送信機の電源を切って **3秒** 経過すると記憶を自動解除して再ペアリング待機へ復帰します。
- **🕹 狭角スティック＋直列分圧抵抗への最適化**
  - トイラジコン特有の可動角度が狭い操縦桿に合わせ、4回平均フィルタ・中心不感帯（`VR_DEADZONE`）・フル出力到達幅（`VR_MAX_SPAN`）の調整により、全開まで滑らかに加速できます。
- **🛡 Hブリッジ貫通電流防止 ＆ ソフトスタート**
  - 前後進や左右の急な切り返し時に1周期のニュートラルを自動挿入し、モータードライバの焼損や過電流リセットを防ぎます。
<p align="center">
<img width="40%" alt="250920_RC24_CTR (4)" src="https://github.com/user-attachments/assets/152f625d-9f30-4170-841a-1466d5137f5f" />
<img width="40%" alt="250926_ESP02_VTR" src="https://github.com/user-attachments/assets/8d26ec9c-0fd8-49ab-bacf-5a5c39c2b48c" />
<br>
<img width="40%" alt="250922_RC24_BDY (6)" src="https://github.com/user-attachments/assets/009e8f9c-b476-49ed-9875-21c0b7df5490" />
<img width="40%" alt="250927_RC24_No2 (4)" src="https://github.com/user-attachments/assets/53dbb4ea-41d3-4428-a5cd-c00c4c7d9d7d" />
<br>
<a href="https://github.com/user-attachments/files/34935448/RC24_ESP02_cost.pdf"><img width="60%" alt="RC24_ESP02_cost" src="https://github.com/user-attachments/assets/69c97c81-3907-42e0-af9e-acaad97ee604" /></a>
<br>
</p>
開発元でファームウェア書き込み済みの アセンブリを実費頒布 していましたが、「価格高騰のため頒布を当面休止します。(2026年8月)」と、ご案内がありました。
当方の手持ち在庫も残り少ないですが、いざマイコン換装の対象となる案件では躊躇することなく使っていきたいので、本リポジトリにノウハウを登録しておきます。

---

## ⚖️ ライセンスとオリジナル開発者への謝辞

本プログラムの根幹となる素晴らしい設計やアイデアは、**名張市つつじが丘おもちゃ病院 院長 Dr.大泉氏**が築き上げられた卓越した技術と成果物に基づいています。

この素晴らしい先行技術の存在があったからこそ、私たちは2.4GHzラジコンの適法修理という「ハイテク治療」の恩恵にあずかることができています。開発者様への深い敬意と感謝とともに、本プログラムを改変して再配布・共有される場合は、オリジナルと区別できるよう「改変した旨」を付記していただくようお願いいたします。

---

## 🔄 改訂履歴 (Change Log)

<details>
<summary>クリックして詳細を展開 / Click to view details</summary>

### 📄 本リポジトリの更新情報
- **2026/12/27**: **v1.1.0-beta.4** **ESP32-C3 改訂2版（`RC24_ESP32C3_BDY_REV2` / `CTR_REV2`）および ESP-02 改訂2版（`RC24_ESP02_BDY_REV2` / `CTR_REV2`）を追加**。ESP8684版で確立した最新仕様（車体側の厳密な相手MAC固定・200ms無通信安全停止・3秒無通信での自動ペアリング解除復帰、送信機側の4回平均フィルタおよび狭角スティック＋直列分圧抵抗対応カーブ、Hブリッジ貫通電流防止）を全機種へ横展開。あわせて各デバイス専用の電源監視・スティック調整マニュアルを整備。
- **2026/12/26**: v1.1.0-beta.3 **ESP8684版（`RC24_ESP8684_BDY` / `CTR`）のプログラムおよび換装用回路図3点（決定版）を大幅刷新**。車体側の厳密なペアリング管理（最初の送信機MAC固定・他者無視・200ms無通信全停止・3秒無通信での相手固定解除＆再ブロードキャスト復帰）を実装。コントローラー側はトイラジコン特有の狭角スティック特性に合わせ、直列分圧抵抗を **2.2kΩ** へ見直しスケッチの計算式を最適化。あわせて回路図3点（車体・コントローラー・書き込み配線）のGND記号統一・配線分離・定数確定を実施。
- **2026/12/23**: v1.1.0-beta.2 ESP02改訂版（`RC24_ESP02_REV`）の換装用回路図3点（1.車体側 / 2.コントローラー側 / 3.書き込み配線図）を追加。コントローラー側のモード切替SWをオリジナル回路と同じ **11番ピン（IO3 / RXD）** へ修正し、Arduino IDE ボード設定ガイドを追記。
- **2026/12/22**: v1.1.0-beta.1 ESP02改訂版・ESP32-C3改訂版・ESP8684版のベータ版スケッチ、回路図、調整マニュアルを追加
- **2026/11/16**: v1.0.2 `専用wiki/Home` の内容をTOPページの `README` にも取込み集約して `README` を全面改修 
- **2026/11/16**: v1.0.1 本リポジトリへ登録時の `初版wikiページ` を別名で `wiki/v1.0.0_Proto` として作成 
- **2026/10/14**: v1.0.0 （GitHub開始時、安定版） 2026/3/31 汎用駆動の機能追加。

### 📄 Repository Update History (Change Log)

- **2026/12/27**: **v1.1.0-beta.4** **Added revised 2nd beta firmware for ESP32-C3 (`RC24_ESP32C3_BDY_REV2` / `CTR_REV2`) and ESP-02 (`RC24_ESP02_BDY_REV2` / `CTR_REV2`)**. Backported the latest enhancements from the ESP8684 version to all platforms—including strict receiver MAC locking with 200ms failsafe stop and 3-second auto-unpair recovery, 4-sample ADC averaging with proportional curves optimized for narrow-angle toy RC sticks, and H-bridge shoot-through protection—along with device-specific adjustment manuals.
- **2026/12/26**: v1.1.0-beta.2 **Updated the firmware and finalized all three schematics/wiring diagrams for the ESP8684 version (`RC24_ESP8684_BDY` / `CTR`)**. Implemented strict pairing management on the receiver (locking the first controller's MAC address in RAM, ignoring other transmitters, 200ms failsafe stop, and auto-unpairing after 3 seconds of signal loss to resume broadcasting). Optimized the transmitter's proportional control curve for narrow-angle toy RC sticks using a **2.2kΩ** series voltage-divider resistor, and standardized all ground symbols, pin annotations, and wiring layouts across the three schematics.
- **2026/12/23**: **v1.1.0-beta.2** Added three updated schematics/wiring diagrams for the ESP-02 revised version (`RC24_ESP02_REV`: 1. Body/Receiver, 2. Controller/Transmitter, 3. Programming Wiring). Fixed the controller mode switch pin from IO2 to **Pin 11 (IO3 / RXD)** to match the original circuit and prevent boot failures. Added the Arduino IDE board configuration guide.
- **2026/12/22**: **v1.1.0-beta.1** Added beta sketches, circuit schematics, and adjustment manuals for the revised ESP-02, ESP32-C3, and ESP8684 versions.

</details>

---

## 📄 参考文献・リンク

具体的な配線パターンや、元基板からメインICを取り外す際の臨床テクニックについては、以下の解説ブログを併せてご参照ください。
*※外部サイトは Ctrl（MacはCmd）キーを押しながらクリックすると別タブで開けます。*

*   👉 **オリジナル開発者様の解説記事**
    *   [名張市つつじが丘おもちゃ病院：２．４ＧＨｚラジコン用ファームウェア（ＥＳＰ－ＷＲＯＯＭ－０２）の改善（汎用駆動を追加） ↗](https://tutujith.blog.fc2.com/blog-entry-1029.html)
<p align="center">
<img width="39%" alt="ESP-WROOM-02_CTRL_CCP" src="https://github.com/user-attachments/assets/a9ddf03c-3e60-4a19-b9c3-4ca1d41fa6a8" />
<img width="40%" alt="２．４ＧＨｚラジコン用ファームウェア（ＥＳＰ０２）の改善（汎用駆動を追加）換装回路図コントローラ側フルアクション" src="https://github.com/user-attachments/assets/fe277228-8867-4b7e-8af7-2bb15f8f4378" />
<br>
<img width="42%" alt="２．４ＧＨｚラジコン用ファームウェア（ＥＳＰ０２）の改善（汎用駆動を追加）換装回路図車体側" src="https://github.com/user-attachments/assets/14c3ed89-d3ba-4a07-8d90-aa1ed9a19012" />
<img width="37%" alt="２．４ＧＨｚラジコン用ファームウェア（ＥＳＰ０２）開発ボード回路図" src="https://github.com/user-attachments/assets/3ec03dbf-f80e-4f93-9d7f-6da58c180ffc" />
</p>

*   👉 **おもちゃ修理「電子カルテ」（ToyDr.わたなべ個人ブログ）**
    *   [「技適マークなし」のラジコンを、適法に治療する方法 ↗](https://blog.canpan.info/charts/archive/491)
<p align="center">
<img width="40%" alt="250920_RC24_CTR (2)" src="https://github.com/user-attachments/assets/31204058-d2ee-49a4-8827-f2ee287ff22a" />
<img width="40%" alt="250922_RC24_BDY (2)" src="https://github.com/user-attachments/assets/ab47b118-2cfa-4d05-a44c-23b41224e521" />
</p>

---

#### 1. 事前の専用ライブラリ準備（初回のみ）
**ESP8684-WROOM-02C（ESP32-C2）** は Arduino IDE 公式のボードマネージャでは標準非表示（未サポート扱い）です。
以下の手順で専用ライブラリを導入してください（詳細は `document/` 内の **『ESP32-C2 (ESP8684) 用 Arduino IDE 開発環境の構築ガイド』** を参照）。

1. **「ツール」→「ボード」→「ボードマネージャ」** を開き、`esp32`（by Espressif Systems）の **バージョン `3.3.12` 専用** をインストールします（※`3.2.1` など他バージョンでは `bootloader_dio_60m.elf does not exist` エラーになります）。
2. 本リポジトリの **Releases ページ**（`https://github.com/ToyDr-W/RC24_ESP_NOW/releases`）からビルド済みライブラリ（`esp32c2-libs-3.3.12.zip`）をダウンロード・解凍します。
3. 解凍した中身を `%LOCALAPPDATA%\Arduino15\packages\esp32\tools\esp32c2-libs\3.3.12` 直下に配置します。
4. `%LOCALAPPDATA%\Arduino15\packages\esp32\hardware\esp32\3.3.12\boards.txt` を開き、`esp32c2.hide=true` の行頭に `#` を付けてコメントアウト（`# esp32c2.hide=true`）して保存します。

#### 2. ツールメニューの推奨設定一覧
Arduino IDE を再起動したあと、上部の **「ツール」** メニューを以下の通り設定してください。

| 設定項目 | 設定値 | 備考・注意点 |
| :--- | :--- | :--- |
| **ボード (Board)** | **`ESP32C2 Dev Module`** | **【重要】**「ESP8684」ではなく「ESP32C2」を選択 |
| **Upload Speed** | **`115200`** | 手作り書き込み基板での通信エラーを防ぐため推奨 |
| **Flash Frequency** | **`60MHz`** | 構築ガイド推奨設定 |
| **Flash Mode** | **`DIO`** | **【推奨】** QIOよりも互換性・安定性が高く、確実な書き込みが可能 |
| **Flash Size** | **`2MB (16Mb)`** | お手持ちのモジュール容量に合わせる（ESP8684-WROOM-02C は 2MB） |
| **Partition Scheme** | **`Minimal (1.3MB APP/700KB SPIFFS)`** | プログラム領域を確保するため選択 |

## 🛠 Arduino IDE ボード設定（ESP-WROOM-02-N4 用）

ボードマネージャーで `esp8266` を選択後、**「ツール」メニュー**を以下のとおり設定して書き込んでください。

| 項目 | 設定値 | 備考 |
| :--- | :--- | :--- |
| **Board（ボード）** | `Generic ESP8266 Module` | ESP-WROOM-02 共通 |
| **Crystal Frequency** | `26 MHz` | 変更不可（40MHzにすると動作しません） |
| **Flash Size** | `4MB (FS:2MB OTA:~1019KB)` | **N4（4MB版）** 推奨（※1MB版は `1MB (FS:64KB OTA:~470KB)`） |
| **Flash Mode** | `DOUT (compatible)` | 書き込み失敗・起動不能を防ぐ安全設定 |
| **Reset Method** | `no dtr (aka ck)` | 手動の `[BOOT SW]` / `[RESET SW]` 操作時に選択 |
| **Erase Flash** | `Sketch + WiFi Settings` | 過去のWi-Fi設定残留による通信トラブル防止 |
| **CPU Frequency** | `80 MHz` | 標準クロック（省電力・安定動作） |

## 🛠 Arduino IDE Board Settings (for ESP-WROOM-02-N4)

After selecting `esp8266` in the Boards Manager, configure the **Tools** menu as follows before uploading:

| Item | Setting | Notes |
| :--- | :--- | :--- |
| **Board** | `Generic ESP8266 Module` | Common setting for ESP-WROOM-02 |
| **Crystal Frequency** | `26 MHz` | Do not change (will not work at 40 MHz) |
| **Flash Size** | `4MB (FS:2MB OTA:~1019KB)` | Recommended for **N4 (4MB)** (*Use `1MB (FS:64KB OTA:~470KB)` for 1MB models*) |
| **Flash Mode** | `DOUT (compatible)` | Safe setting to prevent upload failures and boot issues |
| **Reset Method** | `no dtr (aka ck)` | Select when using manual `[BOOT SW]` / `[RESET SW]` buttons |
| **Erase Flash** | `Sketch + WiFi Settings` | Prevents connection issues caused by leftover Wi-Fi credentials |
| **CPU Frequency** | `80 MHz` | Standard clock (power-saving and stable operation) |

---

### 💻 Arduino IDE ツールメニュー推奨設定（ESP32-C3-WROOM-02 用）
Arduino IDE Board Settings (for ESP32-C3-WROOM-02)

書き込み前に、Arduino IDE 上部の **「ツール」** メニューを以下の通り設定してください。

| 設定項目 | 設定値 | 備考・注意点 |
| :--- | :--- | :--- |
| **ボード (Board)** | **`SP32C3 Dev Module`** | **【重要】**「esp32」の中から「ESP32C3」を選択します |
| **Upload Speed** | **`115200`** | 手作り書き込み基板や配線での通信エラーを防ぐため低速・安定に設定 |
| **Flash Mode** | **`DIO`** | 同上、これを標準設定とする |
| **Flash Size** | **`2MB (16Mb)`** または **`4MB (32Mb)`** | お手持ちのモジュールの容量に合わせて選択（通常 2MB で動作可） |
| **Partition Scheme** | **`Default` (または `Minimal SPIFFS`)** | プログラム領域が不足する場合は Minimal SPIFFS 等を選択 |
| **USB CDC On Boot** | **`Disabled`** | 外付け USB-シリアル変換器（TXD/RXD）でシリアルモニタを見るため無効化 |

</details>

---

### 💻 Arduino IDE ボードマネージャー設定（ESP8684-WROOM-02C / ESP32-C2 用）
Arduino IDE Board Configuration for ESP8684-WROOM-02C (ESP32-C2)

※**ESP8684-WROOM-02C** の中身は **ESP32-C2** チップです。
Arduino IDE の一覧に「ESP8684」という名前は出てこないため、必ず以下の設定を行ってください。

<details>
<summary><b>⚙️ ESP8684 (ESP32-C2) 用のボードマネージャー・書き込み設定を表示する</b></summary>

#### 1. 事前のパッケージ準備（初回のみ）
1. Arduino IDE のメニューから **「ファイル」→「基本設定」** を開き、「追加のボードマネージャのURL」に以下が登録されていることを確認します。
   ```text
   https://espressif.github.io/arduino-esp32/package_esp32_index.json
   ```
2. **「ツール」→「ボード」→「ボードマネージャ」** を開き、`esp32`（by Espressif Systems）の **バージョン 3.0.0 以降** をインストールします（※古い v2.x 系では ESP32-C2 が選択できず、スケッチもコンパイルエラーになります）。

#### 2. ツールメニューの推奨設定一覧
書き込み前に、Arduino IDE 上部の **「ツール」** メニューを以下の通り設定してください。

| 設定項目 | 設定値 | 備考・注意点 |
| :--- | :--- | :--- |
| **ボード (Board)** | **`ESP32C2 Dev Module`** | **【重要】**「ESP8684」ではなく「ESP32C2」を選択します |
| **Upload Speed** | **`115200`** | 手作り書き込み基板や配線での通信エラーを防ぐため低速・安定に設定 |
| **CPU Frequency** | **`120MHz (WiFi)`** | 標準設定（変更不要） |
| **Flash Mode** | **`DIO`** | 標準設定（変更不要） |
| **Flash Size** | **`2MB (16Mb)`** または **`4MB (32Mb)`** | お手持ちのモジュールの容量に合わせて選択（通常 2MB で動作可） |
| **Partition Scheme** | **`Default` (または `Minimal SPIFFS`)** | プログラム領域が不足する場合は Minimal SPIFFS 等を選択 |
| **USB CDC On Boot** | **`Disabled`** | 外付け USB-シリアル変換器（TXD/RXD）でシリアルモニタを見るため無効化 |

</details>

---

### 🧪 ESP02改訂版（v1.1.0-beta）回路図・書き込み配線図【検証中】
ESP-WROOM-02 Revised Schematics & Wiring Diagrams (v1.1.0-beta.1)

※現在フィールドテスト中の改訂版（`RC24_ESP02_REV`）用図面です。
改訂版ピン配置は、オリジナル版と一部GPIOが異なります。

安定稼働実績のある従来版は、上の「参考文献・リンク」内のオリジナル回路図をご参照ください。

<details>
<summary><b>📐 ESP02改訂版 回路図・配線図（3点）を表示する / Click to view revised schematics</b></summary>

#### １．車体側（受信機 / BDY）換装用回路図

<p align="center">
<img width="60%" alt="1_RC24_ESP02_BDY_REV_Schematic" src="https://github.com/user-attachments/assets/2a4a3521-f442-4336-b181-231a85be27ff" />
</p>

#### ２．コントローラー側（送信機 / CTR）換装用回路図

<p align="center">
<img width="60%" alt="2_RC24_ESP02_CTR_REV_Schematic" src="https://github.com/user-attachments/assets/b6c7231f-761f-4108-ab2a-bbd29d9f8e9d" />
</p>

#### ３．ESP-WROOM-02 書き込み配線図

<p align="center">
<img width="60%" alt="3_RC24_ESP02_Wiring_Diagram" src="https://github.com/user-attachments/assets/cbe83da1-9ead-4413-be4f-1a08a8e665ea" />
</p>

</details>

### 🧪 ESP02改訂2版（v1.1.0-beta）回路図・書き込み配線図【検証中】
ESP-WROOM-02 Revised 2nd Schematics & Wiring Diagrams (v1.1.0-beta.3)

※現在フィールドテスト中の改訂2版（`RC24_ESP02_REV2`）は、ハードウェア（回路・配線）は上記の改訂版（`RC24_ESP02_REV`）図面のまま、一切変更することなくそのまま使用できます。

---

### 🧪 ESP8684-WROOM-02C (ESP32-C2) 版（v1.1.0-beta）回路図・書き込み配線図【検証中】
ESP8684-WROOM-02C Schematics & Wiring Diagrams (v1.1.0-beta.2)

※現在フィールドテスト中のベータ版（ `RC24_ESP8684_BDY` / `RC24_ESP8684_CTR` ）用図面です。
Arduino IDE ではボードに **`ESP32C2 Dev Module`** 、Upload Speed に **`115200`** を選択して書き込んでください。

<details>
<summary><b>📐 ESP8684版 回路図・配線図（3点）を表示する / Click to view ESP8684 schematics</b></summary>

#### 1. 車体側（受信機 / BDY）換装用回路図

<p align="center">
<img width="60%" alt="1_RC24_ESP8684_BDY_Schematic" src="https://github.com/user-attachments/assets/3ff926b5-e0e5-433d-a59e-ca442908e425" />
</p>

#### 2. コントローラー側（送信機 / CTR）換装用回路図

<p align="center">
<img width="60%" alt="2_RC24_ESP8684_CTR_Schematic" src="https://github.com/user-attachments/assets/4c13712c-6a1c-4e0d-a2f5-c56dcf00d1a3" />
</p>

#### 3. ESP8684-WROOM-02C 書き込み配線図

<p align="center">
<img width="60%" alt="3_RC24_ESP8684_Wiring_Diagram" src="https://github.com/user-attachments/assets/5139b2b0-2e5b-4734-ab87-48324bba2bdb" />
</p>

</details>

---

### 🧪 ESP32-C3-WROOM-02 (ESP32C3) 改訂版（v1.1.0-beta）回路図・書き込み配線図【検証中】
ESP32-C3-WROOM-02 Revised Schematics & Wiring Diagrams (v1.1.0-beta.3)

※現在フィールドテスト中の改訂版（ `RC24_ESP32C3_BDY_REV` / `RC24_ESP32C3_CTR_REV` ）用図面です。
改訂版ピン配置は、オリジナル版と一部GPIOが異なります。

安定稼働実績のある従来版は、上の「参考文献・リンク」内のオリジナル開発者のブログから回路図をご参照ください。

<details>
<summary><b>📐 ESP32C3改訂版 回路図・配線図（3点）を表示する / Click to view ESP32C3 Revised schematics</b></summary>

#### 1. 車体側（受信機 / BDY）換装用回路図

<p align="center">
<img width="60%" alt="1_RC24_ESP32C3_BDY_REV_Schematic" src="https://github.com/user-attachments/assets/03341d0a-3f82-4b84-bdfe-22e5c081f13d" />
</p>

#### 2. コントローラー側（送信機 / CTR）換装用回路図

<p align="center">
<img width="60%" alt="2_RC24_ESP32C3_CTR_REV_Schematic" src="https://github.com/user-attachments/assets/97af45ca-bed1-4bf4-a9f2-61930f86cff9" />
</p>

#### 3. ESP32-C3-WROOM-02 書き込み配線図

<p align="center">
<img width="60%" alt="3_RC24_ESP32C3_Wiring_Diagram" src="https://github.com/user-attachments/assets/f8c5e331-ebaf-4cc5-a634-f01b23b4f059" />
</p>

</details>

### 🧪 ESP32-C3-WROOM-02 (ESP32C3) 改訂2版（v1.1.0-beta）回路図・書き込み配線図【検証中】
ESP32-C3-WROOM-02 Revised 2nd Schematics & Wiring Diagrams (v1.1.0-beta.3)

※現在フィールドテスト中の改訂2版（ `RC24_ESP32C3_BDY_REV2` / `RC24_ESP32C3_CTR_REV2` ）は、ハードウェア（回路・配線）は上記の改訂版（`RC24_ESP32C3_REV`）図面のまま、一切変更することなくそのまま使用できます。
