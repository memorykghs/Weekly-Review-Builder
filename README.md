# Weekly Review Email Builder 操作手冊

> My Life Program｜版本 1.0｜2026/03

---

## 目錄

1. [工具簡介](#1-工具簡介)
2. [介面說明](#2-介面說明)
3. [JSON 格式規格](#3-json-格式規格)
4. [操作流程](#4-操作流程)
5. [匯出功能說明](#5-匯出功能說明)
6. [Email 寄送說明](#6-email-寄送說明)
7. [技術說明](#7-技術說明)
8. [常見問題](#8-常見問題)

---

## 1. 工具簡介

**Weekly Review Email Builder** 是一款純前端 HTML 工具，無需安裝、無需伺服器，直接用瀏覽器開啟即可使用。

透過貼入 JSON 資料，工具會自動將每週回顧內容渲染成品牌風格的 Email 版面，並支援以下匯出方式：

- 📄 **PDF**：完整長頁，適合存檔或印刷
- 🖼 **PNG / JPG**：高解析度圖片，適合社群分享或截圖存查
- 📋 **複製 HTML**：貼入 Gmail 等工具保留完整排版
- ✉ **開啟郵件軟體**：直接呼叫系統郵件 App 寄送

---

## 2. 介面說明

介面分為左右兩個區域：

```
┌─────────────────────┬──────────────────────────────┐
│   左側：操作側欄     │   右側：即時預覽區            │
│                     │                              │
│  - JSON 輸入區       │   Email 版面即時渲染          │
│  - 匯入 / 載入範例   │   （隨 JSON 更新自動刷新）    │
│  - 匯出按鈕          │                              │
│  - Email 寄送設定    │                              │
└─────────────────────┴──────────────────────────────┘
```

### 2.1 左側操作側欄

| 元件 | 說明 |
|------|------|
| JSON 輸入框 | 貼入 JSON 資料的文字區域，支援縮放調整高度 |
| 匯入並預覽 | 解析 JSON 並立即更新右側預覽 |
| 載入範例 | 填入完整範例 JSON，方便測試與參考格式 |
| ⬇ PDF | 產生並下載 PDF 檔案 |
| ⬇ PNG | 產生並下載高品質 PNG 圖片 |
| ⬇ JPG | 產生並下載壓縮 JPG 圖片 |
| 收件人 Email | 填入寄送目標 Email |
| ✉ 開啟郵件 | 開啟系統預設郵件軟體 |
| 複製 HTML | 複製 Email HTML 原始碼至剪貼簿 |

### 2.2 進度條

按下 PDF / PNG / JPG 匯出後，輸入框下方會出現進度條，顯示目前的產生進度。完成後自動消失並顯示成功訊息。

---

## 3. JSON 格式規格

### 3.1 完整結構

```json
{
  "type": "weekly",
  "period": {
    "year": 2026,
    "month": 3,
    "week": 12,
    "label": "2026/03"
  },
  "title": "Weekly Review",
  "theme": "本週的核心主題或金句。",
  "sections": {
    "situation": { ... },
    "pattern":   { ... },
    "breakthrough": { ... },
    "adjustment": { ... },
    "experiments": { ... }
  },
  "insight": {
    "core": "核心洞見一句話",
    "expanded": "延伸說明"
  },
  "metadata": {
    "tags": ["thinking", "growth"],
    "generatedAt": "2026-03-22",
    "source": "manual"
  }
}
```

### 3.2 各欄位說明

#### `period`

| 欄位 | 型別 | 說明 |
|------|------|------|
| `year` | number | 年份 |
| `month` | number | 月份 |
| `week` | number \| null | 第幾週，填入數字後會顯示為 `WEEKLY REVIEW - W12` |
| `label` | string | 顯示於 Email 頁尾的期數標籤，如 `2026/03` |

> **注意**：`week` 填 `null` 時，標題僅顯示 `WEEKLY REVIEW`，不帶週次。

---

#### `sections.situation`（本週處境）

```json
"situation": {
  "title": "本週處境",
  "content": "單段文字描述本週整體狀態。"
}
```

---

#### `sections.pattern`（本週觀察到的模式）

`content` 可以是**字串**或**字串陣列**：

```json
"pattern": {
  "title": "本週觀察到的模式",
  "content": [
    "觀察一",
    "觀察二",
    "觀察三"
  ]
}
```

陣列格式會自動渲染為 bullet list；若填字串則顯示為段落。

---

#### `sections.breakthrough`（本週突破）

每個項目包含 `title` 與 `content`：

```json
"breakthrough": {
  "title": "本週突破",
  "items": [
    {
      "title": "突破項目標題",
      "content": "說明內容。"
    }
  ]
}
```

---

#### `sections.adjustment`（本週調整）

格式與 `breakthrough` 相同：

```json
"adjustment": {
  "title": "本週調整",
  "items": [
    {
      "title": "調整項目標題",
      "content": "說明內容。"
    }
  ]
}
```

---

#### `sections.experiments`（下週實驗）

`items` 可以是**純字串陣列**或**帶 title 的物件陣列**：

```json
"experiments": {
  "title": "下週實驗",
  "items": [
    "純文字項目",
    {
      "title": "帶標題項目",
      "content": "說明內容。"
    }
  ]
}
```

兩種格式可混用，會自動渲染為有序編號清單。

---

#### `insight`（洞見區塊）

顯示於 Email 底部的深色亮點區塊：

```json
"insight": {
  "core": "核心洞見（大字顯示，金色）",
  "expanded": "延伸補充說明（小字顯示）"
}
```

---

#### `metadata`

```json
"metadata": {
  "tags": ["thinking", "growth"],
  "generatedAt": "2026-03-22",
  "source": "manual"
}
```

`tags` 會以 pill 標籤顯示於 Email 底部；`generatedAt` 顯示於 Hero 區右上角。

---

### 3.3 哪些欄位可以省略？

所有 `sections` 的子欄位都是**選填**的，工具會自動跳過不存在的區塊。`insight` 和 `metadata.tags` 也可省略。

---

## 4. 操作流程

### 步驟一：開啟工具

用瀏覽器（建議 Chrome / Edge）直接開啟 `weekly-review-email-builder.html`，不需要網路連線也能使用（字型除外）。

### 步驟二：準備 JSON 資料

依照 [第 3 節](#3-json-格式規格) 的格式準備好當週的回顧內容。可以按下「**載入範例**」查看完整格式參考。

### 步驟三：匯入並預覽

將 JSON 貼入左側輸入框，按下「**匯入並預覽**」。

- ✅ 成功：右側預覽即時更新
- ❌ 失敗：輸入框下方顯示紅色錯誤訊息（通常是 JSON 格式有誤，如缺少逗號、引號不成對等）

### 步驟四：選擇匯出或寄送

確認預覽內容後，依需求選擇：

- 下載 PDF / PNG / JPG（詳見第 5 節）
- 開啟郵件軟體寄送（詳見第 6 節）

---

## 5. 匯出功能說明

### 5.1 PDF

按下「**⬇ PDF**」後：

1. 工具在螢幕外隱藏區域重新渲染 Email 版面
2. `html2canvas` 將版面截圖為 canvas
3. `jsPDF` 將圖片嵌入 PDF，以 **A4 寬度（210mm）** 為基準，高度依內容自動延伸
4. 瀏覽器自動下載，檔名格式為 `weekly-review-2026-03.pdf`

> ⚠️ **注意**：PDF 內的文字為圖片形式，**無法選取或搜尋**。若需可搜尋文字的 PDF，需改用後端方案（如 Puppeteer 或 WeasyPrint）。

### 5.2 PNG

按下「**⬇ PNG**」後：

- 解析度：**2× scale**（約 1200px 寬），retina 品質
- 格式：無損壓縮，適合需要保留細節的場景
- 檔名格式：`weekly-review-2026-03.png`

### 5.3 JPG

按下「**⬇ JPG**」後：

- 解析度：同 PNG（2× scale）
- 壓縮品質：**94%**，檔案較小，適合通訊軟體或社群分享
- 檔名格式：`weekly-review-2026-03.jpg`

### 5.4 匯出時間

視 Email 內容長度與電腦效能而定，通常約 **1–3 秒**。過程中可透過進度條觀察狀態，請勿在進度條消失前關閉視窗。

---

## 6. Email 寄送說明

### 方式一：開啟郵件軟體（mailto）

1. 在左側「收件人 Email」欄位填入目標 Email
2. 按下「**✉ 開啟郵件**」
3. 系統預設郵件軟體（Apple Mail、Outlook 等）會自動開啟，並帶入主旨

> ⚠️ **限制**：`mailto` 協定僅能傳送純文字 body，無法自動附上 HTML 排版。若要完整保留視覺效果，請改用方式二。

### 方式二：複製 HTML 貼入 Gmail

1. 按下「**複製 HTML**」
2. 開啟 Gmail → 新增郵件
3. 點擊右下角 **⋮（更多選項）→「插入原始碼」**（或 Ctrl+Shift+H）
4. 貼上複製的 HTML → 確認 → 即可看到完整排版

---

## 7. 技術說明

### 7.1 使用的函式庫

| 函式庫 | 版本 | 用途 | 載入方式 |
|--------|------|------|----------|
| html2canvas | 1.4.1 | 將 HTML DOM 渲染為 Canvas 點陣圖 | cdnjs CDN |
| jsPDF | 2.5.1 | 將 Canvas 圖片封裝為 PDF 文件 | cdnjs CDN |
| Google Fonts | — | 載入 Noto Serif TC、Noto Sans TC、DM Mono | Google CDN |

### 7.2 匯出原理

```
JSON 匯入
  └─▶ renderEmail() 產生 HTML 字串
        └─▶ 注入隱藏容器 #exportCanvas（定位於 left: -9999px）
              └─▶ html2canvas 截圖成 canvas（scale: 2）
                    ├─▶ PDF：jsPDF 嵌入圖片 → pdf.save()
                    └─▶ PNG/JPG：canvas.toDataURL() → <a> 觸發下載
```

### 7.3 隱藏渲染容器

匯出時，工具會在 `#exportCanvas`（螢幕左側 -9999px 位置）重新渲染一份完整的 Email 版面，與右側可見預覽分開處理，避免截圖受到 UI 框架干擾。完成後容器會自動清空。

### 7.4 字型注意事項

工具依賴 Google Fonts 載入中文字型。**在無網路環境下**，字型可能退回至系統預設字型，導致 PDF / 圖片中的中文顯示不如預期。建議在有網路的環境下使用，或等待字型完全載入後（頁面開啟約 2–3 秒）再匯出。

---

## 8. 常見問題

**Q：貼上 JSON 後按匯入，出現紅色錯誤訊息**

JSON 格式有誤。常見原因：
- 最後一個項目後多了逗號（Trailing comma）
- 引號使用了全形 `"` 而非半形 `"`
- 括號不成對

建議使用 [jsonlint.com](https://jsonlint.com) 驗證後再貼入。

---

**Q：PDF 下載後文字無法選取**

這是預期行為。本工具的 PDF 是由截圖嵌入產生，文字為圖片形式。若需可搜尋文字，需改用伺服器端 PDF 產生方案。

---

**Q：匯出的圖片中文字體看起來不對**

可能是字型尚未載入完成。請等待頁面完全開啟（約 3 秒）後再按匯出，或確認網路連線正常。

---

**Q：按下「開啟郵件」後沒有反應**

系統需要設定預設郵件軟體才能觸發 `mailto` 協定。若未設定，可改用「複製 HTML」方式，手動貼入 Gmail 的原始碼模式。

---

**Q：想新增或移除某個 section**

在 JSON 中直接省略該欄位即可，工具會自動跳過不存在的區塊。例如不需要「下週實驗」，只需從 JSON 中移除 `experiments` 欄位。

---

**Q：week 欄位填什麼？**

填入該週在該年的週次數字（1–53），例如 `12` 代表第 12 週，標題會顯示為 `WEEKLY REVIEW - W12`。若不需要顯示週次，填 `null`。

---

*My Life Program · Weekly Review Email Builder · 操作手冊 v1.0*


# 技術棧
使用了兩個純前端的 JavaScript 函式庫，完全在瀏覽器內執行，不需要後端或任何伺服器。

### html2canvas

負責把 HTML 元素「截圖」成 canvas。它會遍歷目標 DOM 節點的所有 CSS 樣式、字型、背景色，然後用 Canvas API 重新繪製出一張點陣圖。這個過程在一個隱藏的 `#exportCanvas` 容器裡進行（定位在螢幕左側 -9999px 處），所以不會影響可見的預覽區域。需要注意的是，html2canvas 是「模擬渲染」而非真正的瀏覽器截圖，所以部分複雜的 CSS（如某些 `::before`/`::after` pseudo-element、複雜的 clip-path）可能有細微差異。這裡設定 `scale: 2` 讓輸出解析度是畫面的兩倍，達到 retina 品質（約 1200px 寬）。

### jsPDF

負責把 canvas 轉成 PDF 檔案。流程是：先讓 html2canvas 輸出 `canvas.toDataURL('image/jpeg', 0.95)` 拿到 base64 圖片字串，再由 jsPDF 建立一個新的 PDF 文件頁面，尺寸依照內容高寬比例計算（以 A4 寬 210mm 為基準），最後把圖片嵌入整頁，呼叫 `pdf.save(filename)` 觸發瀏覽器下載。PDF 本質上是一張嵌入式圖片，不是可選取文字的向量 PDF，這是純前端方案的限制。

### PNG / JPG 下載

這個部分更簡單，不需要 jsPDF。html2canvas 拿到 canvas 之後，直接呼叫 `canvas.toDataURL('image/png')` 或 `canvas.toDataURL('image/jpeg', 0.94)`，再動態建立一個 `<a>` 標籤並設定 `download` 屬性，模擬使用者點擊來觸發下載，整個過程只有瀏覽器原生 API。

#### 整體流程

```
JSON 匯入
  → renderEmail() 產生 HTML 字串
    → 注入 #exportCanvas（隱藏）
      → html2canvas 截圖成 canvas
        → PDF：jsPDF 嵌入圖片 → .save()
        → PNG/JPG：canvas.toDataURL → <a> 下載
```

### 優點與限制

優點是零後端、零伺服器費用、可直接開啟 HTML 使用，字型和樣式只要瀏覽器能渲染就能匯出。限制是 PDF 內文字無法被選取或搜尋，若需要可搜尋文字的 PDF，需要改用後端方案（如 Python 的 `weasyprint`、Node.js 的 `puppeteer`，或是雲端服務 Browserless）。
