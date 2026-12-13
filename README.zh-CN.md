# Living Documentation（统一语言与上下文映射）

[English](README.md) | [한국어](README.ko.md) | **简体中文** | [繁體中文（台灣）](README.zh-TW.md) | [日本語](README.ja.md)

一套基于领域驱动设计（DDD）的活文档（Living Documentation）Skill 工具包，帮助团队从 **统一语言（Ubiquitous Language）** 平滑推进到 **限界上下文（Bounded Context）** 与 **上下文映射（Context Map）**，让文档随代码库持续演进、永不脱节。支持 **Claude（Claude Code）、GPT（Codex）、Gemini（Gemini CLI · Antigravity）、Qwen（Qwen Code）** 及各类网页端 AI 助手。

## 两步工作流一览

```text
[第 1 步] 项目描述（强烈建议附带事件风暴 Event Storming 产出）
   │
   ▼  ubiquitous-language-zh-cn（或其他语言版本）
   └─▶ terminology-manual/ubiquitous_language.md
       （统一语言术语表、推荐领域命名、聚合 Aggregate、领域事件等）
   │
   ▼  bounded-contexts-and-context-map-zh-cn
[第 2 步] terminology-manual/bounded-contexts-and-context-map-zh-cn.md
       （限界上下文边界规格、As-Is / To-Be 上下文映射图、集成与防腐禁令）
```

## 包含的 Skills

| Skill | 语言 | 输入 | 产出文档 |
|---|---|---|---|
| `ubiquitous-language-zh-cn` | 简体中文 | 项目描述、PRD、代码库 *（附带事件风暴产出更精准）* | `terminology-manual/ubiquitous_language.md` — 活文档术语表、推荐领域类名/方法名、聚合、领域事件、跨上下文多义词对比 |
| `bounded-contexts-and-context-map-zh-cn` | 简体中文 | `ubiquitous_language.md` 与已定领域命名（+ 项目描述） | `terminology-manual/bounded-contexts-and-context-map-zh-cn.md` — 限界上下文 5 项规格、子域分类、9 大模式 As-Is / To-Be 上下文映射 |
| `ubiquitous-language-en` / `bounded-contexts-and-context-map-en` | English | 同上 | 英文版 |
| `ubiquitous-language-ko` / `bounded-contexts-and-context-map-ko` | 한국어 | 同上 | 韩文版 |
| `ubiquitous-language-zh-tw` / `bounded-contexts-and-context-map-zh-tw` | 繁體中文（台灣） | 同上 | 台湾繁体版 |
| `ubiquitous-language-ja` / `bounded-contexts-and-context-map-ja` | 日本語 | 同上 | 日文版 |

## 各 Skill 核心产出

### 1. `ubiquitous-language-zh-cn`（统一语言生成器）
输入项目描述（附带事件风暴结果效果最佳），自动产出并维护 **`terminology-manual/ubiquitous_language.md`**：
- **核心领域术语表**：业务定义、行为主体（7 种活动原型）、客体、触发前提与例句
- **推荐领域命名与聚合（Aggregate）**：对齐业务的类名、方法名、聚合与过去式领域事件建议
- **跨上下文多义词对比**：4 大类扫描提前暴露“同词异义”陷阱
- **待确认议题与变更记录**：杜绝臆测，未确认项标注 `（假设）` 供需求评审拍板

### 2. `bounded-contexts-and-context-map-zh-cn`（限界上下文与上下文映射生成器）
基于第 1 步生成的统一语言与领域命名，产出并维护 **`terminology-manual/bounded-contexts-and-context-map-zh-cn.md`**：
- **限界上下文定界**：结合子域分类（`Core`/`Supporting`/`Generic`）、三信号检验与防过度拆分红线敲定边界
- **5 项上下文规格**：归属权、写权限（Source of Truth）、Inbound/Outbound 契约与边界外范围
- **As-Is / To-Be 上下文映射**：按团队议价力、沟通成本与核心域污染风险分辨 9 大 DDD 模式（`ACL`、`OHS/PL`、`C/S`、`SK`、`CF`、`Partnership`、`Separate Ways`、`Big Ball of Mud`），附 Mermaid 架构图与禁令
- **双向同步**：上下文拆分或合并时，同步提示更新 `ubiquitous_language.md`

## 安装指南

标准 `SKILL.md` 格式，开箱适配 **Claude、GPT（Codex）、Gemini（CLI · Antigravity）、Qwen（Qwen Code）**。

### 1. 使用 `npx`（`skills` CLI）一键安装（推荐）

**一次性安装简体中文版至 Claude · GPT（Codex）· Gemini（CLI/Antigravity）· Qwen：**

```bash
npx -y skills add Jinhan-Han-Jeremy/ubiquitous-context-map -g -a claude-code codex gemini-cli antigravity qwen-code -s ubiquitous-language-zh-cn bounded-contexts-and-context-map-zh-cn --copy -y
```

**按平台单独安装：**

| 平台 / 模型 | Agent ID | 全局安装命令（简体中文版） | 安装目录 |
|---|---|---|---|
| **Claude**（Claude Code） | `claude-code` | `npx -y skills add Jinhan-Han-Jeremy/ubiquitous-context-map -g -a claude-code -s ubiquitous-language-zh-cn bounded-contexts-and-context-map-zh-cn --copy -y` | `~/.claude/skills/` |
| **GPT**（OpenAI Codex CLI） | `codex` | `npx -y skills add Jinhan-Han-Jeremy/ubiquitous-context-map -g -a codex -s ubiquitous-language-zh-cn bounded-contexts-and-context-map-zh-cn --copy -y` | `~/.codex/skills/` |
| **Gemini**（Gemini CLI · Antigravity） | `gemini-cli`, `antigravity` | `npx -y skills add Jinhan-Han-Jeremy/ubiquitous-context-map -g -a gemini-cli antigravity -s ubiquitous-language-zh-cn bounded-contexts-and-context-map-zh-cn --copy -y` | `~/.agents/skills/`, `~/.gemini/config/skills/` |
| **Qwen**（Qwen Code CLI） | `qwen-code` | `npx -y skills add Jinhan-Han-Jeremy/ubiquitous-context-map -g -a qwen-code -s ubiquitous-language-zh-cn bounded-contexts-and-context-map-zh-cn --copy -y` | `~/.qwen/skills/` |

> 仅安装到当前项目请去掉 `-g`；如需安装全部语言版本将 `-s ...` 替换为 `-s "*"`；后续更新运行 `npx skills update -g`。

### 2. Claude Code 插件安装
```text
/plugin marketplace add Jinhan-Han-Jeremy/ubiquitous-context-map
/plugin install living-documentation@pathcraft
```

### 3. 网页端免安装使用（ChatGPT · Claude.ai · Gemini · 通义千问 Qwen Chat）
直接上传或粘贴对应 `SKILL.md` 到对话或自定义助手指令中：
- 第 1 步：`skills/ubiquitous-language-zh-cn/SKILL.md`
- 第 2 步：`skills/bounded-contexts-and-context-map-zh-cn/SKILL.md`

## 使用方式

| 平台 | 调用方式 |
|---|---|
| **Claude Code / Gemini CLI / Antigravity / Qwen Code** | 输入 `/ubiquitous-language-zh-cn` → `/bounded-contexts-and-context-map-zh-cn` |
| **GPT（OpenAI Codex CLI）** | 输入 `$ubiquitous-language-zh-cn` → `$bounded-contexts-and-context-map-zh-cn` |
| **网页端聊天** | 附上 `SKILL.md` 并输入下方两步提示词与项目描述 |

### 第 1 步：生成统一语言、领域命名与聚合
```text
/ubiquitous-language-zh-cn
请根据以下项目描述和事件风暴结果，提炼统一语言、推荐领域命名与聚合，
生成 terminology-manual/ubiquitous_language.md。
```

### 第 2 步：生成限界上下文与上下文映射
```text
/bounded-contexts-and-context-map-zh-cn
请读取 terminology-manual/ubiquitous_language.md 与已定领域命名，
划分限界上下文并输出 As-Is / To-Be 上下文映射图。
```

## 隐私与许可
本工具包仅包含纯 Markdown 指令，不执行代码、不发起网络请求、不收集任何数据（详见 [PRIVACY.md](PRIVACY.md)）。  
[MIT](LICENSE) © 2026 Jinhan Han (pathcraft - Path Creator)
