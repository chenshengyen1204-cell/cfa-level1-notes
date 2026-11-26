# AGENTS.md — CFA Level 1 備考筆記與公式庫開發規範

## 1. 專案目的 (Project Purpose)
本專案為陳聖彥備考 **2027 年 5 月 CFA Level 1** 的個人數位講義與公式庫，用於系統化整理各科目（Quantitative Methods, Fixed Income, Equity, Portfolio Management 等）的核心觀念、必背公式與 **Texas Instruments BA II Plus** 財務計算機操作步驟。
網站採用純靜態 HTML/CSS 架構，直接部署於 GitHub Pages，不依賴任何外部框架或建置工具。

## 2. 檔案結構與命名規則 (Directory & Naming)
```text
/
├── AGENTS.md                 # 本開發規範文件
├── index.html                # 首頁（科目總覽與 Reading 筆記卡片）
├── assets/
│   └── style.css             # 全站唯一共用樣式表
└── readings/
    └── <subject>-<topic>.html # 各章節 (Reading / Learning Module) 筆記頁
