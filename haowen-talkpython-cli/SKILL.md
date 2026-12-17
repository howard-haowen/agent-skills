---
name: haowen-talkpython-cli
description: Query, search, and extract Talk Python to Me podcast episodes, transcripts, guests, and Talk Python Training courses using the talkpython CLI. Use when the user asks to search Talk Python podcasts, find Python course materials, look up podcast guests, retrieve episode transcripts, or query Talk Python content.
version: 1.0.0
license: MIT
author: "Haowen Jiang"
tags:
  - python
  - podcast
  - cli
  - talkpython
  - transcript
  - courses
---

# Talk Python CLI (haowen-talkpython-cli)

Use this skill to query, search, and extract information from the **Talk Python to Me** podcast and **Talk Python Training** courses via the official `talkpython` CLI (backed by the Talk Python MCP server).

---

## 1. 安裝與環境檢查 (Installation & Pre-flight)

### 推薦安裝方式 (via `uv tool`)

請使用 `uv tool install` 從官方 GitHub 儲存庫安裝最新版 `talkpython` CLI：

```bash
uv tool install --force 'git+https://github.com/talkpython/talk-python-cli.git'
```

### 驗證安裝與連線狀態

執行以下命令確認 CLI 已就緒且 MCP 伺服器運作正常：

```bash
talkpython --version
talkpython status
```

預期輸出：
```
STATUS: SUCCESS (xxx ms)
name: talk-python-mcp
version: 1.x.x
description: MCP server for Talk Python to Me podcast data
documentation: https://talkpython.fm/api/mcp/docs
```

### 免安裝即時執行 (Fallback / Ephemeral Execution)

若系統未將 `talkpython` 加入 PATH 或尚未全域安裝，可透過 `uvx` 直接執行：

```bash
uvx --from 'git+https://github.com/talkpython/talk-python-cli.git' talkpython status
```

---

## 2. CLI 指令手冊 (Command Reference)

所有指令皆支援通用參數 `--format`（選項：`text`、`json`、`markdown`，預設為 `text`）以及 `--url`（預設為 `https://talkpython.fm/api/mcp`）。

### A. 播客單集 (Podcast Episodes)

#### 1. 搜尋單集 (Search Episodes)
依關鍵字搜尋單集標題與說明：
```bash
talkpython episodes search "<QUERY>" [--limit <INT>] [--format json|markdown|text]
```
- 範例：`talkpython episodes search "fastapi async" --limit 5`
- 範例（結構化輸出）：`talkpython episodes search "uv package manager" --format json`

#### 2. 最新單集 (Recent Episodes)
取得最近發布的單集清單：
```bash
talkpython episodes recent [--limit <INT>] [--format json|markdown|text]
```
- 範例：`talkpython episodes recent --limit 5`

#### 3. 取得單集詳細資訊 (Get Episode Details)
依據單集 Show ID 取得完整中繼資料、摘要與相關連結：
```bash
talkpython episodes get <SHOW_ID> [--format json|markdown|text]
```
- 範例：`talkpython episodes get 450`

#### 4. 單集逐字稿 (Episode Transcripts)
取得單集的純文字逐字稿或帶有時間戳記的 WebVTT 格式：
```bash
# 純文字逐字稿 (Plain text)
talkpython episodes transcript <SHOW_ID>

# WebVTT 格式 (含時間戳記)
talkpython episodes transcript-vtt <SHOW_ID>
```
- 範例：`talkpython episodes transcript 400`

#### 5. 列出所有單集 (List Episodes)
列出全部單集 ID 與標題：
```bash
talkpython episodes list [--format json|markdown|text]
```

---

### B. 線上課程 (Talk Python Training Courses)

#### 1. 搜尋課程 (Search Courses)
搜尋課程名稱、章節（Chapters）及單元（Lectures）：
```bash
talkpython courses search "<QUERY>" [--course-id <INT>] [--format json|markdown|text]
```
- 範例：`talkpython courses search "docker" --format markdown`
- 範例（指定課程內搜尋）：`talkpython courses search "asyncio" --course-id 15`

#### 2. 取得課程詳細大綱 (Get Course Details)
依據 Course ID 取得課程完整大綱、章節與單元清單：
```bash
talkpython courses get <COURSE_ID> [--format json|markdown|text]
```
- 範例：`talkpython courses get 10`

#### 3. 列出所有課程 (List Courses)
列出 Talk Python Training 上所有可用的課程：
```bash
talkpython courses list [--format json|markdown|text]
```

---

### C. 訪賓資訊 (Podcast Guests)

#### 1. 搜尋訪賓 (Search Guests)
依名稱或部分名稱搜尋來賓：
```bash
talkpython guests search "<QUERY>" [--limit <INT>] [--format json|markdown|text]
```
- 範例：`talkpython guests search "tiangolo"`

#### 2. 取得訪賓詳細資料 (Get Guest Info)
依據 Guest ID 取得訪賓個人簡介與受訪單集紀錄：
```bash
talkpython guests get <GUEST_ID> [--format json|markdown|text]
```

#### 3. 列出所有訪賓 (List Guests)
依受訪次數由多到少排序列出所有訪賓：
```bash
talkpython guests list [--format json|markdown|text]
```

---

## 3. AI Agent 操作指引 (Agent Workflow Guide)

當使用者提出與 Python 生態系、Talk Python 播客或訓練課程相關的問題時，AI Agent 應採取以下標準作業流程：

### 流程步驟：

```mermaid
flowchart TD
    A[使用者提問 Talk Python / Python 相關話題] --> B{檢查 talkpython CLI 是否就緒}
    B -- 否 --> C[執行 uv tool install 安裝]
    B -- 是 --> D[判斷查詢類型]
    C --> D
    D -- 搜尋單集/主題 --> E[執行 talkpython episodes search]
    D -- 查詢課程/教學 --> F[執行 talkpython courses search]
    D -- 查詢來賓/講者 --> G[執行 talkpython guests search]
    E --> H{是否需要深入探討/精確細節?}
    H -- 是 --> I[執行 talkpython episodes transcript <SHOW_ID>]
    H -- 否 --> J[整理單集資訊]
    I --> K[從逐字稿擷取重要觀點/引言/程式碼]
    F --> L[整理課程大綱與章節建議]
    G --> M[整理來賓背景與受訪紀錄]
    J --> N[以繁體中文向使用者回報完整解答]
    K --> N
    L --> N
    M --> N
```

### 最佳實踐準則 (Best Practices)：

1. **結構化解析優先**：在 Agent 內部進行自動化過濾與比對時，建議加上 `--format json` 取得結構化 JSON 輸出，便於精確擷取 Show ID、標題或章節資訊。
2. **逐字稿深度檢索**：當使用者詢問「某集節目中來賓如何評價 X」、「節目中提到的架構為何」等深入問題時，先透過 `search` 找到對應的 `SHOW_ID`，再使用 `talkpython episodes transcript <SHOW_ID>` 讀取逐字稿進行重點摘要。
3. **資訊引用與回覆格式**：
   - 清楚標註 **單集編號 (Show ID)**、**單集標題**、**發布日期** 與 **訪賓姓名**。
   - 若為課程，清楚標註 **課程名稱**、**章節 (Chapter)** 與 **單元 (Lecture)**。
   - 附上官方連結（例如 `https://talkpython.fm/episodes/show/<SHOW_ID>` 或 `https://training.talkpython.fm/courses/explore_<COURSE_ID>`）。

---

## 4. 範例對話 (Example Interactions)

### 範例 1：搜尋主題單集與摘要

**使用者**：「我想知道 Talk Python 有哪些討論 uv 或 package management 的單集？」

**Agent 執行**：
```bash
talkpython episodes search "uv package manager" --limit 3 --format json
```

**Agent 回應**：
> 找到以下相關單集：
> 1. **#448: Python Packaging with uv and Astral**
>    - **來賓**：Charlie Marsh
>    - **內容摘要**：討論了 Astral 推出的 uv 專案，如何用 Rust 重新構建超高速的 Python 套件與環境管理工具。
>    - **連結**：https://talkpython.fm/episodes/show/448

---

### 範例 2：從單集逐字稿提取深入觀點

**使用者**：「請幫我看看 Talk Python 第 400 集中討論的主要重點是什麼？」

**Agent 執行**：
```bash
talkpython episodes get 400 --format json
talkpython episodes transcript 400
```

**Agent 回應**：
> 分析第 400 集逐字稿後，為您整理核心重點如下：
> - ...（摘要關鍵議題與引述觀點）...
