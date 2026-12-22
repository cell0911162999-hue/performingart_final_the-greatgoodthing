# CLAUDE.md — 《下一頁，我們明天見》網站維護規範

這份文件給之後在這個 repository 工作的 Claude Code 看。每次接到修改需求，先讀完這份再動手。

## 專案是什麼

- 劇場遊戲期末展演（繪聲繪影）小組的創作企劃網站，內容是改編自《天大好事》的四幕後設童話音樂劇《下一頁，我們明天見》。
- 正式網站：https://cell0911162999-hue.github.io/performingart_final_the-greatgoodthing/
- 部署方式：GitHub Pages，「Deploy from a branch」，來源為 `main` 分支根目錄。合併進 `main` 後，GitHub 會自動跑「pages build and deployment」更新網站，不需要其他步驟。
- 原本在 Claude Artifact 上開發，v1.18 起改在這個 repository 維護。

## 檔案結構

```
index.html     整個網站（HTML + CSS + JavaScript + 內嵌 SVG），唯一的網站原始碼
README.md      專案說明
CLAUDE.md      本文件
CHANGELOG.md   版本紀錄
.gitignore
.nojekyll      讓 GitHub Pages 直接提供靜態檔，不經過 Jekyll 處理
```

## 不能做的事

1. **不拆檔**：維持單一 `index.html`。CSS、JS、資料都留在裡面，除非使用者明確要求拆分。
2. **不導入框架或建置工具**：不用 React、Vue、Vite、Webpack、npm 套件、TypeScript。只用 HTML、CSS、Vanilla JavaScript、SVG。
3. **不改創作內容**：劇本台詞、舞臺指示、原創歌詞、創作理念、角色設定、象徵說明，一個字都不要自己改。使用者要求修改時，只改指定的部分，改完在 PR 裡逐條列出改了哪些字。錯字也先回報，不要順手修。
4. **不改部署**：不換網址、不建新 repository、不改用 Vercel / Netlify 等平台、不改 GitHub Pages 設定、不加 GitHub Actions 部署流程。
5. **不直接推 `main`、不自己合併 PR**：一律在工作分支提交，開 Pull Request，等使用者確認後由使用者合併。
6. **不做沒被要求的改版**：視覺、版面、配色、字體、動畫節奏都維持原樣。發現可以改進的地方，寫在 PR 說明或回覆裡提出建議，不要直接改。

## 呈現語言

網站是要交給教授的正式成果，用語維持完成作品的口吻：不加「暫定」「初稿」「提案」「待討論」「尚未定稿」之類的草稿標示或內容標籤，也不寫「小組內部」「供討論」這類工作稿說明。新增內容時照這個口吻寫。

## 使用者的工作方式

- 使用者不使用終端機，也沒有本機開發環境。所有操作都在雲端完成，成果以 PR 交付。
- 回覆用繁體中文。說明要具體：改了什麼、在哪一段、怎麼確認的。避免空泛的形容和套話。
- 不要叫使用者在自己電腦上跑指令。

## 每次修改的流程

1. 讀需求，確認範圍。範圍不清楚、或會動到劇本／歌詞／理念時，先問。
2. 在工作分支修改 `index.html`。
3. **更新版本號**：頁尾 `版本：v1.xx` 加一（例如 v1.18 → v1.19），`更新日期` 改成當天日期（YYYY-MM-DD）。版本號只出現在頁尾，用 `grep -n "版本：v" index.html` 找。
   - 只改文件（README、CLAUDE.md、CHANGELOG.md 等）、沒動 `index.html` 的話，不升版本號，CHANGELOG 記在「未發布」或對應的維護紀錄即可。
4. **更新 CHANGELOG.md**：在最上面新增一個版本段落，寫日期和變更內容。劇本或歌詞有改動的，要寫出是哪一場、哪一首。
5. **檢查功能**（見下方清單），用 Playwright 開 `index.html` 實測，不能只看程式碼。
6. 提交（commit message 用繁體中文或英文皆可，寫清楚版本號與改動），推到工作分支，開 Pull Request。
7. PR 說明包含：版本號、改了什麼、檢查結果、需要使用者特別確認的地方。

## 功能檢查清單

每次改完至少確認以下項目，並確認瀏覽器 console 沒有 JavaScript 錯誤：

| 區塊 | 檢查內容 |
|---|---|
| 導覽列 | 8 個錨點連結可跳轉；捲動時目前區塊會高亮 |
| 完整劇本連結 | 導覽列「完整劇本」按鈕、首頁主視覺「閱讀完整劇本（Google 文件）」與 06 區的連結，共 3 處，都指向 Google 文件且另開分頁 |
| 01 故事概述 | 正常顯示 |
| 02 創作理念 | 正常顯示 |
| 03 四幕架構 | 4 張幕卡（`#timeline`）、比較表 4 列（`#cmpTable`）、時間長條（`#tbars`）；幕卡上的曲目連結可跳到歌詞 |
| 04 雙線敘事 | 泳道圖（`#lanes`）與情緒曲線（`#curve`）有內容 |
| 05 全劇動畫 | 舞臺 SVG 顯示；上一句／播放／下一句可操作，台詞與進度條會跟著變；場次列表可點 |
| 06 分幕劇本 | 4 個幕別分頁可切換；共 11 場；全部展開／全部收合有作用；場次與歌曲互相連結可跳轉 |
| 07 音樂與歌詞 | 7 首曲目；旋律在四幕的再現圖有內容 |
| 08 象徵與呼應 | 7 張象徵卡 |
| 匯出 | 「匯出」打開對話框；Markdown／純文字可切換；「複製全部」出現「已複製」；「關閉」可關掉 |
| 版面 | 手機寬度（390px）不會出現水平捲軸；淺色與深色模式都可閱讀 |

## 程式碼重點（方便定位）

- 所有內容資料都在 `<script>` 一開頭：`ACTS`（四幕）、`SC`（11 場劇本，單行很長的 JSON）、`SONGS`（曲目與歌詞）。註解寫著劇本內容與 Google 文件同步。
- `SC[].scr` 每一行格式是 `[種類, 角色, 文字]`，種類：`d` 舞臺動作、`n` 旁白、`say` 台詞、`sing` 歌詞。
- 使用者狀態存在瀏覽器 `localStorage`，key 為 `tdhs-plan-v1`（記住目前分頁等）。改 key 名稱會讓既有訪客的狀態失效，不要隨便改。
- 匯出內容由 `build()` 函式組成。
- 字體由 Google Fonts 載入（Noto Serif TC、Noto Sans TC），載不到時有系統字體備援。
- Google 文件共編連結：`https://docs.google.com/document/d/1z0vet4oy_GypM9_SiTnjEkkYLQ-U7EeRbEBVyr-5VAc/edit?usp=drivesdk`（出現 3 處：導覽列、首頁主視覺、06 分幕劇本，修改時要一起改）。

## 本機檢查方式（給 Claude Code）

環境已預裝 Chromium 與 Playwright，可以直接 `require('playwright')`。以 `file://` 開 `index.html` 即可測試；Google Fonts 連不到不影響功能，可在測試時攔截掉。
