# Living Documentation（限界上下文 · 通用語言 · 上下文映射）

[English](README.md) | [한국어](README.ko.md) | [简体中文](README.zh-CN.md) | **繁體中文（台灣）** | [日本語](README.ja.md)

一套基於領域驅動設計（DDD）的 **三階段活文件（Living Documentation）Skill 工具包**，引導開發團隊與 AI 寫程式 Agent 依循 **限界上下文識別（`bounded-contexts`）→ 依上下文獨立鎖定通用語言（`ubiquitous-language`）→ 拓撲適配上下文映射（`contexts-map`）** 的嚴謹因果順序產出架構規格，並隨程式碼庫演進持續同步。

完整支援 **Claude（Claude Code）、GPT（OpenAI Codex）、Gemini（Gemini CLI · Antigravity）、Meta Muse（Muse · Muse Code）** 與各大網頁版 AI 聊天助手。

---

## 1. 什麼時候該使用這套 Skills？（適用情境）

1. **新專案／MVP 動手寫程式之前（事件風暴或 PRD 定案後）**
   - 在寫下第一行程式碼前，一次定案 **頂層套件目錄與資料庫 Schema 的 1:1 實體隔離（`1 個上下文 = 1 個頂層套件 = 1 套獨立 DB Schema`）、類別／方法／`Enum` 列舉命名、TDD 單元測試不變條件與跨模組事件契約**。
2. **多位工程師或多個 AI Agent 平行開發之前**
   - 當多位開發者或 AI Subagent（多 Worktree）同時實作不同功能時，確保檔案所有權與資料表寫入權限完全不重疊、零衝突。
3. **拆解龐大單體架構或重構「上帝類別」（塞滿 50 個欄位的 `User` / `Order`）**
   - 從糾纏的既有程式碼庫（大泥球 `Big Ball of Mud`）中切出乾淨的領域邊界，配置防腐層（`ACL`）並對照重構既有不良命名。
4. **消除 PM · 領域專家 · 工程師之間的用詞落差並持續維護活文件**
   - 每次新增功能或業務政策時不必重寫整份文件，透過增量更新、變更紀錄（Living Changelog）與雙向同步建議，讓規格與程式碼永遠保持一致。

---

## 2. 產出檔案依什麼順序生成？（三階段流水線）

流水線遵循嚴格的因果順序：**先積極切開邊界（Step 1）→ 再於各邊界內 100% 獨立鎖定詞彙避免交叉污染（Step 2）→ 最後為所有跨邊界連線配置防腐與整合契約（Step 3）**。所有產出預設儲存於專案根目錄 `terminology-manual/` 下。

```text
[前置輸入] 專案說明 / PRD / 現有程式碼庫（★ 搭配事件風暴 Event Storming 產出時精準度最高）
   │
   ▼  Step 1. bounded-contexts-zh-tw（流水線第 2 步：積極邊界拆分）
   ├─▶ 📄 terminology-manual/bounded-contexts.md
   │   • 依樞紐事件（★）、策略觸發器、變更週期與外部依賴果斷細分限界上下文
   │   • 6 項詳細規格：子域等級、1:1 套件路徑與獨立 DB Schema 所有權、Inbound/Outbound、排除範圍
   │   • 無狀態純查詢／分頁切換嚴格歸入 Inbound Query，從源頭阻絕假查詢事件污染下游
   │
   ▼  Step 2. ubiquitous-language-zh-tw（流水線第 3 步：依上下文 100% 獨立鎖定通用語言）
   ├─▶ 📄 terminology-manual/ubiquitous_language.md
   │   • 自動讀取 bounded-contexts.md，在各上下文內部獨立定義詞彙，拒絕大一統模型
   │   • 核心名詞（聚合/實體/值物件/領域服務 + 專屬必填屬性）→ 防止上帝類別（God Class）
   │   • 核心動詞（Command / 過去式 Domain Event）、狀態機（Enum·禁逆向回退）與不變條件（直連 TDD 單元測試）
   │   • 4 大類跨上下文一詞多義比較表與規劃會議待確認議題（Open Questions）
   │
   ▼  Step 3. contexts-map-zh-tw（流水線第 4 步：全面配置隔離與整合契約）
   └─▶ 📄 terminology-manual/contexts-map.md
       • 自動讀取前兩份文件，串接全部上下游（U/D）連線與 9 大 DDD 模式（OHS/PL、ACL 等）
       • 依部署拓撲精準處方：分散式微服務（訊息佇列·Outbox·DLQ·Saga）vs 模組化單體/本機單一 DB（行程內事件匯流排·本機 Outbox·Savepoint）
       • 阻斷兩個 Core 核心域間的雙向同步循環呼叫，禁用跨表實體 FK/JOIN（強制弱 ID/快照），產出零解析錯誤的 Mermaid 架構圖
```

> **快速捷徑說明**：
> - 小型功能或初期只想對齊業務詞彙時，可**單獨執行 `ubiquitous-language-zh-tw`**。
> - 若想在單一檔案快速合併檢視上下文與映射總覽，專案亦保留向下相容的二合一 Skill（`bounded-contexts-and-context-map-*`）。

---

## 3. 需要準備哪些專案內容？（輸入需求）

依手邊現有資料提供即可。**遇到缺少的資訊絕不憑空捏造**——Skill 會將缺少的關鍵問題**一次打包詢問**；若你指示「先照理解進行」，則會自動標註 `（假設）` 並移入**待確認議題（Open Questions）**供會議拍板。

| 輸入等級 | 建議提供的專案內容 | Skill 運作方式 |
|---|---|---|
| **最高精準度輸入（最推薦）** | **事件風暴（Event Storming）產出**（完整領域事件池、樞紐事件 `★`、自動化策略 `A → B`、規則群／聚合、狀態轉換表、未決議題表） | **零追問直接產出完整初稿**，並將文件中的 `?`、`未知`、`（假設）` 100% 移入待確認議題表 |
| **自由描述 / PRD 規格書** | 盡量涵蓋以下 **5 項核心資訊**：<br>1. **服務定義與主要流程**：解決誰的什麼痛點 + 1~3 條端到端代表情境<br>2. **參與角色與政策決策者**：使用者、維運、自動化／AI Agent 與團隊結構（多團隊 vs 獨立開發／單一小團隊）<br>3. **關鍵狀態轉換與鐵律**：核心標的經歷的階段與絕對不可違反的業務規則<br>4. **外部串接與部署拓撲**：第三方 API／本機檔案／舊系統 + **分散式微服務 vs 模組化單體／本機單一檔案 DB**<br>5. **目前痛點與易混淆字詞**：不同領域意思不同的字詞、發版瓶頸或連鎖故障點 | 自動萃取已知內容，**僅將缺少的核心問題一次打包詢問** |
| **現有程式碼庫** | 指定專案儲存庫或 `src/` 與資料庫 Schema 目錄 | 先掃描套件結構、實體、資料表與外部 API Client，於第 7-2 節直接對照列出既有不良命名與重構目標 |

---

## 4. 支援語言版本（5 國在地工程師標準術語）

| 語言 | Step 1：限界上下文 | Step 2：獨立通用語言 | Step 3：上下文映射 | 在地工程師慣用術語特色 |
|---|---|---|---|---|
| **繁體中文 (`-zh-tw`)** | `bounded-contexts-zh-tw` | `ubiquitous-language-zh-tw` | `contexts-map-zh-tw` | 台灣工程團隊慣用（`通用語言`、`限界上下文`、`值物件`、`列舉`、`領域服務`、`防腐層`、`共享核心`、`程式碼庫`、`單元測試`） |
| **简体中文 (`-zh-cn`)** | `bounded-contexts-zh-cn` | `ubiquitous-language-zh-cn` | `contexts-map-zh-cn` | 大陸研發慣用（`统一语言`、`限界上下文`、`值对象`、`枚举`、`防腐层`、`共享内核`、`代码库`、`单测`） |
| **한국어 (`-ko`)** | `bounded-contexts-ko` | `ubiquitous-language-ko` | `contexts-map-ko` | 바운디드 컨텍스트, 유비쿼터스 언어, 애그리거트, 도메인 서비스, 부패 방지 계층(`ACL`), 불변식 |
| **English (`-en`)** | `bounded-contexts-en` | `ubiquitous-language-en` | `contexts-map-en` | `Bounded Context`, `Ubiquitous Language`, `Aggregate`, `Domain Service`, `ACL`, `OHS/PL`, `Invariants` |
| **日本語 (`-ja`)** | `bounded-contexts-ja` | `ubiquitous-language-ja` | `contexts-map-ja` | 日本 DDD 標準譯名（`ユビキタス言語`、`境界づけられたコンテキスト`、`集約`、`値オブジェクト`、`腐敗防止層`） |

---

## 5. 安裝方式

### 1）透過 `npx`（`skills` CLI）一鍵安裝（推薦）

```bash
# 僅安裝台灣繁體中文三階段流水線（Claude Code + Codex + Gemini CLI + Antigravity）
npx -y skills add Jinhan-Han-Jeremy/ubiquitous-context-map -g -a claude-code codex gemini-cli antigravity -s bounded-contexts-zh-tw ubiquitous-language-zh-tw contexts-map-zh-tw --copy -y

# 或一次安裝全部語言版本
npx -y skills add Jinhan-Han-Jeremy/ubiquitous-context-map -g -a claude-code codex gemini-cli antigravity -s "*" --copy -y
```

| 平台／模型 | 安裝指令或方法（繁體中文三件組） | 安裝目錄 |
|---|---|---|
| **Claude**（Claude Code） | `npx -y skills add Jinhan-Han-Jeremy/ubiquitous-context-map -g -a claude-code -s bounded-contexts-zh-tw ubiquitous-language-zh-tw contexts-map-zh-tw --copy -y` | `~/.claude/skills/` |
| **GPT**（OpenAI Codex CLI） | `npx -y skills add Jinhan-Han-Jeremy/ubiquitous-context-map -g -a codex -s bounded-contexts-zh-tw ubiquitous-language-zh-tw contexts-map-zh-tw --copy -y` | `~/.codex/skills/` |
| **Gemini**（Gemini CLI · Antigravity） | `npx -y skills add Jinhan-Han-Jeremy/ubiquitous-context-map -g -a gemini-cli antigravity -s bounded-contexts-zh-tw ubiquitous-language-zh-tw contexts-map-zh-tw --copy -y` | `~/.agents/skills/`, `~/.gemini/config/skills/` |
| **Meta Muse**（Muse · Muse Code） | 將 `skills/<技能名>/SKILL.md` 複製至 `~/workspace/skills/<技能名>/SKILL.md`，或在 Muse 聊天視窗貼上 `SKILL.md` 並請它記住此 Skill | `~/workspace/skills/` *（或 `~/workspace/custom-skills/`）* |

> 僅安裝於目前專案請移除 `-g`；後續更新執行 `npx skills update -g`。

### 2）作為 Claude Code 外掛安裝

```text
/plugin marketplace add Jinhan-Han-Jeremy/ubiquitous-context-map
/plugin install living-documentation@pathcraft
```

### 3）網頁版聊天免 CLI 使用（ChatGPT · Claude.ai · Gemini · Meta Muse 網頁／App）

依序上傳或貼上 `skills/bounded-contexts-zh-tw/SKILL.md` → `skills/ubiquitous-language-zh-tw/SKILL.md` → `skills/contexts-map-zh-tw/SKILL.md`，搭配下方範例提示詞送出，即可直接產出完整 Markdown。

---

## 6. 實戰範例提示詞（可直接複製貼上）

> **各平台呼叫前綴**：
> - **Claude Code / Gemini CLI / Antigravity / Meta Muse**：以 `/技能名` 開頭（如 `/bounded-contexts-zh-tw`）
> - **OpenAI Codex CLI**：以 `$技能名` 開頭（如 `$bounded-contexts-zh-tw`）

### A. 標準三步驟完整執行（已有事件風暴或詳細 PRD 時）

**Step 1 —— 劃分細粒度限界上下文與實體隔離規格（`bounded-contexts.md`）**
```text
/bounded-contexts-zh-tw
請依據下方的專案說明與事件風暴產出，按樞紐事件、策略觸發器、變更週期與外部依賴積極切分邊界，
產出 terminology-manual/bounded-contexts.md。
（部署拓撲：本機單一 SQLite 模組化單體 / 或分散式微服務）

[在此貼上專案說明與事件風暴內容]
```

**Step 2 —— 提煉各上下文 100% 獨立的通用語言與 TDD 不變條件（`ubiquitous_language.md`）**
```text
/ubiquitous-language-zh-tw
請讀取剛產出的 terminology-manual/bounded-contexts.md 與上述事件風暴內容，
於每個上下文內部獨立定義名詞（聚合/實體/值物件/領域服務）、動詞（Command/Domain Event）、
狀態機（Enum）、專屬必填屬性與業務不變條件，產出 terminology-manual/ubiquitous_language.md。
```

**Step 3 —— 產出完整上下文映射與防腐整合契約（`contexts-map.md`）**
```text
/contexts-map-zh-tw
請讀取 terminology-manual/bounded-contexts.md 與 terminology-manual/ubiquitous_language.md，
為所有跨上下文連線標定上下游（U/D）方向、9 大 DDD 模式（OHS/PL、ACL 等）、容錯補償策略、
防越界紅線與 Mermaid 架構圖，產出 terminology-manual/contexts-map.md。
```

---

### B. 常見開發情境提示詞

**情境 1 —— 只有初步構想，想快速取得含假設標記的架構初稿**
```text
/bounded-contexts-zh-tw
我們要開發一個精品寄售、鑑定與分潤撥款平台：賣家寄出商品後由鑑定師驗真評級，買家付款進入託管，
簽收滿 7 天後扣除手續費撥款給賣家。初期由小團隊以 PostgreSQL 模組化單體開發。
未定案細節請直接推進，並標註（假設）列入待確認議題表。
```

**情境 2 —— 掃描既有單體程式碼庫，規劃模組拆分與重構不良命名**
```text
/bounded-contexts-zh-tw
請掃描目前專案 src/ 下的領域程式碼與資料庫 Schema，診斷高耦合瓶頸，
產出用於模組化單體拆分的 terminology-manual/bounded-contexts.md。
```
*（接著執行 `/ubiquitous-language-zh-tw`，即可自動將既有不良類別／方法名對照列入 `應避免的命名／既有程式碼` 欄位。）*

**情境 3 —— 新增功能後增量更新活文件**
```text
/bounded-contexts-zh-tw
請在保留既有 terminology-manual/ 文件共識的前提下，評估新增的「夥伴推薦分潤結算」功能：
判斷該併入既有上下文或拆為新限界上下文，更新 bounded-contexts.md，
並一併列出 ubiquitous_language.md 與 contexts-map.md 需同步修改的項目。
```

---

## 隱私與授權

本套件僅包含純 Markdown 指令（`SKILL.md`），不執行任何程式碼、不發起網路請求、不蒐集任何資料（詳見 [PRIVACY.md](PRIVACY.md)）。  
[MIT](LICENSE) © 2026 Jinhan Han (pathcraft - Path Creator)
