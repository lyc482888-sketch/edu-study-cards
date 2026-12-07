# HTML 單頁教學圖卡風格規範（清新教育講義風）

本文件定義階段 2（`html/`）所有單頁教學圖卡的統一視覺設計與實作標準，確保每一張圖卡在配色、字體、A4 版面密度、說明圖表與補充區域上保持一致。

---

## 1. 風格定位與核心原則

- **定案風格**：**清新教育講義風（Warm Education Notebook）**
- **單檔獨立（Self-contained）**：每份 `.html` 內嵌完整 CSS 與輕量 JS，搭配 Google Fonts 與 KaTeX CDN，直接雙擊即可在瀏覽器開啟與列印。
- **圖表與插圖原則**：
  - **禁止**引入外部參考圖，也**禁止**加入純美化用的裝飾插圖或貼圖。
  - **鼓勵**使用 **CSS、inline SVG 或輕量 JavaScript** 製作具教學功能的**概念說明圖表**（如流程圖、回饋迴路、時間軸重疊圖、曲線圖、矩陣對照圖）。

---

## 2. 色彩系統（Design Tokens）

| 用途 | CSS 變數 | 色碼 | 說明 |
| :--- | :--- | :--- | :--- |
| 外部桌面底色 | `--bg-desk` | `#ede9e0` | 柔和暖亞麻灰，襯托 A4 紙張 |
| A4 紙張底色 | `--bg-paper` | `#fdfbf7` | 柔和米白，護眼且具溫潤紙感 |
| 內嵌卡片底色 | `--bg-card` | `#ffffff` | 搭配 `#e4ddd0` 細邊框 |
| 主要文字 | `--ink-primary` | `#2a312d` | 深墨森灰，比純黑更柔和耐讀 |
| 次要／輔助文字 | `--ink-secondary` / `--ink-muted` | `#58635c` / `#7f8a83` | 副標、註解與英文對照 |
| 主色 A（鼠尾草綠） | `--sage-deep` / `--sage-mid` / `--sage-tint` | `#366252` / `#4e806e` / `#eef5f1` | 左欄／概念 A／主分類標籤 |
| 主色 B（暖橘陶土） | `--warm-deep` / `--warm-mid` / `--warm-tint` | `#bc5a2c` / `#d67647` / `#fdf2ec` | 右欄／概念 B／對比強調 |
| 重點強調（暖蜂蜜） | `--honey-deep` / `--honey-accent` / `--honey-tint` | `#785517` / `#d4a03e` / `#faf3e1` | 一句話秒懂、口訣、易錯陷阱框 |

> **單一主題（非對照類）的雙色運用**：若該圖卡並非「A vs. B」對照主題，則以**鼠尾草綠**作為主體結構色，**暖橘陶土**作為「核心公式／關鍵轉折／重點標記」強調色，維持視覺統一。

---

## 3. 字體與排版層級

- **主標題（`h1`）**：`Noto Serif TC`（700 / 900），`25px`，搭配思源黑體副標，兼具教學溫度與講義質感。
- **內文與圖表**：`Noto Sans TC`（400–900），fallback `"PingFang TC", "Microsoft JhengHei", sans-serif`。
- **數理符號**：使用 **KaTeX 0.16.11** + `auto-render`（行內 `$...$`、獨立區塊 `$$...$$`）。正文內禁止出現未轉義的孤立 `$` 符號。

---

## 4. 版面結構與 A4 單頁控制

### 4.1 頂部工具列（`.toolbar.no-print`）
- 顯示卡片編號與風格標示，右側提供「展開／收合全部補充」與「列印／存成 PDF」按鈕；列印時自動隱藏。

### 4.2 A4 單頁主圖卡（`main.a4-sheet`）
- 固定寬度 `210mm`、最小高度 `297mm`、內距 `11mm 12.5mm 9.5mm`，頂部設 `5px` 雙色細邊條（鼠尾草綠 → 暖橘）。
- **由上而下的標準區塊節奏**：
  1. **標頭區**：分類膠囊（`.cat-pill`）＋ 卡片編號（`CARD #NNN`）→ 主標題與副標 → **「一句話秒懂」**暖蜂蜜重點橫幅（`.tldr`）。
  2. **編號內容區（1 → 4）**：以 `.sec-num` 黑色圓角方塊編號引導視覺動線；優先採用**雙欄對照卡片＋重點卡片框**、對照表格、多欄速記小卡與底部考場口訣／總結框。
  3. **卡片頁尾（`.card-footer`）**：固定貼底（`margin-top: auto`），顯示卡號主題與補充區域提示。
- **單頁防爆版原則**：主卡內僅保留 `notes/*.md` 的「核心內容區」，確保列印時完整容納於**單一 A4 直式頁面**（`@page { size: A4 portrait; margin: 0; }`），不溢出至第二頁。

### 4.3 下方可收合「補充區域」（`section.supplement`）
- 獨立置於 `.a4-sheet` 下方，寬度同為 `210mm`。
- 每項補充使用原生 `<details class="supp-box">`（預設收合，點選展開或由頂部按鈕一鍵全展開），內嵌進階考點、易錯矩陣或 CSS/SVG 說明圖表。

---

## 5. 對應專案 Skill

執行階段 2 產出 HTML 時，請直接使用專案專屬 Skill：[html-study-card](file:///c:/Users/COSH/Downloads/單張教學圖卡專案/.agents/skills/html-study-card/SKILL.md) 與其內附範本 [template-style-a.html](file:///c:/Users/COSH/Downloads/單張教學圖卡專案/.agents/skills/html-study-card/resources/template-style-a.html)。
