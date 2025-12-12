# CLAUDE.md

> Claude Code CLI 在 High Table 專案中的工作指南

---

## 專案概述

這是 **High Table 決策框架**，一個基於虛擬團隊的產品決策系統。

**核心任務**：
- 市場調查與分析（使用 `jtbd-market-researcher` agent）
- 功能決策（High Table 圓桌會議）
- 決策文件記錄與追蹤

---

## 環境資訊

```
作業系統: Windows 10/11
Shell: Windows CMD / PowerShell
路徑分隔符: \ (反斜線)
```

**Windows 命令注意事項**：
- 使用 `dir` 而非 `ls`
- 路徑使用反斜線 `\`
- 建立資料夾使用 `mkdir`
- 如需 Unix 命令，可透過 WSL

---

## 核心文件（必讀）

**在進行任何規劃或決策前，必須先閱讀這些文件：**

| 文件 | 路徑 | 說明 |
|------|------|------|
| **MANIFESTO** | `MANIFESTO.md` | 決策框架核心理念 |
| **MVP Spec** | `mvp_phase_spec.md` | 功能規格與優先級 |

---

## 虛擬團隊 Agents

本專案使用虛擬團隊進行決策，每位成員都有對應的 Agent：

| 角色 | Agent 名稱 | 用途 |
|------|-----------|------|
| ✍️ Rowling | `rowling-user-voice` | 評估功能對用戶的實際價值 |
| 🚀 Elon | `elon` | 第一性原理分析 |
| 🎨 Jobs | `jobs` | 減法設計評估 |
| 💻 Cursor | `cursor` | 技術可行性評估 |
| 👔 Tim | `tim` | 最終決策 |
| 📊 Christensen | `christensen` | Jobs-to-Be-Done 市場分析 |
| 📋 JTBD 研究員 | `jtbd-market-researcher` | 深度市場調查 |

---

## 完整工作流程

### Step 1: 市場調查

當收到功能提案或產品想法時，**首先進行市場調查**：

```
使用 jtbd-market-researcher agent 進行市場調查
↓
報告存放至 market_research/pending/[功能名稱]_市場調查_[日期].md
```

### Step 2: High Table 圓桌會議

**市場調查完成後，執行 High Table 決策流程：**

```
Step 1: 讀取市場調查報告
        ↓
Step 2: 呼叫 rowling-user-voice agent
        → 取得用戶觀點
        ↓
Step 3: 呼叫 elon agent
        → 取得策略觀點
        ↓
Step 4: 呼叫 jobs agent
        → 取得設計觀點
        ↓
Step 5: 呼叫 cursor agent
        → 取得技術觀點
        ↓
Step 6: 呼叫 tim agent
        → 最終決策
        ↓
Step 7: 輸出圓桌會議報告
        ↓
Step 8: 更新 mvp_phase_spec.md
```

### Step 3: 文件歸檔

決策完成後：
- 決策報告存放至 `market_research/archived/High_Table_[主題]_決策_[日期].md`
- 市場調查報告從 `pending/` 移至 `archived/`
- 更新 `mvp_phase_spec.md` 的功能清單

---

## 目錄結構

```
high_table/
│
├── MANIFESTO.md                # 核心決策框架
├── mvp_phase_spec.md           # 功能規格與優先級
├── CLAUDE.md                   # Claude CLI 工作指南
├── README.md                   # 專案說明與使用教學
│
├── market_research/            # 市場調查
│   ├── pending/                # 待決策的調查報告
│   └── archived/               # 已決策的報告（含 High Table 報告）
│
└── .claude/
    └── agents/                 # 虛擬團隊 Agent 定義
        ├── tim.md
        ├── rowling-user-voice.md
        ├── elon.md
        ├── jobs.md
        ├── cursor.md
        ├── christensen.md
        └── jtbd-market-researcher.md
```

---

## 文件編輯規範

### 命名規則

```
市場調查:  [功能名稱]_市場調查_[YYYY-MM-DD].md
決策報告:  High_Table_[主題]_決策_[YYYY-MM-DD].md
```

### 日期格式

統一使用 `YYYY-MM-DD` 格式，例如 `2025-12-12`

### 語言

- 文件主要使用**繁體中文**
- 技術術語可保留英文

---

## 功能決策三問

**在提議任何功能前，必須回答這三個問題：**

1. **這個功能解決什麼「根本問題」？**
   → 如果只是「有也不錯」，就不做

2. **沒有這個功能，用戶能完成目標嗎？**
   → 如果能，就不做

3. **有沒有更簡單的方式達成同樣效果？**
   → 如果有，用更簡單的方式

---

## 常用指令範例

### 執行市場調查

```
請幫我調查「[功能名稱]」的市場需求
→ 使用 jtbd-market-researcher agent
```

### 執行 High Table 決策

```
請針對「market_research/pending/[報告名稱].md」召開 High Table 圓桌會議
→ 依序呼叫 rowling → elon → jobs → cursor → tim
```

### 查看待決策報告

```
請列出 market_research/pending/ 中的所有報告
```

---

## 重要規則

1. **所有決策必須回到 MANIFESTO.md 確認**
2. **減法優先**：先問「能不能不做」
3. **用戶優先**：從 Rowling（用戶視角）開始評估
4. **透明決策**：重要決策必須有書面報告
5. **版本控制**：修改重要文件前先確認 git status

---

## 相關連結

- [MANIFESTO（決策框架）](MANIFESTO.md)
- [MVP Spec（功能規格）](mvp_phase_spec.md)
