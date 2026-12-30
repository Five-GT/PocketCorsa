<div align="center">

<img src="Docs/Images/pocket_corsa_logo_transparent.png" alt="POCKET CORSA Logo" width="640"/>

<br/>

[English](README.md) | **日本語**

</div>

---

# POCKET CORSA クイックスタートガイド

Assetto Corsa（アセットコルサ）のMODをスマホ（Android）で走らせるための基本操作ガイドです。

> **⚠️ 注意事項（MOD非同梱）**  
> 本アプリに車両やコースのデータは含まれていません。ご自身でお持ちのAssetto Corsa用MODデータを端末に配置してプレイしてください。

---

## 1. アプリのダウンロード（最新版）

最新版のAPKパッケージは、GitHubの [Releases](https://github.com/Five-GT/PocketCorsa/releases) ページ、または以下のリンクから直接ダウンロードできます。

- 📥 **[PocketCorsa_v0.4.0.apk をダウンロード](https://github.com/Five-GT/PocketCorsa/releases/download/v0.4.0/PocketCorsa_v0.4.0.apk)** (Version 0.4.0 / 約31MB)  
  *(※Google Play外からの直接インストールとなるため、インストール時にAndroidから確認が出た場合は、ブラウザやファイル管理アプリの **「不明なアプリのインストール」** を許可してください)*

---

## 2. 動作環境（システム要件）

アセットコルサ用MODはPC向けの高精細データであるため、快適にプレイするには一定以上の端末スペックが必要です。

| 項目 | 必要動作環境（低画質設定で動作） | 推奨動作環境（標準〜快適） |
| :--- | :--- | :--- |
| **OS** | Android 10.0 以上 (64-bit必須) | Android 12.0 以上 |
| **SoC (CPU/GPU)** | **Antutu 60万〜80万点クラス**<br>(Snapdragon 7s Gen 2 / 778G 等) | **Antutu 100万〜150万点以上**<br>(Dimensity 7400-Ultra / Snapdragon 8 Gen 1〜Gen 2 等) |
| **RAM (メモリ)** | **6GB 以上** | **8GB 〜 12GB 以上** |
| **空き容量** | 5GB 以上 (MOD保存用) | 10GB 以上 |

> **⚠️ スペックおよび動作環境に関する注意事項**  
> - PC用MODはモバイル向けに最適化されていないため、**Antutu 100万点級の端末であっても、ポリゴン数やテクスチャの多い車種・コースでは動作が非常に重くなる場合があります**。  
> - ご使用の端末環境（常駐アプリ、バックグラウンドタスク、メモリ空き容量、発熱状況など）により、**システム要件を満たしている場合であっても正常に動作しない、または強制終了する場合があります**。  
> - 動作が重い・カクつく場合は、**OPTIONS（オプション）** より `MOD TEXTURE QUALITY`（テクスチャ品質）や `SMALL OBJECT DRAW DISTANCE`（小物描画距離）、`STREET LIGHTS`（街灯）を下げて調整してください。

---

## 3. 初回セットアップ（権限許可・フォルダ作成・パス指定）

### ステップ①：ストレージアクセスの許可
1. アプリを初回起動すると、自動的にAndroidの権限設定画面（または許可ダイアログ）が表示されます。
2. 画面の案内に従って **「すべてのファイルへのアクセス」**（Android 11以降の場合。Android 10では通常のストレージアクセス権限）を許可してください。  
   *(※MODを端末のストレージから読み込むために必要な権限です)*

### ステップ②：フォルダの作成 ＆ MODの配置
お使いのスマホのファイル管理アプリ（Files等）やPCとのUSB接続を使い、端末内の好きな場所（Downloadフォルダ等）に3つのフォルダを作成します。

- **車両用フォルダ**（例: `cars`）
- **コース用フォルダ**（例: `tracks`）
- **リプレイ用フォルダ**（例: `replays`）※走行ログが自動保存される空フォルダ

> **💡 重要：MODは必ず「解凍（展開）」して配置してください**  
> ダウンロードしたMODファイル（`.zip`、`.rar`、`.7z` など）は**圧縮されたままでは読み込めません**。  
> 必ず事前に解凍し、中身のフォルダ（`.kn5` や `ui/`、`data.acd` 等が入っているフォルダ）をそのまま各フォルダへ配置してください。

### ステップ③：アプリ側でのパス指定
1. トップメニューの **「OPTIONS（オプション）」** を開きます。
2. 作成した **車両（Cars）・コース（Tracks）・リプレイ（Replays）** の各フォルダをそれぞれ選択して指定します。
3. 指定が完了すると、MODがアプリに読み込まれます（**「SAVE & BACK」** で保存して戻ります）。

---

## 4. オプション設定項目（`OPTIONS`）

トップメニューの **「OPTIONS」** では、パス指定のほか、画面向き・加速モデル・端末に合わせた負荷軽減設定・コントローラー設定を行えます（変更後は **「SAVE & BACK」** で保存します）。

- **画面向き・加速モデル設定**:
  - `SCREEN ORIENTATION`: 画面の向きを `LANDSCAPE`（横画面） / `PORTRAIT`（縦画面）に手動切り替え *(縦画面の OPTIONS では操作利き手 `CONTROL HAND`: `RIGHT HAND` / `LEFT HAND` も選択可能)*
  - `ACCEL MODEL (ONLINE: ALWAYS REAL)`: エンジントルク・ギア比に基づく実車寄りの **`REAL`** と、爽快に走れる **`ARCADE`**（ドリフト時のミニターボ・速度維持・素早い振り返し応答・壁接触時の緩和スライドを備えたアーケードチューニング）を切り替え
- **MODフォルダ指定**:
  - `CAR MOD FOLDER PATH` / `TRACK MOD FOLDER PATH` / `REPLAY SETTINGS`: 車両・コース・リプレイ各フォルダの変更（`BROWSE FOLDER` / `Preset: AppData`）
  - `RE-SCAN MODS`: MODを追加・削除した際の再読み込み
  *(※パスを変更していない場合、`SAVE & BACK` 時の不要なMOD再スキャンは自動的にスキップされます)*
- **リプレイ設定**:
  - `ENABLE REPLAY RECORDING`: 走行自動録画の ON / OFF
  - `OTHER CARS (ONLINE)`: オンライン走行時の他車の記録頻度
- **グラフィック・負荷軽減設定（動作が重い場合）**:
  - `SMALL OBJECT DRAW DISTANCE`: 小物部品（ポール・看板・フェンス等）の描画距離
  - `MOD TEXTURE QUALITY`: テクスチャの解像度・品質切り替え（次回読み込みから反映）
  - `STREET LIGHTS`: 夜間街灯の光源数（`OFF` にすると動作が軽くなります／次回コース読み込みから反映）
- **ドリフト挙動・システム設定**:
  - `DRIFT BALANCE`: ドリフト時のライントレースバランスを10段階で調整（`1 (UNDER++)` 〜 `5 (STD)` 既定 〜 `10 (MAX OVER)`、横画面・縦画面共通）
  - `DRIFT ANGLE`: カウンターアシストの目標ドリフト角を10段階で調整（`1 (SHALLOW 28°)` 〜 `5 (MID 48°)` 〜 `8 (STD 67°)` 既定 〜 `10 (MAX ENTRY 84°)`、深角やケツ進入にも対応）
  - `VIBRATION`: 衝突時・着地・縁石に乗ったときの振動（スマホ本体／コントローラー接続時はゲームパッド振動）の `ON` / `OFF`
  - `CONTROLLER`: ゲームパッド（Xbox / XInput 配列等）のボタン割り当てカスタマイズや `RESET DEFAULTS`（初期化）の設定画面を開きます

---

## 5. 車両選択・スキン・タイヤ・`CAR SETUP`

1. メニュー画面の **「CAR SELECT」** をタップして走りたい車を選択し、**「SELECT CAR」** で決定します。
   - **標準内蔵オリジナル車両** *(外部MOD未導入でもすぐに走行可能)*:
     - **`POCKET CORSA GT`**（`380 bhp / 1,150 kg / RWD / 6-Speed`）
     - **`POCKET CORSA RS`**（`120 bhp / 930 kg / FR / 5-Speed Close-Ratio`）
     - **`POCKET CORSA EX`**（`800 bhp / 1,240 kg / FR GT3 / 6-Speed Sequential`）
2. **スキン・タイヤ変更**: 左右の矢印でカラーリング（`LIVERY: < >`）やタイヤ銘柄（`TYRE: < >`）の切り替えが可能です。
3. **`CAR SETUP`（AC準拠 4輪個別セットアップ ＆ 走行チューニング）**:  
   **CAR SELECT** 画面および **ONLINE** 画面のどちらからでも開けます。車両ごとに3つのプリセットスロット（`PRESET 1` 〜 `3`）へ即時自動保存され、4輪個別／左右同時調整（`L=R SYNC`）、`COPY LEFT -> RIGHT`、`RESET TAB`、`RESET ALL DEFAULT` に対応しています。
   - **`TYRES & ALIGN`**: 4輪個別（`LF`/`RF`/`LR`/`RR`）の空気圧（`TYRE PRESSURE (PSI)`）・キャンバー角（`CAMBER ANGLE (DEG)`）・トー角（`TOE ANGLE (+OUT / -IN)`）、および最大切れ角（`MAX STEER ANGLE (KNUCKLE LOCK)`：55°〜65°等で深角・90°ケツ進入に対応）
   - **`SUSPENSION`**: 4輪個別のバネレート（`WHEEL SPRING RATE (N/mm)`）・車高オフセット（`RIDE HEIGHT OFFSET (mm)`）、前後スタビライザー（`ANTI-ROLL BAR FRONT` / `REAR`）
   - **`DAMPERS`**: 4輪個別の縮み減衰（`DAMPER BUMP / COMPRESSION (Ns/m)`）・伸び減衰（`DAMPER REBOUND / EXTENSION (Ns/m)`）
   - **`DRIVETRAIN`**: LSD（`LSD POWER LOCK (ACCEL)` / `LSD COAST LOCK (DECEL)` / `LSD PRELOAD TORQUE`）、ブレーキバランス（`BRAKE BIAS (FRONT / REAR)`）、ファイナルギア比（`FINAL GEAR RATIO`：各ギアのレブリミット時理論最高速プレビュー付き）
   - **`TUNING`** *(全車共通の走り設定)*:
     - **POWER**: 加速力・エンジン出力の倍率（30%〜400%）
     - **AIR DRAG**: 最高速や伸びに影響する空気抵抗の強さ（25%〜200%）
     - **LATERAL GRIP**: ドリフトの滑りやすさを変える横グリップ倍率（50%〜150%）
     - **BRAKE CURVE**: ペダル操作に応じたブレーキカーブ（`1.0` リニア〜`3.0`、既定 `1.8`）
     - **DRIFT BALANCE** / **DRIFT ANGLE**: 10段階の `DRIFT BALANCE`（既定 `STD (5)`）と `DRIFT ANGLE`（既定 `STD (8)`）をここからも調整可能  
   *(※オンライン走行時はイコールコンディション維持のため `ACCEL MODEL: REAL`、`POWER 70%`、`AIR DRAG 100%`、`LATERAL GRIP 100%` に自動固定されますが、それ以外の `CAR SETUP` 項目（タイヤ・アライメント・サスペンション・ダンパー・駆動系）および `BRAKE CURVE`・`DRIFT BALANCE`・`DRIFT ANGLE` はそのまま反映されます)*

---

## 6. コース・レイアウトの選択（`TRACK SELECT`）

1. メニュー画面の **「TRACK SELECT」** をタップします。
2. 内蔵コースまたは配置したコースMODの一覧から走りたいコースを選択し、**「SELECT TRACK」** で決定します。
   - **標準内蔵オリジナルコース**:
     - **`POCKET CITY`**: 600mマルチゾーンのドリフト＆プレイグラウンド（バンク付きオーバル、オープンジムカーナ、サイクロンボウル、スパイラルタワージャンプ、垂直ループ、スキッドパッド、夜間街灯）
     - **`POCKET INTERNATIONAL CIRCUIT`**: 3kmロングストレート・高速S字・シケイン・16度バンクを備えた全長8.1kmの国際サーキット
     - **`P-Han`**: 名阪Cコース風のテクニカルドリフトコース（815m）
     - **`POCKETOUGE`**: 立体交差・トンネル・渓谷橋を備えた周回峠サーキット（1.4km）
     - **`POCKKO CIRCUIT`**: 日光風のフラットなテクニカルドリフト＆グリップサーキット（1,053m / 12コーナー）
3. 複数レイアウト（ドリフト用、逆走、ショートカット等）が存在するコースは、**「[LAYOUT]」** の矢印でレイアウトの切り替えが可能です。
4. **環境設定**: コース画面では逆走防止（**WRONG WAY**：`ai/fast_lane.ai` を持つコースで有効）や時間帯（**TIME OF DAY**）の設定も行えます。

---

## 7. 車の走らせ方・共通操作

シングル・オンライン共通の操作方法です。端末の向き（または `SCREEN ORIENTATION` 設定）に応じて **横画面（ランドスケープ）** と **縦画面（ポートレート）** が切り替わるほか、**ゲームパッド（コントローラー）** 操作にも対応しています。

### ① 横画面（ランドスケープ）タッチ操作
- **ステアリング（ハンドル）**:  
  画面左側のハンドルをスワイプして操舵（最大900度連動 / スムーズなカウンターアシスト付き）。
- **マルチスライダーペダル（アクセル・ブレーキ・サイド・バック）**:
  - **上へスライド（`GAS ▲`）**: アクセル（スロットル）
  - **左へスワイプ（`◀ BRAKE`）**: フットブレーキ（減速・停止）
  - **右へスワイプ（`DRIFT ▶`）**: アナログサイドブレーキ（スワイプ量に応じたアナログドリフト強度制御に対応。中高速でアクセルを抜いて右へ半分以上入れると深いケツ進入「Entry Throw」が発動し、中央の `GAS ▲` へ戻すと滑らかにグリップへ復帰します）
  - **下へスライド（`▼ REVERSE`）**: バック（リバースギア）
- **シフト操作**:  
  **`AT (AUTO)`** / **`MT (MANUAL)`** の切り替えに対応（選択状態は自動保存。MT時は **`◀ DOWN`** / **`UP ▶`** で変速。AT時は馬力に応じたドリフト中シフト制御・グリップ時キックダウンにも対応）。
- **灯火類・ホーン**:
  - **`LIGHTS`**: ヘッドライト・テールランプの点灯
  - **`HIGH`**: ハイビーム／リトラクタブルヘッドライト操作（対応MOD時）
  - **`EXTRA`**: 追加アニメーション切替（対応MOD時）
  - **`< TURN` / `TURN >`**: 左右ウインカー
  - **`HAZARD`**: ハザードランプ点滅
  - **`HORN`**: 押している間クラクション吹鳴
- **カメラ視点・コックピット位置調整・各種HUDボタン**:
  - **`VIEW`**: 後方視点（`Chase`：ピンチズーム対応）、ドライバー視点（`Cockpit Neck On`：NeckFX風首振りON）、固定ドライバー視点（`Cockpit Neck Off`）を切り替え。コックピット視点中は左上にシート位置調整UIが表示され、車種ごとに位置を保存できます。
  - **`MAP`** / **`MIRROR`**: コースマップ／バックミラー表示の切り替え
  - **`FPS`**: 画面左上のリアルタイムFPS表示の ON / OFF
  - **`RESET`**: コース上に車両を復帰
  - **`MENU`**: 走行を一時停止してメニューダイアログを表示
- **オフライン `NPC` ＆ 追走アシスト（`TANDEM`）**:
  - **`NPC`**: 走行ライン（`ai/fast_lane.ai`）を持つコースでは `NPC` ボタンで `0 → 1 → 2 → 3 → 0` 台のAIドリフト車両（別スキン）を出走させられます。`SIDE`（並走）と `LEAD`（先行走行）のモード切替も可能です。
  - **`TANDEM`** *(横画面専用／NPC出走可能コースおよびオンラインで利用可能)*: タップで `OFF → TNDM 1 → TNDM 2 → TNDM 3 → OFF` に切り替わります（対象をロックオンすると `●` が点灯）：
    - **`TNDM 1`**: 前後車間距離の穏やかな微補正アシスト
    - **`TNDM 2`**: 半自動追走（ライン追従ステアアシスト＋強めの牽引/減速＋追突防止シールド。アクセルは手動操作）
    - **`TNDM 3`**: 全自動ドリフト追走（自動発進/アクセル・先行車ドリフト角同期・バンパー間ギリギリの追従。ユーザー操作でいつでも割り込み可能）
- **HUDレイアウト編集**:
  - **`MOVE UI`** をタップすると編集モードに入り、各種HUDボタン（`MAP`、`MIRROR`、`TANDEM` 等含む）をドラッグで自由な位置へ移動できます（**`DONE [SAVE]`** で保存、**`RESET UI`** で初期配置に戻します）。

### ② 縦画面（ポートレート）タッチ操作
画面を縦向きにすると自動で縦画面UIに切り替わり、片手でも操作できる専用バーチャルパッドが表示されます。
- **バーチャルパッド操作**:
  - **左右スライド**: ステアリング操舵
  - **上スライド / 下スライド**: アクセル / ブレーキ・バック（リバース）
- **ドライブモード切替**:
  - **`GYMKHANA`**: ハンドルを切りながら横または上方向へ素早くフリックしてドリフトへ進入・維持するモード（センター直接タップで解除）
  - **`DRIFT`**: ステアリング量に応じて自動でドリフト状態へ移行し、センター通過中も維持するモード
  - **`GRIP`**: ドリフトアシストなしの純粋なグリップ走行モード
- **縦画面HUDボタン**:
  - **`MAP`**、**`MIRROR`**、**`NPC`**（`SIDE` / `LEAD`）、**`VIEW`**、**`FPS`**、**`RESET`**、**`HAZARD`**、**`LIGHTS`**、**`HORN`**、**`AT`/`MT`**、**`MENU`** を搭載。
- **パッド位置・サイズ編集**:
  - **`MOVE PAD [POS]`** をタップするとパッドやボタンをドラッグ移動でき、パッド右下角のドラッグでサイズ調整も可能です（**`LOCK PAD [SAVE]`** で確定、**`RESET PAD`** で初期化）。

### ③ ゲームパッド（コントローラー）操作
Bluetooth や USB で接続したコントローラー（Xbox / XInput 配列等）で、メニュー操作・走行・リプレイ・ドローンカメラを操作できます。
- **主なデフォルト割り当て（`OPTIONS` → `CONTROLLER` で変更可能）**:
  - **左スティック**: ステアリング
  - **RT / LT**: アクセル（THROTTLE） / ブレーキ・バック（BRAKE / REVERSE）
  - **B**: サイドブレーキ・ドリフト（DRIFT）
  - **RB / LB**: シフトアップ / シフトダウン
  - **Y / View / Menu**: 視点切替 / 車両リセット / ポーズメニュー
- **ゲームパッドのドリフト維持 ＆ 2段階自動復帰**:
  - **`B`** を離してもドリフト／カウンター中はドリフト状態が維持され、誤って反対向きへ振り戻されるのを防ぎます。アクセル操作中に車体がまっすぐ（スリップ角10°未満）になるか、ステアを中立に保つと自然にグリップ走行へ復帰します。また、約24km/h以上でアクセルを離して **`B`** を引くとケツ進入（Entry Throw）が発動します。
- **メニュー・リプレイ画面操作**:
  - **十字キー / 左スティック**: カーソル移動
  - **A / B**: 決定 / キャンセル（戻る）
  - **X / Y**: セクション・リスト移動、`LB / RB`: 左右項目の切り替え
- ※コントローラー操作中は、走行画面上のタッチ操作UI（ハンドルやペダル等）が自動的に非表示になります。

---

## 8. シングルプレイ（`START`）・`RACE MODE`・`LAP RECORDS`
- **フリー走行（`START`）**:
  - トップメニューで車両とコースを選び、**「START」** を押すと即座にコースインします。
  - 単独でのドリフト練習や `CAR SETUP` の詰めだけでなく、**`NPC`** 車両や **`TANDEM`** アシスト（横画面）を使った追走練習も楽しめます。
- **オフラインレース（`RACE MODE`）**:
  - トップメニューの **「RACE MODE」** から、内蔵サーキット（`POCKET INTERNATIONAL CIRCUIT` / `P-Han` / `POCKETOUGE` / `POCKKO CIRCUIT`）や閉ループ `ai/fast_lane.ai` を持つ外部サーキットMODでグリップAIとレースができます。
  - **`LAPS`**（`1`〜`20`周）、**`NPC CARS`**（`1`〜`5`台／自車込み最大6台、プレイヤーは最後尾スタート）、**`AI LEVEL`**（`EASY` / `NORMAL` / `HARD`）を設定して **`START RACE`** で開始します。
  - カウントダウンスタート・ローンチTCS・スリップストリーム・順位/周回HUD（`POS` / `LAP`）・ゴール後リザルト（`RETRY` / `BACK TO MENU`）に対応しています。
- **ラップレコード（`LAP RECORDS`）**:
  - 周回タイム計測に対応したコースでは、コース・レイアウト・物理モード（`REAL` / `ARCADE`）別に車両ごとの自己ベストが自動保存され、トップメニューの **「LAP RECORDS」** から閲覧・削除できます。

---

## 9. オンラインプレイ（`ONLINE`）
Assetto Corsaのマルチサーバー（acServer / AssettoServer）に参加して他プレイヤーと一緒に走行できます。

1. **事前準備**: サーバーで指定されているコース・車両と同じフォルダ名のMODを導入しておきます。
2. メニューの **「ONLINE」** をタップし、サーバーのアドレスとHTTPポート（通常 `8081`）を入力して **「GET INFO」** を押します（よく使うサーバーは **`SAVE SERVER`** で保存し、**`SERVER LIST`** からワンタップで呼び出せます）。
3. 車両・空きスロット（スキン枠）・タイヤを選択し、必要に応じて **`CAR SETUP`** の調整や **`ONLINE PERFORMANCE`**（オンライン軽量化設定）、**`[X] RECORD REPLAY`** を切り替え、**「JOIN」** で接続します。
   - **`ONLINE PERFORMANCE`（オンライン専用軽量化）**: 参加前に **`ONLINE TEX`**（他車テクスチャ上限：`OFF` / `512` / `256` / `128` / `64`）および **`MAX CARS`**（他車最大表示台数：`0 (OFF)` / `2` / `4` / `6` / `8` / `12`）を調整できます。有効時は他車の `_lod` モデル優先・音源共有も自動適用され、オフライン走行やリプレイ・自車の表示品質には一切影響しません。

> **🔗 URLクリックでのワンタップ参加に対応**  
> DiscordやWebサイト等に貼り付けられたAssetto Corsaサーバーの参加URL（`acmanager://...` や `https://acstuff.ru/s/...` 等）をスマホでタップするだけで、ポケコルが起動してサーバー情報が自動入力されます。

4. **オンライン中の専用機能**:
   - **`CHAT`**: テキストチャットの送受信（`/` から始まるサーバーコマンド対応）
   - **`< VIEW` / `VIEW >`**: 他プレイヤーの走行をリアルタイム観戦
   - **`TIMES`**: 順位表の確認
   - **`LAP`**: 周回ラップタイム表示の ON / OFF（計測ラインのあるコースのみ）
   - **`PIT`**: ピットへ戻る
   - **`DRONE`**: ドローンカメラを起動（FREE / FOLLOW / CINEMA）
   - **`HIDE UI`**: すべてのHUDを非表示にして撮影・鑑賞モードに切り替え（画面上端または下端をタップすると右上に **`SHOW UI`** が表示されます）

> **⚠️ 注意事項**  
> オンラインサーバーに接続する際は、`TANDEM` アシスト（特に物理・ステア介入を行う `TNDM 2` / `TNDM 3`）の使用可否を含め、必ず各サーバーのルールを守ってください。

---

## 10. リプレイ機能（`REPLAY THEATER`）
走行したセッションの記録・鑑賞・共有・保存ができる専用機能です。

- **リプレイの再生・共有・削除**:  
  走行終了後やメニューの **「REPLAY」** から、保存された `.pcr` ファイルを **`PLAY REPLAY`** で再生、**`SHARE`** でOSの共有シートから他のアプリ等へ送信、**`DELETE`** で削除できます。共有された `.pcr` リプレイリンクからの取り込み（`IMPORT REPLAY?`）にも対応しています。
- **多彩なカメラワーク ＆ ドローンカメラ（`DRONE`）**:  
  **Chase**（フリーオービット＆ `Reset View` 対応）、**Cockpit Neck On / Off**（シート位置調整付き）、**コースサイドTVカメラ（`TV CAM`）** に加え、自由視点で撮影できる **ドローンカメラ（`DRONE`）** を搭載しています：
  - **`MODE: FREE`**: 画面左半分ドラッグ（バーチャルスティック）で移動、右半分ドラッグで視点操作、`UP` / `DOWN` で上昇・下降、`SPEED: SLOW / MID / FAST`、`RESET`
  - **`MODE: FOLLOW`**: 対象車両を後方から追従し、回り込み・距離・高さを調整可能
  - **`MODE: CINEMA`**: TVのモータースポーツ番組風に自動カット切り替え（`NEXT SHOT` で次のアングルへ）
- **スロー・早送り再生**:  
  再生速度（`SPEED`）の変更やシークバーでの巻き戻し・スキップ、ゲームパッド操作に対応しています。

---

## 11. 注意事項 / 免責事項

- ※本アプリ本体には著作権を有する車両・コース等の商用ゲームデータは一切含まれておりません。
- ※本アプリは、ユーザーが用意したMODファイルを端末内から読み込んで動作します。
- ※CSPで保護されたMODについては正常に表示することができません。こちらにつきましては今後も対応予定はありません。
- ※本アプリ本体は、Unityを用いてゼロから設計された完全なオリジナルアプリ（Assetto Corsaを含む他アプリ由来のコード不使用）となります。そのためAssetto Corsaとは挙動が異なります。
- ※本プロジェクトは Kunos Simulazioni、Digital Bros、505 Games とは一切関係のない個人による非公式プロジェクトです。
- ※各MODはAssetto Corsa向けに制作されたものであり、本アプリおよび各MOD製作者様は相互に無関係です。本アプリに関するMOD製作者様へのお問い合わせはご遠慮ください。
- ※本アプリの使用（または使用不能）によって生じたいかなる損害・不利益・トラブル等に関しても、製作者および関係者は一切の責任を負いません。すべて自己責任にてご利用ください。

---

## 12. 利用規約・クレジット・サードパーティライセンス（`CREDITS / LICENSE`）

### クレジット・リンク
- **企画 / 開発**: [ファイヴ](https://github.com/Five-GT)
- **技術協力**: [Noel “Excël” Minamino](https://github.com/NoelMinamino)
- **GitHub**: https://github.com/Five-GT/PocketCorsa
- **X**: `@f_i_v_e`
- **YouTube**: https://www.youtube.com/@ファイヴ_5

Copyright 2026 ファイヴ

### 利用規約・テレメトリについて（アプリ内 `CREDITS` タブより）
- 本アプリケーションは個人による非商用およびシミュレーション研究目的のために無償で提供されています。クローズドソースであり、リバースエンジニアリング、商用利用、および無断再配布を禁止します。
- ユーザーが読み込むMODデータに関するすべての権利および責任は、各ユーザーおよび権利者に帰属します（非提携・免責事項の詳細は「11. 注意事項 / 免責事項」をご参照ください）。
- 本アプリケーションは、安定性向上および品質改善のみを目的として **Firebase Analytics** および **Firebase Crashlytics** を使用し、匿名の利用イベント、端末・OSのハードウェア情報、クラッシュレポートを収集しています。個人情報やユーザー自身のMODファイルが収集・アップロードされることはありません。
- 本アプリケーションで使用しているオープンソースのサードパーティソフトウェアライセンスは以下の通りです（アプリ内トップ画面右下の **CREDITS / LICENSE** → **LICENSES** タブからも確認できます）。

### サードパーティソフトウェアに関する通知（Third-Party Software Notices）
本アプリケーションには以下のサードパーティ製ソフトウェアコンポーネントが組み込まれています：

1. **Firebase Unity SDK / External Dependency Manager for Unity** — Copyright (c) Google LLC — **Apache License, Version 2.0**
2. **DirectXTex** — Copyright (c) Microsoft Corporation — **MIT License**

<details>
<summary>サードパーティライセンス全文を表示（Apache License 2.0 / MIT License）</summary>

```text
THIRD-PARTY SOFTWARE NOTICES AND INFORMATION

This application incorporates the following third-party software components:

================================================================================
1. Firebase Unity SDK / External Dependency Manager for Unity
================================================================================
Copyright (c) Google LLC

                                 Apache License
                           Version 2.0, January 2004
                        http://www.apache.org/licenses/

   TERMS AND CONDITIONS FOR USE, REPRODUCTION, AND DISTRIBUTION

   1. Definitions.

      "License" shall mean the terms and conditions for use, reproduction,
      and distribution as defined by Sections 1 through 9 of this document.

      "Licensor" shall mean the copyright owner or entity authorized by
      the copyright owner that is granting the License.

      "Legal Entity" shall mean the union of the acting entity and all
      other entities that control, are controlled by, or are under common
      control with that entity. For the purposes of this definition,
      "control" means (i) the power, direct or indirect, to cause the
      direction or management of such entity, whether by contract or
      otherwise, or (ii) ownership of fifty percent (50%) or more of the
      outstanding shares, or (iii) beneficial ownership of such entity.

      "You" (or "Your") shall mean an individual or Legal Entity
      exercising permissions granted by this License.

      "Source" form shall mean the preferred form for making modifications,
      including but not limited to software source code, documentation
      source, and configuration files.

      "Object" form shall mean any form resulting from mechanical
      transformation or translation of a Source form, including but
      not limited to compiled object code, generated documentation,
      and conversions to other media types.

      "Work" shall mean the work of authorship, whether in Source or
      Object form, made available under the License, as indicated by a
      copyright notice that is included in or attached to the work
      (an example is provided in the Appendix below).

      "Derivative Works" shall mean any work, whether in Source or Object
      form, that is based on (or derived from) the Work and for which the
      editorial revisions, annotations, elaborations, or other modifications
      represent, as a whole, an original work of authorship. For the purposes
      of this License, Derivative Works shall not include works that remain
      separable from, or merely link (or bind by name) to the interfaces of,
      the Work and Derivative Works thereof.

      "Contribution" shall mean any work of authorship, including
      the original version of the Work and any modifications or additions
      to that Work or Derivative Works thereof, that is intentionally
      submitted to Licensor for inclusion in the Work by the copyright owner
      or by an individual or Legal Entity authorized to submit on behalf of
      the copyright owner. For the purposes of this definition, "submitted"
      means any form of electronic, verbal, or written communication sent
      to the Licensor or its representatives, including but not limited to
      communication on electronic mailing lists, source code control systems,
      and issue tracking systems that are managed by, or on behalf of, the
      Licensor for the purpose of discussing and improving the Work, but
      excluding communication that is conspicuously marked or otherwise
      designated in writing by the copyright owner as "Not a Contribution."

      "Contributor" shall mean Licensor and any individual or Legal Entity
      on behalf of whom a Contribution has been received by Licensor and
      subsequently incorporated into the Work.

   2. Grant of Copyright License. Subject to the terms and conditions of
      this License, each Contributor hereby grants to You a perpetual,
      worldwide, non-exclusive, no-charge, royalty-free, irrevocable
      copyright license to reproduce, prepare Derivative Works of,
      publicly display, publicly perform, sublicense, and distribute the
      Work and such Derivative Works in Source or Object form.

   3. Grant of Patent License. Subject to the terms and conditions of
      this License, each Contributor hereby grants to You a perpetual,
      worldwide, non-exclusive, no-charge, royalty-free, irrevocable
      (except as stated in this section) patent license to make, have made,
      use, offer to sell, sell, import, and otherwise transfer the Work,
      where such license applies only to those patent claims licensable
      by such Contributor that are necessarily infringed by their
      Contribution(s) alone or by combination of their Contribution(s)
      with the Work to which such Contribution(s) was submitted. If You
      institute patent litigation against any entity (including a
      cross-claim or counterclaim in a lawsuit) alleging that the Work
      or a Contribution incorporated within the Work constitutes direct
      or contributory patent infringement, then any patent licenses
      granted to You under this License for that Work shall terminate
      as of the date such litigation is filed.

   4. Redistribution. You may reproduce and distribute copies of the
      Work or Derivative Works thereof in any medium, with or without
      modifications, and in Source or Object form, provided that You
      meet the following conditions:

      (a) You must give any other recipients of the Work or
          Derivative Works a copy of this License; and

      (b) You must cause any modified files to carry prominent notices
          stating that You changed the files; and

      (c) You must retain, in the Source form of any Derivative Works
          that You distribute, all copyright, patent, trademark, and
          attribution notices from the Source form of the Work,
          excluding those notices that do not pertain to any part of
          the Work; and

      (d) If the Work includes a "NOTICE" text file as part of its
          distribution, then any Derivative Works that You distribute must
          include a readable copy of the attribution notices contained
          within such NOTICE file, excluding those notices that do not
          pertain to any part of the Work, in at least one of the
          following places: within a NOTICE text file distributed
          as part of the Derivative Works; within the Source form or
          documentation, if provided along with the Derivative Works; or,
          within a display generated by the Derivative Works, if and
          wherever such third-party notices normally appear. The contents
          of the NOTICE file are for informational purposes only and
          do not modify the License. You may add Your own notices
          within Derivative Works that You distribute, alongside or
          as an addendum to the NOTICE file from the Work, provided
          that such additional notices cannot be construed as modifying
          the License.

      You may add Your own copyright statement to Your modifications and
      may provide additional or different license terms and conditions
      for use, reproduction, or distribution of Your modifications, or
      for any such Derivative Works as a whole, provided Your use,
      reproduction, and distribution of the Work otherwise complies with
      the conditions stated in this License.

   5. Submission of Contributions. Unless You explicitly state otherwise,
      any Contribution intentionally submitted for inclusion in the Work
      by You to the Licensor shall be under the terms and conditions of
      this License, without any additional terms or conditions.
      Notwithstanding the above, nothing herein shall supersede or modify
      the terms of any separate license agreement you may have with
      Licensor regarding such Contributions.

   6. Trademarks. This License does not grant permission to use the trade
      names, trademarks, service marks, or product names of the Licensor,
      except as required for reasonable and customary use in describing the
      origin of the Work and reproducing the content of the NOTICE file.

   7. Disclaimer of Warranty. Unless required by applicable law or
      agreed to in writing, Licensor provides the Work (and each
      Contributor provides its Contributions) on an "AS IS" BASIS,
      WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or
      implied, including but not limited to any warranties or conditions
      of TITLE, NON-INFRINGEMENT, MERCHANTABILITY, or FITNESS FOR A
      PARTICULAR PURPOSE. You are solely responsible for determining the
      appropriateness of using or redistributing the Work and assume any
      risks associated with Your exercise of permissions granted under this
      License.

   8. Limitation of Liability. In no event and under no legal theory,
      whether in tort (including negligence), contract, or otherwise,
      unless required by applicable law or agreed to in writing, shall
      any Contributor be liable to You for damages, including any direct,
      indirect, special, incidental, or consequential damages of any
      character arising as of the Work or out of the use or inability to
      use the Work (including but not limited to damages for loss of
      goodwill, work stoppage, computer failure or malfunction, or any and
      all other commercial damages or losses), even if such Contributor
      has been advised of the possibility of such damages.

   9. Accepting Warranty or Additional Liability. While redistributing
      the Work or Derivative Works thereof, You may choose to support,
      and/or accept liability, indemnity, or other obligations consistent
      with this License. However, in accepting such obligations, You may
      act only on Your own behalf and on Your own responsibility, and not
      on behalf of any other Contributor, and only if You accept to indemnify,
      defend, and hold each Contributor harmless from any liability
      incurred by, or claims arising against, such Contributor by reason
      of your accepting any such warranty or additional liability.

   END OF TERMS AND CONDITIONS


================================================================================
2. DirectXTex
================================================================================
Copyright (c) Microsoft Corporation.

MIT License

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

</details>
