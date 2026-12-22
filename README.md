# 《下一頁，我們明天見》創作企劃網站

劇場遊戲期末展演「繪聲繪影」小組的共同創作平台。整理改編自《天大好事》的四幕後設童話音樂劇《下一頁，我們明天見》，內容包括創作理念、四幕架構、雙線敘事、全劇舞臺動畫、分場劇本、原創歌詞與音樂設計。

- 正式網站：https://cell0911162999-hue.github.io/performingart_final_the-greatgoodthing/
- 劇本共編（Google 文件）：https://docs.google.com/document/d/1z0vet4oy_GypM9_SiTnjEkkYLQ-U7EeRbEBVyr-5VAc/edit?usp=drivesdk
- 目前版本：v1.20（版本紀錄見 [CHANGELOG.md](CHANGELOG.md)）

## 網站內容

| 編號 | 區塊 | 內容 |
|---|---|---|
| 01 | 故事概述 | 故事簡介與內容標示說明 |
| 02 | 創作理念 | 改編方向與核心問題 |
| 03 | 四幕架構 | 起承轉合四幕、比較表、時間分配 |
| 04 | 雙線敘事 | 童話王國與現實世界兩條線的交會點、情緒曲線 |
| 05 | 全劇動畫 | 以 SVG 舞臺逐句播放全劇 |
| 06 | 分幕劇本 | 十一場暫定場次，可依幕切換、展開或收合 |
| 07 | 音樂與歌詞 | 七首曲目的原創歌詞與旋律在四幕的再現 |
| 08 | 象徵與呼應 | 故事中的意象 |

右上角「匯出」可以把整份企劃輸出成 Markdown 或純文字，複製後貼到共用文件。

## 技術

- 整個網站是單一 `index.html`，使用 HTML、CSS、原生 JavaScript 與內嵌 SVG，不需要安裝或建置。
- 透過 GitHub Pages 從 `main` 分支發布。`main` 有新的合併後，網站會自動更新。

## 維護方式

修改需求交給 Claude Code 處理。Claude Code 會在工作分支修改、檢查功能、更新版本號與 CHANGELOG，再開 Pull Request。確認沒問題後把 PR 合併進 `main`，網站就會更新。詳細規範見 [CLAUDE.md](CLAUDE.md)。
