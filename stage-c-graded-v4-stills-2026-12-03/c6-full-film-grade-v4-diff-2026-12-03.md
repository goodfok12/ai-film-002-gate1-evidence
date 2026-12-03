# C6 — 上色 v4：按導演裁決修 v3（Stage C，2026-12-03）

- 性質：**內部測試預覽，不是成片。**v3（`c6-full-film-grade-v3-2026-12-03.md`）的修訂版。導演看過 v3 靜幀後裁決（對話 6b10c826，2026-12-03 13:48）：**S07 琥珀警告撤回 C5 安靜臨床線；S02 暖琥珀保留設計、略加強。**不需新配色提案，直接執行。僅 Stage C 工作副本改動；凍結 Stage B 未動；v1／v2／v3 預覽與靜幀全部保留，未覆蓋。

## 一、改動（只動兩鏡，其餘六鏡與 v3 一個像素未變）

| 鏡 | v3 → v4 |
|---|---|
| **S07** | 數字 79：強橙 `#F28B30` → C5 臨床值 `SC_S07.simValue #F2F5F7`（ calm 淺色）；警告框：深棕底 `#402B1A`＋橙邊 `#E68A39`＋亮橙字 `#FFAC59` → C5 安靜線 `SC_S07.warnBg #DCE6EC`＋`warnBorder #5B7186`＋`warnText #1E2A33`（淺藍灰盒、石板藍邊、深青灰字）。**無紅、無橙、無閃爍、無警報效果。**左螢光青實測波形、[SIM] 石板藍標頭與儀表、底部冰藍進度條全部保留；C5 v1 行為（儀表緩動、邊框不隨警告加粗）不變。導演原則：「79 是數字，不是警報——不要讓視覺設計加上故事沒有的危機。」 |
| **S02** | 暖琥珀保留設計、略加強：`H35 S12 V45 #736D65` → **`H35 S20 V50 #807566`**（python colorsys 算出，token `SC_GRADE_V4.warmAmber`）；釉光 alpha 同步微升——臉部 0.90/0.45 → **0.95/0.55**，肩部 0.55/0.18 → **0.65/0.28**。只染迎光面（臉左上＋左肩）；整臉不染黃、不做橙色填充光；背景仍深青藍；其餘人物仍冷灰。 |

## 二、交付物（`stage-c/out/`，新文件）

| 文件 | 大小 | SHA256 |
|---|---|---|
| `stagec-edit-v2-graded-preview-v4.mp4`（分級 v4 內部預覽，720p／30fps／60.000s，AAC 音頻） | 4,797,955 B | `7babb9a131a6d2075fd6ec661a2c9312758a92501ac34dade195b7448065e5a0` |
| `stagec-edit-v2-graded-video-only-v4.mp4`（視頻軌，中間件） | 3,299,600 B | `db14956a80704fb44487fe931777a355eb82781612738d17a6f477126a3f5fe5` |
| `stills-graded-v4-2026-12-03/s02-f300.png`（S02／f300） | 227,709 B | `818530e6aa5ae1d9caae6866bd9ca674b63e14051552b4b6dbdd7ed3bdbdc40b` |
| `stills-graded-v4-2026-12-03/s07-f1380.png`（S07／f1380） | 245,612 B | `61ce5136910487d5f360b803cdc58d707c09363d2a50bcaa0ecc0ddffaca81af` |

渲染：直接調用 Stage B 的 remotion 二進制＋Stage B 的 Chrome Headless Shell（`chrome-headless-shell-linux64/chrome-headless-shell`），concurrency 1，`TMPDIR=~/workspace/.cache/tmp`；`StageC-Main-Graded` 1800 幀約 2.4 分鐘。日誌 `stage-c/logs/render-stagec-edit-v2-graded-v4.log`。混音：視頻流直接複製，音頻取 `stagec-edit-v2-preview-mix.wav` 轉 AAC 192k（與 v1／v2／v3 相同做法；未用 limiter／compressor／alimiter）。tsc（/tmp 專用配置）**0 錯誤**。

## 三、驗證（實測）

- **視頻**：`ffprobe -count_frames` 實數 **1800 幀**，1280×720，30fps，60.000s。blackdetect 全片僅末尾淡出 59.67–59.97s，無破損鏡頭。
- **音頻未改動（字節級證明）**：混音 WAV SHA256 `502ab01c14dfd124ade422ce99d44f5ece08566d7bd595d3c6de09c45a2e4ec3`，與 edit v2 完全相同；從 v4 預覽抽出的 AAC 音軌 SHA256 `2c6500d136f8d76465e913537c10db549e209df57d8c3c29d65593334d790658`，與 edit v2 預覽抽出的 AAC 音軌**字節相同**。S05 語音起音（780／845 幀）、句間靜音 **267.04 ms** 未變。
- **S05 卡片邊界（v4 預覽實測，親眼看過）**：**f845 僅分句 1**；**f846 兩句齊全**——重定時裁決完整保留。
- **凍結基線未動**：Stage B v2 主視頻 SHA256 仍為 `dc4a5c04…`；edit v2 預覽 `41b1fb82…`、v3 分級預覽 `1cb12647…` 皆未動。
- **S07（親眼看過靜幀＋像素實測）**：數字 79 亮部像素均值 `(222,228,232)`——近白微青，無橙；警告框底像素 `(203,215,223)`——淺藍灰（v3 同點為強橙 `(234,160,88)`）；警告文字深青灰。整鏡讀來安靜、臨床；左螢光青波形與冰藍進度條仍在，[SIM] 標頭仍石板藍。
- **S02（親眼看過靜幀＋像素實測）**：迎光臉部均值 `(120,114,105)`、**R−B=+15**（v3 同區 `(115,114,112)`、R−B=+2）；未迎光臉部 `(98,99,97)`、R−B=−1，仍冷灰；左肩 `(84,83,79)`、R−B=+5。暖意在手機尺寸下可感，臉未染黃、不是橙色填充光——像一點溫度從記憶裡透出來。

## 四、狀態邊界（不變）

面孔仍灰模；S06 仍無呼吸聲；K6b 完整驗收未通過、S05 正式入片資格未批准、1080p 正式渲染未做。v4 僅為內部預覽，待導演看過 S02／S07 兩張修訂靜幀後再定。

## 五、執行備註

- 渲染曾失敗一次：傳給 remotion 的 `--browser-executable` 誤指到 `chrome-headless-shell-linux64` 目錄而非其內的 `chrome-headless-shell` 執行檔（Permission denied, exit 126）。更正路徑後一次成功。正確路徑：`stage-b/remotion/node_modules/.remotion/chrome-headless-shell/linux64/chrome-headless-shell-linux64/chrome-headless-shell`。
- v3 的琥珀 token（`SC_GRADE_V3.simWarnNumber` 等）仍留在 `theme.ts` 作記錄，已無任何引用；未刪除。
- 未送交導演、未上傳 GitHub（按任務指示）。
