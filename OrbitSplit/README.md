# OrbitSplit 上下2層PCB構成（スキャフォールド）

既存の単一プロジェクト `MyKeyBoard/` を残したまま、左右×上下の4基板へ
分割する第一段階の構成です。回路図の分割とERC検証までが今回の範囲で、
PCB配置・配線はまだありません。

## 構成

| プロジェクト | 役割 | 含むシート（既存ファイルを相対パス参照） |
|---|---|---|
| `LeftUpper/` | 左・上段キープレート兼PCB | `30_KEYMATRIX_LEFT`, `50_RGB_LEFT` |
| `RightUpper/` | 右・上段キープレート兼PCB | `31_KEYMATRIX_RIGHT`, `51_RGB_RIGHT` |
| `LeftLower/` | 左・下段メインPCB | `10_POWER_LEFT`, `20_LCD_LEFT`, `40_ENCODER_LEFT`, `70_I2C_LEFT`, `80_FLASH_LEFT`, `90_AUDIO_LEFT`, `100_NFC_LEFT` ＋ ルートの左MCU（U101）周辺 |
| `RightLower/` | 右・下段メインPCB | `11_POWER_RIGHT`, `21_LCD_RIGHT`, `41_ENCODER_RIGHT`, `61_TRACKBALL_RIGHT`（ファイルは `60_TRACKBALL_RIGHT.kicad_sch`）, `71_I2C_RIGHT`, `81_FLASH_RIGHT`, `91_AUDIO_RIGHT` ＋ ルートの右MCU（U102）周辺 |
| `lib/` | 上下基板間コネクタの仮シンボル／仮フットプリント | `OrbitSplit_Stacked.kicad_sym`, `OrbitSplit_Stacked.pretty/` |

- 既存シートファイルはコピーせず、`../../MyKeyBoard/*.kicad_sch` を
  相対パスで参照しています。シートを編集すると元の単一プロジェクトと
  共有される点に注意してください。
- 独立したサブPCBは作らず、上段プレート自体がスイッチ／ダイオード／
  RGBを実装する基板です。
- `90_NFC_RIGHT.kicad_sch` はファイルが存在しますが、元のルート回路図に
  配置されていなかったため、今回の分割にも含めていません（要確認）。
- 元設計のGND用PWR_FLAGは `50_RGB_LEFT` シート内にあったため、
  そのシートを含まない基板（LeftLower / RightLower / RightUpper）の
  ルートにGND用PWR_FLAGを追加しています。

## 基板間コネクタ（仮）

実部品は未確定です。`lib/` のシンボル／フットプリントは
**仮置き（TBD）**であり、実部品の寸法・嵌合高さ・電流定格を
表すものではありません。コネクタ選定後に差し替えてください。

- シンボルは上段用 `StackedConnector_20P_TBD_Upper` と
  下段用 `StackedConnector_20P_TBD_Lower` の2種（電源・RGB_DATAの
  駆動方向をERCで正しく扱うためピン電気タイプが異なります）。
- フットプリント `StackedConnector_20P_TBD` は2×10の仮パッドです。

### 仮ピン割当（未確定）

| Pin | 信号 | Pin | 信号 |
|---:|---|---:|---|
| 1 | GND | 11 | ROW2 |
| 2 | COL0 | 12 | ROW3 |
| 3 | COL1 | 13 | GND |
| 4 | COL2 | 14 | RGB_DATA（ネット名 `RGB_DATA_LED_LEFT/RIGHT`） |
| 5 | COL3 | 15 | GND |
| 6 | COL4 | 16 | RGB_VDD（ネット名 `RGB_VDD_LEFT/RIGHT`） |
| 7 | COL5 | 17 | RGB_VDD |
| 8 | COL6 | 18 | RGB_VDD |
| 9 | ROW0 | 19 | 予備（未接続） |
| 10 | ROW1 | 20 | 予備（未接続） |

信号名には左右で `_LEFT` / `_RIGHT` が付きます（GNDを除く）。
コネクタの向き・ピン1位置・反転・嵌合高さ・接点電流定格・
基板間距離を決めてから割当を確定してください。
RGB_VDD／GNDのピン数はLED最大点灯時の電流で再検討が必要です。

## 検証結果（2026-12-24, KiCad CLI 10.0.9）

| プロジェクト | ERC |
|---|---|
| LeftUpper | 0件 |
| RightUpper | 0件 |
| LeftLower | 0件 |
| RightLower | 0件 |

ネットリストでも、上下両基板でJ1の各ピンが上表のネットに
接続されていることを確認済みです。
（参考: 分割前の単一プロジェクトはERC 0件、DRC 52件＋未接続499件）

## 未確定・要確認

1. 基板間コネクタの実部品（BTB／FPC、極数、基板間隔、向き、電流定格、取付位置）
2. 上下PCB間距離と機構寸法（スイッチ端子、トラックボール光学距離、ホイール露出、LCD FPC）
3. `90_NFC_RIGHT` シートの扱い（右NFCを実装するか）
4. RGB LED型番表記の整合（`SK6805MINI-E` / `SK6812MINI-E`）と最大電流
5. 各基板のPCB作成（外形、配置、配線、DRC、製造データ）

## 次の一手

1. コネクタ候補の選定と仮シンボル／フットプリントの差し替え
2. 上段PCBの外形・キー配置から着手し、下段と位置合わせする
3. 既存単一プロジェクト `MyKeyBoard/` の廃止タイミングを決める
