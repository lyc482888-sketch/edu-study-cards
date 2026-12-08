# 教甄教育心理學｜單張教學圖卡專案（統一風格 Agent）

![教甄教育心理學手繪視覺筆記系列封面](./png/series-cover-16x9.png)

本專案透過 **Google Antigravity** 建立「**統一風格單頁教學圖卡 Agent**」，將配色、筆觸、字體、構圖與三階段人工確認流程寫入專案規則與專屬 Skill，穩定產出風格一致的 **Markdown 筆記**、**風格 A 清新教育講義 HTML** 與 **手繪視覺筆記風高解析 PNG（涵蓋 A4 直式圖卡、16:9 橫式封面、1:1 社群海報）**。

🌐 **線上作品集畫廊（GitHub Pages）**：[https://lyc482888-sketch.github.io/edu-study-cards/](https://lyc482888-sketch.github.io/edu-study-cards/)

---

## 作品總覽（持續更新）

### 一、單頁教學圖卡系列

| 編號 | 主題 | 單元分類 | 階段 1 筆記 | 階段 2 HTML 講義 | 階段 3 A4 手繪 PNG |
| :---: | :--- | :--- | :---: | :---: | :---: |
| **001** | **古典制約 vs. 操作制約** | 行為主義 | [Markdown](./notes/001-classical-vs-operant-conditioning.md) | [線上講義](./html/001-classical-vs-operant-conditioning.html) | [A4 300 DPI PNG](./png/001-classical-vs-operant-conditioning.png) |
| **002** | **皮亞傑 vs. 維高斯基** | 認知發展 | [Markdown](./notes/002-piaget-vs-vygotsky.md) | [線上講義](./html/002-piaget-vs-vygotsky.html) | [A4 300 DPI PNG](./png/002-piaget-vs-vygotsky.png) |
| **003** | **精熟目標 vs. 表現目標** | 學習動機 | [Markdown](./notes/003-mastery-vs-performance-goals.md) | [線上講義](./html/003-mastery-vs-performance-goals.html) | [A4 300 DPI PNG](./png/003-mastery-vs-performance-goals.png) |

### 二、跨用途與跨尺寸統一風格作品展示

| A4 直式學習圖卡 #001（2480×3508） | A4 直式學習圖卡 #002（2480×3508） | A4 直式學習圖卡 #003（2480×3508） |
| :---: | :---: | :---: |
| [<img src="./png/001-classical-vs-operant-conditioning.png" width="280" alt="001 古典制約 vs 操作制約" />](./png/001-classical-vs-operant-conditioning.png) | [<img src="./png/002-piaget-vs-vygotsky.png" width="280" alt="002 皮亞傑 vs 維高斯基" />](./png/002-piaget-vs-vygotsky.png) | [<img src="./png/003-mastery-vs-performance-goals.png" width="280" alt="003 精熟目標 vs 表現目標" />](./png/003-mastery-vs-performance-goals.png) |

| 16:9 橫式課程／簡報系列封面（2560×1440） | 1:1 正方形社群速查小海報（2160×2160） |
| :---: | :---: |
| [<img src="./png/series-cover-16x9.png" width="420" alt="16:9 系列封面" />](./png/series-cover-16x9.png) | [<img src="./png/social-poster-1x1.png" width="300" alt="1:1 社群小海報" />](./png/social-poster-1x1.png) |

---

## 統一風格設定與專案指示

- **總流程與強制三階段確認規則**：[AGENTS.md](./AGENTS.md)
- **階段 2 HTML 風格規範（風格 A｜清新教育講義風）**：[docs/html-style.md](./docs/html-style.md) ｜ Skill：[html-study-card](./.agents/skills/html-study-card/SKILL.md)
- **階段 3 PNG 風格規範（手繪視覺筆記風｜混合式 300 DPI）**：[docs/png-style.md](./docs/png-style.md) ｜ Skill：[png-study-card](./.agents/skills/png-study-card/SKILL.md)

### 視覺一致性核心規則
- **底紙與邊框**：暖米白 `#FAF6EE` 點陣筆記紙（26px 圓點）＋ 虛線圓角邊框。
- **固定三色系統**：鼠尾草綠 `#3B6D5A`（概念 A）× 暖橘陶土 `#C95F2E`（概念 B）× 暖蜂蜜黃 `#F7DF8F`（重點與口訣）。
- **插畫筆觸**：零文字 AI 原創手繪插圖，鎖定細緻深棕炭黑墨線＋水彩麥克筆上色，並交由霞鶩文楷（LXGW WenKai TC）＋思源黑體＋KaTeX 精排，確保繁中與數學式 100% 零錯字。

---

## 目錄結構

```text
edu-study-cards/
├── index.html          # GitHub Pages 線上作品集畫廊
├── README.md           # 專案說明與作品總覽
├── AGENTS.md           # 專案核心規則與三階段確認流程
├── notes/              # 階段 1：Markdown 教學筆記（.md）
├── html/               # 階段 2：單頁 A4 講義風 HTML（.html）
├── png/                # 階段 3：高解析手繪視覺筆記 PNG（A4 / 16:9 / 1:1）
├── docs/               # HTML 與 PNG 統一風格規範文件
└── .agents/skills/     # 專案專屬 Skills（html-study-card、png-study-card）
```
