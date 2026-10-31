# 驗收版影片

主片：`customer-portrait.mp4`；無旁白配樂版：`customer-portrait-music-only.mp4`。

54秒、1920×1080、60fps，H.264／AAC。中文字幕為 `captions.vtt`，已掛到互動教學頁的原生影片播放器，可切換開關。字幕依每句文字分配時段，沒有逐字強制對齊驗證。

正式聲音為9段 Gemini 3.8 Flash TTS / Kore；實際請求見 segments.json。來源畫面為983×552真實線上截圖，1080p輸出不代表圖表增加原生細節；細字請回到互動報表查看。

編輯入口：`film.js`（確定性畫面）、`build_film.py`（旁白時間軸及字幕）、`mix_audio.py`（混音）、`finish.py`（交付封裝與量測）。HyperFrames執行版本0.8.172。poster.png與contact-sheet.jpg提供封面與畫面索引。

僅本地驗收；未部署Vercel，未修改Power BI原模型、原報表或Obsidian來源筆記。
