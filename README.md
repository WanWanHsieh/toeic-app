# 多益單字 App

用 **KK 音標拼音拆解**和 **FSRS 間隔重複演算法**記多益單字的 PWA（可安裝的網頁 App）。手機加到主畫面就能像 App 一樣使用，也能離線。

**線上使用：<https://wanwanhsieh.github.io/toeic-app/>**

![首頁：待複習、今日新字、學習設定](docs/images/home.png)

## 這個專案想解決的問題

背單字常見兩個困難：**看到字不會念**、**背了很快忘**。

- 不會念 → 把每個字拆成「字母 → KK 發音」的小段，例如 negotiate 拆成 `ne [nɪ]`、`go [go]`、`ti [ʃɪ]`…，並標出重音和不發音的字母。
- 很快忘 → 用 FSRS 演算法依每個字的記憶狀況安排下次複習時間，目標記憶率 90%。

## 功能

- **看字回想**：看單字和 KK 先自己念、想意思，再看答案自評（忘記／困難／記得／簡單）
- **聽音拼字**：聽發音拼出單字，自動判斷對錯；學過「看字回想」後才會出現
- 每日新字數可調整、可選發音聲音
- 單字列表、深色模式、離線使用

## 技術重點

- **FSRS 排程（`js/fsrs.js`）**：自己實作 FSRS v4.5 的簡化版，使用官方預設的 17 個權重參數，依「記憶穩定度」與「難度」計算下次複習間隔；卡片狀態分為 new → learning → review，忘記後進入 relearning。
- **純前端、不需建置**：原生 JavaScript＋CSS，沒有框架與打包工具；學習進度存在 `localStorage`。
- **離線（`sw.js`）**：service worker 預先快取所有檔案，開啟時先回傳快取、同時在背景更新。
- **資料品質檢查（`tools/validate.js`）**：用 Node 腳本檢查每個字的拆解是否正確（所有字母段串起來要等於單字、所有發音段串起來要等於 KK），並和參考 IPA 比對，列出需要人工確認的發音。
- **批次新增單字（`tools/merge.js`）**：把 `tools/batches/` 的 JSON 批次檔合併進 `data/words.js`，以 id 去重。

## 在電腦上執行

```bash
python -m http.server 5180
```

開啟 <http://localhost:5180>

檢查單字資料：

```bash
node tools/validate.js
```

## 檔案結構

| 檔案 | 用途 |
|---|---|
| `data/words.js` | 單字資料（目前 100 字） |
| `js/fsrs.js` | FSRS 複習排程 |
| `js/app.js` | 畫面與學習流程 |
| `css/style.css` | 樣式（支援深色模式） |
| `sw.js`、`manifest.webmanifest` | 離線快取與安裝設定 |
| `tools/` | 單字資料檢查與合併腳本、批次檔 |

## 單字資料格式

每個字的 `chunks` 把單字拆成「字母 → KK 發音」的小段：

```js
{ t: "ti", k: "ʃɪ", s: 1, n: "ti 在這裡念 [ʃɪ]" }
// t: 字母　k: KK 發音　s: 1 主重音 / 2 次重音　silent: true 不發音　n: 提示文字
```

## 已知限制

- 目前只有 100 字，是驗證「拼音拆解＋FSRS」學習方式的原型；完整題庫（4,000 多字、模擬測驗、閱讀、文法）在 [toeic-vocab 多益單字通](https://github.com/WanWanHsieh/toeic-vocab)。
- 學習進度只存在目前這台裝置的瀏覽器，清除瀏覽資料會一起清掉。
