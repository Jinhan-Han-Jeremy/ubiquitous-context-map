# Living Documentation（通用語言與上下文映射）

[English](README.md) | [한국어](README.ko.md) | [简体中文](README.zh-CN.md) | **繁體中文（台灣）** | [日本語](README.ja.md)

一套基於領域驅動設計（DDD）的活文件（Living Documentation）Skill 工具包，協助團隊由 **通用語言（Ubiquitous Language）** 順暢推進至 **限界上下文（Bounded Context）** 與 **上下文映射（Context Map）**，讓文件隨程式碼庫持續演進而不脫節。支援 **Claude（Claude Code）、GPT（Codex）、Gemini（Gemini CLI · Antigravity）、Qwen（Qwen Code）** 與各大網頁版 AI 助手。

## 兩步驟工作流一覽

```text
[第 1 步] 專案說明（強烈建議搭配事件風暴 Event Storming 產出）
   │
   ▼  ubiquitous-language-zh-tw（或其他語言版本）
   └─▶ terminology-manual/ubiquitous_language.md
       （通用語言術語表、推薦領域命名、聚合 Aggregate、領域事件等）
   │
   ▼  bounded-contexts-and-context-map-zh-tw
[第 2 步] terminology-manual/bounded-contexts-and-context-map-zh-tw.md
       （限界上下文邊界規格、As-Is / To-Be 上下文映射圖、串接與防腐禁令）
```

## 內含 Skills

| Skill | 語言 | 輸入 | 產出檔案 |
|---|---|---|---|
| `ubiquitous-language-zh-tw` | 繁體中文（台灣） | 專案說明、PRD、程式碼庫 *（搭配事件風暴產出更精準）* | `terminology-manual/ubiquitous_language.md` — 活文件術語表、推薦領域類別／方法命名、聚合、領域事件、跨上下文一詞多義比較 |
| `bounded-contexts-and-context-map-zh-tw` | 繁體中文（台灣） | `ubiquitous_language.md` 與已定領域名稱（+ 專案說明） | `terminology-manual/bounded-contexts-and-context-map-zh-tw.md` — 限界上下文 5 項規格、子域分類、9 大模式 As-Is / To-Be 上下文映射 |
| `ubiquitous-language-en` / `bounded-contexts-and-context-map-en` | English | 同上 | 英文版 |
| `ubiquitous-language-ko` / `bounded-contexts-and-context-map-ko` | 한국어 | 同上 | 韓文版 |
| `ubiquitous-language-zh-cn` / `bounded-contexts-and-context-map-zh-cn` | 简体中文 | 同上 | 簡體中文版 |
| `ubiquitous-language-ja` / `bounded-contexts-and-context-map-ja` | 日本語 | 同上 | 日文版 |

## 各 Skill 產出內容

### 1. `ubiquitous-language-zh-tw`（通用語言產生器）
輸入專案說明（附上事件風暴結果效果最佳），產出並維護 **`terminology-manual/ubiquitous_language.md`**：
- **核心領域術語表**：明確業務定義、行為主體（7 種活動原型）、標的、觸發前提與例句
- **推薦領域命名與聚合（Aggregate）**：貼合業務的類別名、方法名、聚合與過去式領域事件建議
- **跨上下文一詞多義比較**：透過 4 大類掃描提前揭露「同字不同義」陷阱
- **待討論議題與變更紀錄**：不臆測規則，未定案項目加上 `（假設）` 供規劃會議拍板

### 2. `bounded-contexts-and-context-map-zh-tw`（限界上下文與上下文映射產生器）
依據第 1 步產出的通用語言與領域名稱，建立並維護 **`terminology-manual/bounded-contexts-and-context-map-zh-tw.md`**：
- **限界上下文定界**：透過子域分類（`Core`/`Supporting`/`Generic`）、三訊號檢核與禁止過度拆分條件定案邊界
- **5 項上下文規格**：權責歸屬、寫入權（Source of Truth）、Inbound/Outbound 契約與邊界外範圍
- **As-Is / To-Be 上下文映射**：依協商籌碼、溝通成本與核心域污染風險判別 9 大 DDD 模式（`ACL`、`OHS/PL`、`C/S`、`SK`、`CF`、`Partnership`、`Separate Ways`、`Big Ball of Mud`），附 Mermaid 圖表與禁令
- **雙向同步**：邊界拆分或合併時，同步提示更新 `ubiquitous_language.md`

## 安裝方式

標準 `SKILL.md` 格式，完整支援 **Claude、GPT（Codex）、Gemini（CLI · Antigravity）、Qwen（Qwen Code）**。

### 1. 透過 `npx`（`skills` CLI）一鍵安裝（推薦）

**一次安裝台灣繁體中文版至 Claude · GPT（Codex）· Gemini（CLI/Antigravity）· Qwen：**

```bash
npx -y skills add Jinhan-Han-Jeremy/ubiquitous-context-map -g -a claude-code codex gemini-cli antigravity qwen-code -s ubiquitous-language-zh-tw bounded-contexts-and-context-map-zh-tw --copy -y
```

**各平台單獨安裝：**

| 平台／模型 | Agent ID | 全域安裝指令（繁體中文版） | 安裝目錄 |
|---|---|---|---|
| **Claude**（Claude Code） | `claude-code` | `npx -y skills add Jinhan-Han-Jeremy/ubiquitous-context-map -g -a claude-code -s ubiquitous-language-zh-tw bounded-contexts-and-context-map-zh-tw --copy -y` | `~/.claude/skills/` |
| **GPT**（OpenAI Codex CLI） | `codex` | `npx -y skills add Jinhan-Han-Jeremy/ubiquitous-context-map -g -a codex -s ubiquitous-language-zh-tw bounded-contexts-and-context-map-zh-tw --copy -y` | `~/.codex/skills/` |
| **Gemini**（Gemini CLI · Antigravity） | `gemini-cli`, `antigravity` | `npx -y skills add Jinhan-Han-Jeremy/ubiquitous-context-map -g -a gemini-cli antigravity -s ubiquitous-language-zh-tw bounded-contexts-and-context-map-zh-tw --copy -y` | `~/.agents/skills/`, `~/.gemini/config/skills/` |
| **Qwen**（Qwen Code CLI） | `qwen-code` | `npx -y skills add Jinhan-Han-Jeremy/ubiquitous-context-map -g -a qwen-code -s ubiquitous-language-zh-tw bounded-contexts-and-context-map-zh-tw --copy -y` | `~/.qwen/skills/` |

> 僅安裝於目前專案請移除 `-g`；要一次安裝全部語言請改用 `-s "*"`；後續更新執行 `npx skills update -g`。

### 2. Claude Code 外掛安裝
```text
/plugin marketplace add Jinhan-Han-Jeremy/ubiquitous-context-map
/plugin install living-documentation@pathcraft
```

### 3. 網頁版聊天免安裝使用（ChatGPT · Claude.ai · Gemini · Qwen Chat）
直接將對應 `SKILL.md` 上傳至 Custom GPT / Claude Project / Gemini Gem 或聊天視窗即可：
- 第 1 步：`skills/ubiquitous-language-zh-tw/SKILL.md`
- 第 2 步：`skills/bounded-contexts-and-context-map-zh-tw/SKILL.md`

## 使用方式

| 平台 | 呼叫方式 |
|---|---|
| **Claude Code / Gemini CLI / Antigravity / Qwen Code** | 輸入 `/ubiquitous-language-zh-tw` → `/bounded-contexts-and-context-map-zh-tw` |
| **GPT（OpenAI Codex CLI）** | 輸入 `$ubiquitous-language-zh-tw` → `$bounded-contexts-and-context-map-zh-tw` |
| **網頁版聊天** | 附上 `SKILL.md` 並貼上下方兩步驟提示詞與專案說明 |

### 第 1 步：產生通用語言、領域命名與聚合
```text
/ubiquitous-language-zh-tw
請依據以下專案說明與事件風暴結果，整理通用語言、推薦領域名稱與聚合，
產出 terminology-manual/ubiquitous_language.md。
```

### 第 2 步：產生限界上下文與上下文映射
```text
/bounded-contexts-and-context-map-zh-tw
請讀取 terminology-manual/ubiquitous_language.md 與已定領域名稱，
劃分限界上下文並產出 As-Is / To-Be 上下文映射圖。
```

## 隱私與授權
本專案僅包含純 Markdown 指令，不執行程式碼、不發起網路請求、不蒐集任何資料（詳見 [PRIVACY.md](PRIVACY.md)）。  
[MIT](LICENSE) © 2026 Jinhan Han (pathcraft - Path Creator)
