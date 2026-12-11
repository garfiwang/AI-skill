# 法拍屋專屬 PPT 色彩識別規範與版型技能 (foreclosure-pptx)

[![Version: v1.0.0](https://img.shields.io/badge/Version-v1.0.0-blue.svg)](./CHANGELOG.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](../../LICENSE)
[![Category](https://img.shields.io/badge/Category-Presentation-Real_Estate-green.svg)](../../README.md)

> **一句話介紹**：專為法拍屋代標、不動產稅務與實務案例簡報打造的 PPTX 視覺規範與版型技能，採用「Office 內建調色盤直選」12 色系統與 9 大實戰版型，支援新建簡報與既有簡報一鍵換色。

---

## 🌟 為什麼需要這個技能？（解決的核心痛點）

1. **業務團隊改簡報找不到色碼**：傳統自訂色碼每次都要查 Hex，這套規範 100% 對應 PowerPoint「佈景主題色彩」與「標準色彩」，滑鼠直選不出錯。
2. **法拍資訊密度高、風險重點不明顯**：透過語意紅（`#C00000` 不點交／筆錄瑕疵）、綠（`#00B050` 點交）、藍（`#002060` 法規實價）、黃（`#FFFF00` 試算高亮）建立瞬間可讀的視覺層級。
3. **跨風格簡報整併視覺不統一**：提供問大師（深棕＋米白）與其他風格轉換至「法拍屋色彩」的 1 對 1 精確對照表，確保整套課程與案例簡報風格一致。

---

## 🚀 觸發關鍵詞（Trigger Keywords）

在對話中輸入以下任一關鍵詞即可立即啟動此技能：

* `套用法拍屋色彩`
* `法拍屋色彩規範`
* `法拍屋色彩`
* `做一份法拍屋簡報`
* `法拍屋簡報`
* `物件說明書簡報`
* `法拍屋版型`
* `轉成法拍屋配色`

---

## 🛠️ 核心色彩系統與工作流程

### 1. 12 大標準色（Office 調色盤直選）
- **品牌尊榮金系列**：品牌主金 `#BF9000`、深古銅金 `#7F6000`、亮香檳金 `#FFD966`、柔和淡金 `#FFF2CC`（另含 5 段式金箔漸層公式）
- **畫布與文字中性色**：畫布純白 `#FFFFFF`（90%+ 留白）、表格淺灰底 `#F2F2F2`、細線框灰 `#D9D9D9`、權威炭黑 `#262626`
- **法拍實戰功能語意色**：風險／不點交 `#C00000`、安全／點交 `#00B050`、試算高亮黃 `#FFFF00`、法規／數據藍 `#002060`

### 2. 支援雙模式作業
- **模式 A（新建簡報）**：依據內容選擇 9 大經典版型（封面講者卡、物件評估算式、三欄觀念對照、十步驟 SOP 交替軸、物件說明書、VIP 專案價目表、16:9 新聞剪報、4:5 雙圖佐證、炭黑 Header 卡片網格），自動以 `Microsoft JhengHei` 生成 `.pptx`。
- **模式 B（既有簡報換色）**：針對既有 `.pptx` 檔案執行無損色彩映射轉換，保留原圖表與版型結構並自動套用法拍屋色彩系統。

---

## ⚙️ 前置設定與環境依賴

- Python 3.9+ 與 `python-pptx`、`lxml`（或 Node.js `pptxgenjs`）
- 視覺 QA 建議於 macOS 環境使用內建 `qlmanage` 產出縮圖檢視

---

## 🕳️ 踩坑紀錄與避坑指南（Lessons Learned）

在實際課程與案例簡報製作中，我們整理了以下高頻陷阱：

### ❌ 常見坑點：直接複製 `schemeClr` 導致貼到別份簡報變色
* **問題現象**：簡報母版若使用 Office 預設 `accent4` 搭配亮暗調整，貼到其他佈景主題簡報時金色會走樣。
* **避坑解法**：程式生成或換色時一律寫入明確 RGB Hex（如 `BF9000`、`FFD966`、`FFF2CC`），不依賴 `schemeClr`。

### ❌ 常見坑點：`#FFFF00` 高亮黃誤用於大面積背景或配白字
* **問題現象**：試算高亮黃視覺刺眼且對比度特性極端，配白字幾乎無法閱讀。
* **避坑解法**：`#FFFF00` 僅限局部重點或方案 A 試算框使用，且內部文字必須為 `#262626`（或 `#C00000`）粗體。

### ❌ 常見坑點：中文字型在 macOS / Windows 間回退變形
* **問題現象**：僅設定 `run.font.name` 時，PowerPoint 仍可能讓中文回退為新細明體導致排版溢出。
* **避坑解法**：XML 層級必須同步寫入 `<a:ea typeface="Microsoft JhengHei"/>`。

> 💡 更多疑難排解細節與檢查清單，請參閱 [TROUBLESHOOTING.md](./TROUBLESHOOTING.md)。

---

## 📦 安裝方式

在 **Claude Code** 終端機中執行以下命令即可安裝此技能：

```bash
claude skills add garfiwang/AI-skill --path 04-pptx/foreclosure-pptx
```

或在 **Google Antigravity** 中將資料夾複製至 `~/.gemini/config/skills/foreclosure-pptx/` 即可立即載入。

---

## 📝 版本歷史（CHANGELOG）

| 版本 | 發布日期 | 更新內容說明 |
|---|---|---|
| v1.0.0 | 2026-12-11 | 初始版本：建立 12 色 Office 直選規範、金箔漸層公式、9 大版型結構與跨風格色彩轉換表 |

詳細更新紀錄請見 [CHANGELOG.md](./CHANGELOG.md)。

---

## 📄 授權條款

MIT License © 2026 Rich Wang｜問大師家族辦公室 × 盛和不動產
