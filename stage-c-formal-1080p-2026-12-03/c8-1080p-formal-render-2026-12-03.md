# C8 — 1080p 全片正式渲染（Stage C 分級 v4，2026-12-03）

- 性質：**正式 C8 渲染，不是測試。**導演（用戶）2026-12-03 22:50 明確授權「正式渲 1080p」。管線試渲已於同日 22:43 通過（見 `c8-1080p-full-film-test-2026-12-03.md`）。
- 渲染對象：`StageC-Main-Graded`（分級 v4 全片，S07 安靜臨床線、S02 琥珀略加強），60 秒／1800 幀。
- 簡化定稿背景：2026-12-03 22:37 用戶定調「就是很普通的一个视频，没必要搞那么复杂」；ChatGPT C2 執行方案 v0.2：臉不動（M-01 靜態／灰模）、不找真人表演、不用外部 I2V、S06 沒真實呼吸就靜默、其他沿用 v4；目標先拿到一支完整可播的 1080p 成片。

## 一、方法（與試渲完全相同，僅改輸出檔名；未改任何合成源碼）

```sh
cd stage-c/remotion
~/workspace/goals/goal/hidden_files/ai-film-002/stage-b/remotion/node_modules/.bin/remotion render src/index.ts StageC-Main-Graded \
  ../out/stagec-edit-v2-graded-1080p-video-only.mp4 \
  --scale=1.5 \
  --browser-executable=/home/hatch/workspace/goals/goal/hidden_files/ai-film-002/stage-b/remotion/node_modules/.remotion/chrome-headless-shell/linux64/chrome-headless-shell-linux64/chrome-headless-shell \
  --concurrency=1
# 音頻：視頻流直接複製，音頻取 stagec-edit-v2-preview-mix.wav 轉 AAC 192k（與 v4 相同做法；未用 limiter／compressor／alimiter）
ffmpeg -y -i stagec-edit-v2-graded-1080p-video-only.mp4 -i stagec-edit-v2-preview-mix.wav \
  -map 0:v -map 1:a -c:v copy -c:a aac -b:a 192k -shortest stagec-edit-v2-graded-1080p.mp4
```

- 環境：`TMPDIR=~/workspace/.cache/tmp`；峰值記憶體以 Python 包裝每 0.5 秒採樣渲染進程樹 RSS（`/tmp/render-1080p-formal-wrapper.py`）。
- 日誌：`stage-c/logs/render-1080p-formal-2026-12-03.log`。
- 角標：**未加「AI 生成」角標**——導演決定（經 ChatGPT 建議：AI-FILM-002 是獨立電影項目，不應為遵循抖音日常集數規則臨時加角標；如發布平台要求 AI 標識，發布時按平台規則另行處理，不燒進畫面）。合成源碼未動，渲染內容與試渲完全一致。

## 二、交付物（`stage-c/out/`，正式檔名，無 TEST 後綴）

| 文件 | 大小 | SHA256 |
|---|---|---|
| `stagec-edit-v2-graded-1080p-video-only.mp4`（視頻軌，中間件） | 5,705,290 B | `22847198567cf6348ba01784cc2aa0659645260d5b96b051458c9600a22e3ab6` |
| `stagec-edit-v2-graded-1080p.mp4`（成片，視頻＋AAC 音頻） | 7,203,613 B | `0e45aa75b682bfa8bdc6d08a3d87f1bf40a05ff03329386286b0a7d986787f1e` |

- **決定性驗證**：正式視頻軌與正式成片與試渲文件**字節完全相同**（SHA256 一致），渲染是確定性的；試渲的全部驗證結論（1.5× 真實縮放、PSNR、分級）直接適用。
- 渲染用時：視頻軌 **378.7 秒（約 6.3 分鐘）**，concurrency 1，exit 0；混音約 2.4 秒。

## 三、驗證（本輪實測，正式文件）

### ffprobe

- 視頻：H.264／**1920×1080**／30fps／**1800 幀**（`-count_frames` 實數）／60.000s。
- 音頻：AAC／48kHz／立體聲／~194k／60.000s。

### 音頻未改動（字節級證明）

- 混音 WAV SHA256 `502ab01c14dfd124ade422ce99d44f5ece08566d7bd595d3c6de09c45a2e4ec3`，與 edit v2 完全相同。
- 從正式成片、試渲、v4 預覽抽出的 AAC 音軌**字節相同**，完整 SHA256：
  `9b87d31eafb2b4a9156cb5a53bbba391939b3c744c91c1f67a26a9b8dca02461`
  （試渲記錄截斷寫作 `9b87d31eafb2b4a9…`；v4 記錄寫的 `2c6500d1…` 是記錄錯誤，實測三支文件一致。）

### 分級抽查（正式文件抽幀，像素實測）

- S02 f300：暖色區（R−B>10）位於 x 836–1010、y 316–494，區域均值 R−B **+11**（v4 記錄 lit face 為 +15；差異來自取樣範圍，方向與量級一致）；全幀均值 R−B −9，背景三處取樣 R−B −11／−11／−8——迎光臉暖琥珀仍在、背景深青藍、未迎光區冷灰。
- S07 f1380：橙色像素 **0**（v3 的橙 (234,160,88) 已無）；近白數字像素均值 **(205,216,224)**、質心 (1502,689)，近白微青；警告框色域像素均值 **(203,215,223)**、與 v4 記錄完全一致；螢光青波形像素存在（bbox x 98–1758、y 174–1018）。

### 峰值記憶體 K10a（本輪量測）

- **渲染進程樹峰值 RSS 1462.0 MB**（渲染開始後 29.6 秒時）。試渲為 1480.6 MB（27.1 秒時），同量級；全程無 OOM。

### 凍結基線與試渲文件未動（渲染後重算）

- Stage B v2 主視頻 `dc4a5c04…`、v4 720p 預覽 `7babb9a1…`、v4 視頻軌 `db14956a…`、混音 WAV `502ab01c…` 皆未動。
- 試渲文件 `stagec-edit-v2-graded-1080p-TEST.mp4` 未動（`0e45aa75…`）。

## 四、結論

- C8 正式 1080p 渲染**完成**：1920×1080／1800 幀／60 秒，分級 v4，音頻與 v4 一致，無角標，峰值記憶體約 1.46 GB。
- 本文件即正式成片 `stagec-edit-v2-graded-1080p.mp4`（`0e45aa75…`）。未送交導演審查、未上傳 GitHub——發布與對外提交仍待導演決定。
