# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

---

## 📊 工作進度

**最新狀態（2026-04-28）**：
- ✅ 網站視差動效 + 互動地圖 + 紙張紋理全面升級完成
- ✅ Netlify Forms 整合完成（報名資料自動收集）
- ✅ 已部署到 Netlify（手動部署方式）
- 🎓 開始學習 Git 版本控制

> ⚠️ **重要**：每次有任何工作進展（修改檔案、新增功能、調整設計），**務必在本段落更新日期和進度狀態**，讓未來的 Claude 快速了解最新狀況。

---

## 專案概述

**「街區住一晚」社區小旅行網站**

- **目的**：為台灣一個社區的兩天一夜沉浸式旅遊體驗（包含道地早餐、藍染工藝、生態廚房、夜間導覽）建立一個介紹網站
- **主要文件**：`index.html`（單頁應用）
- **技術棧**：純 HTML/CSS/JavaScript（無 build tool、無框架）
- **資產**：字體、圖片、文案都在 `參考元素圖片/` 和 `社區方案計劃書與文本/` 資料夾

---

## 常用命令

### 啟動開發伺服器
```bash
python3 -m http.server 8080
```
訪問 `http://localhost:8080/index.html`

### 停止伺服器
```bash
pkill -f "python3 -m http.server"
```

### 檢查圖片資源
```bash
ls 參考元素圖片/
```

---

## 檔案結構

```
.
├── index.html                        # 主要網站檔案（HTML + CSS + JS 內嵌）
├── 講稿.md                           # Vibe Coding 工作坊講稿
├── 參考元素圖片/                      # 所有設計素材
│   ├── *.png / *.jpeg               # 人物、社區景色、插畫
│   ├── ChenYuluoyan-2.0-Thin.ttf   # 標題字體（陳玉洛纖細）
│   └── Iansui-Regular.ttf           # 內文字體（燕書）
├── 社區方案計劃書與文本/
│   ├── community_project.md         # 方案完整內容（行程、費用、參與單位）
│   └── community_people.md          # 11 位社區人物故事
└── .claude/
    ├── settings.json                # 全局設定
    └── settings.local.json          # 本項目設定（permissions + plugins）
```

---

## 網站架構

### 核心設計方向
**暖系日式社區插畫風 + 互動視差 + 藝術感提升**

顏色主調：
- 背景：奶油白 `#F9F5EC`
- 主色：深林綠 `#438B48`
- 點綴：暖橙 `#DD792E`、鵝黃 `#FFDF76`
- 全站紙張紋理（SVG noise，opacity 3.5%）

### 頁面結構（單頁滾動）

| 區塊 | 特色 | 關鍵檔案/資源 |
|------|------|-------------|
| **導覽列** | 固定置頂，滾動時背景漸變透明→白色 | - |
| **Hero** | 詩意排版：左手部特寫 + 右深色疊層文案；三層視差背景 | `藍染.png`、`社區河岸.png`、`社區生態.png` |
| **亮點卡** | 3 個 Why us 卡片（早餐、工藝、故事） | - |
| **行程時間軸** | Day 1 & Day 2，6 個時間軸節點 | `community_project.md` 裡的行程內容 |
| **互動地圖** | PNG 地圖從左→右展開動畫 + 5 個景點標記 | `社區地圖.png` |
| **人物故事牆** | 8 位社區人物橫向捲動卡片 | `社區人物-*.png` + `community_people.md` |
| **風景圖片牆** | 8 張社區景色照片 Masonry 版面 | 各社區景色圖片 |
| **報名表單** | 姓名、Email、電話、人數、場次、備註 | - |
| **Footer** | 綠色背景，聯絡資訊 + 社群連結 | - |

### JavaScript 動效

- **視差效果**：`requestAnimationFrame` + CSS custom property `--scroll-y`
  - Hero：三層背景以不同速度移動（0.3x / 0.6x）
  - 地圖區：背景以 0.4x 速度移動
  
- **地圖動畫**：CSS `clip-path: inset()` 從 100% → 0% 展開，景點標記 `.markerPop` 依序出現

- **淡入淡出**：`IntersectionObserver` 偵測進入視口時觸發 `.fade-in.visible`

---

## 編輯指南

### 修改文案
主要文案來源：`community_project.md` 和 `community_people.md`

在 `index.html` 中相應區塊編輯（使用 Ctrl+F 搜尋）

### 修改圖片
所有圖片路徑以 `./參考元素圖片/` 開頭。若更換圖片：
1. 將新圖片放入 `參考元素圖片/` 資料夾
2. 在 `index.html` 中對應 `<img src="./參考元素圖片/xxx.png">` 路徑

### 修改顏色
CSS 變數集中在 `<style>` 開頭，主要色票：
- `#F9F5EC`（背景）
- `#438B48`（主色）
- `#DD792E`（橙色）
- `#FFDF76`（黃色）

全站搜尋替換即可

### 修改字體
標題：`font-family: 'ChenYuluoyan'` （陳玉洛，Thin 300 weight）
內文：`font-family: 'Iansui'` （燕書）

若要改，改 `@font-face` 規則和對應的 `font-family`

### 添加或刪除人物卡片
在 `<!-- 社區人物 -->` 區塊複製 `.person-card` HTML，更新圖片路徑、名字、年齡、故事、標籤

### 添加或刪除地圖景點標記
在 `<div class="map-markers">` 內複製 `.map-marker`，更新 `marker-1` ... `marker-5` 的 `top`/`left` 百分比座標

---

## 已啟用的 Plugins

- **frontend-design**：設計和美學提升（已用於 Hero 升級、視差、互動地圖）
- **superpowers**：包含 brainstorming、planning、debugging 等工作流工具

---

## 注意事項 & 工作流程

### 工作進度更新 ⭐ 重要
每當完成任何改動（修改 HTML、更新設計、新增功能、部署等），**必須立即更新本檔案頂端的「工作進度」區塊**：
- 更新日期
- 簡要説明本次改動（1-2 句）
- 例如：「Hero 顏色改為淺綠」、「地圖標記位置調整」、「上線到 Netlify」等

這樣下次回到專案時，Claude 能快速掌握最新狀態。

### 技術注意事項
1. **無需 Build Tool**：這是純 HTML/CSS/JS 的單頁應用，無需 npm 或其他構建工具
2. **本地字體**：@font-face 依賴 `參考元素圖片/` 目錄下的 .ttf 檔，路徑不可更改
3. **相對路徑**：所有資源（圖片、字體）使用相對路徑 `./參考元素圖片/`，確保在任何伺服器上都能加載
4. **視差性能**：視差使用 `requestAnimationFrame`，效能優良，但在舊瀏覽器上可能降級
5. **RWD**：網站已支援手機版本（`@media (max-width: 768px)`）

---

## 下一步建議

- 部署：將 `index.html` 和 `參考元素圖片/` 目錄上傳到任何靜態網頁伺服器
- 動態報名：若需整合後端，修改 `#booking-form` 的 `submit` 事件處理
- 多語言：若需英文版本，可在 HTML 中添加語言切換邏輯
- 季節主題：利用 CSS 變數快速切換配色（春綠、夏藍、秋橙、冬米）
