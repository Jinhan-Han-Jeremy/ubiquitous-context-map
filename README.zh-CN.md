# Living Documentation（限界上下文 · 统一语言 · 上下文映射）

[English](README.md) | [한국어](README.ko.md) | **简体中文** | [繁體中文（台灣）](README.zh-TW.md) | [日本語](README.ja.md)

一套基于领域驱动设计（DDD）的 **三阶段活文档（Living Documentation）Skill 工具包**，引导研发团队与 AI 编程 Agent 按 **限界上下文识别（`bounded-contexts`）→ 按上下文独立锁定统一语言（`ubiquitous-language`）→ 拓扑适配上下文映射（`contexts-map`）** 的严密因果顺序产出架构规范，并随代码库演进持续同步。

开箱兼容 **Claude（Claude Code）、GPT（OpenAI Codex）、Gemini（Gemini CLI · Antigravity）、Meta Muse（Muse · Muse Code）** 及各大网页端 AI 对话助手。

---

## 1. 什么时候使用这套 Skills？（适用场景）

1. **新项目 / MVP 动手写代码之前（事件风暴或 PRD 定稿后）**
   - 在写第一行代码前，一次性敲定 **顶层包目录与数据库 Schema 的 1:1 物理隔离（`1 个上下文 = 1 个顶层包 = 1 套独立 DB Schema`）、类名/方法名/`Enum` 枚举、TDD 单测业务不变量与模块间事件契约**。
2. **多工程师或多 AI Agent 并行开发之前**
   - 当多个工程师或 AI Subagent（多 Worktree）同时并行写代码时，确保文件归属权与数据库表写入权零重叠、零冲突。
3. **拆解巨石单体或重构“上帝类”（50 个字段的 `User` / `Order`）**
   - 从纠缠的老代码库（大泥球 `Big Ball of Mud`）中剥离清晰的领域边界，加装防腐层（`ACL`）并对照清理存量糟糕命名。
4. **打通产品（PM）· 业务专家 · 研发之间的术语墙并长期保鲜文档**
   - 每次新增需求或规则时，无需推倒重写，通过增量更新、变更记录（Living Changelog）与上下游反向同步提示让文档与代码始终对齐。

---

## 2. 产出文档按什么顺序生成？（三阶段流水线）

流水线遵循严格的因果顺序：**先激进切分边界（Step 1）→ 再在各边界内 100% 独立锁定词汇避免交叉污染（Step 2）→ 最后为全部跨边界连线配置防腐与通信契约（Step 3）**。所有产出默认保存在项目根目录 `terminology-manual/` 下。

```text
[前置输入] 项目说明 / PRD / 现有代码库（★ 附带事件风暴 Event Storming 产出时精度最高）
   │
   ▼  Step 1. bounded-contexts-zh-cn（流水线第 2 步：激进边界拆分）
   ├─▶ 📄 terminology-manual/bounded-contexts.md
   │   • 依据枢纽事件（★）、策略触发器、状态变更频率与外部依赖果断细分限界上下文
   │   • 6 项详细规格：子域等级、1:1 包路径与独立 DB Schema 归属权、Inbound/Outbound、排除范围
   │   • 纯无状态查询/页签切换严格归入 Inbound Query，从源头杜绝伪查询事件污染下游
   │
   ▼  Step 2. ubiquitous-language-zh-cn（流水线第 3 步：按上下文 100% 独立锁定统一语言）
   ├─▶ 📄 terminology-manual/ubiquitous_language.md
   │   • 自动读取 bounded-contexts.md，在各上下文内部独立定义术语，拒绝大一统模型
   │   • 核心名词（聚合/实体/值对象/领域服务 + 专属必填属性）→ 根治上帝类（God Class）
   │   • 核心动词（Command / 过去式 Domain Event）、状态机（Enum·禁逆向回退）与业务不变量（直连 TDD 单测）
   │   • 4 大类跨上下文多义词对比表与需求评审待确认议题（Open Questions）
   │
   ▼  Step 3. contexts-map-zh-cn（流水线第 4 步：全面落地隔离与集成契约）
   └─▶ 📄 terminology-manual/contexts-map.md
       • 自动读取前两份文档，补齐全部上下游（U/D）连线与 9 大 DDD 模式（OHS/PL、ACL 等）
       • 按部署拓扑精准开方：分布式微服务（消息中间件·Outbox·DLQ·Saga）vs 模块化单体/本地单库（进程内事件总线·本地 Outbox·Savepoint）
       • 阻断两个 Core 核心域间的双向同步循环调用，禁跨库表物理 FK/JOIN（强制弱 ID/快照），输出零语法报错 Mermaid 架构图
```

> **快捷路径说明**：
> - 小型需求或早期统一业务词汇时，可**单独运行 `ubiquitous-language-zh-cn`**。
> - 如需在单份文档中快速合并输出上下文与映射概览，仓库亦保留了向后兼容的二合一 Skill（`bounded-contexts-and-context-map-*`）。

---

## 3. 需要准备哪些项目信息？（输入要求）

按手头现有材料输入即可。**遇到缺失信息时绝不凭空编造**——Skill 会将缺失的关键点**一次性打包追问**；若你指定“先按理解推进”，则自动标注 `（假设）` 并归入**待确认议题（Open Questions）**供评审拍板。

| 输入档位 | 建议提供的项目内容 | Skill 处理机制 |
|---|---|---|
| **最高精度输入（强烈推荐）** | **事件风暴（Event Storming）产出**（完整领域事件池、枢纽事件 `★`、自动化策略 `A → B`、规则簇/聚合、状态流转表、未决问题表） | **零追问直接输出完整初稿**，并将原文中的 `?`、`未知`、`（假设）` 100% 迁入待确认议题表 |
| **自由描述 / PRD 文档** | 尽可能包含以下 **5 项核心要素**：<br>1. **产品定位与主链路**：解决谁的什么痛点 + 1~3 条端到端代表流程<br>2. **参与角色与规则决策方**：用户角色、运营、自动化/AI Agent 及团队规模（多团队 vs 独立开发/单小团队）<br>3. **关键生命周期与铁律**：核心对象经历的状态及绝不可违反的业务规则<br>4. **外部集成与部署形态**：第三方接口/本地文件/遗留系统 + **分布式微服务 vs 模块化单体/本地单文件 DB**<br>5. **当前痛点与易混淆词**：不同环节含义不同的词、发版阻塞点或级联故障点 | 自动提取已知信息，**仅将缺失的核心问题一次性打包提问** |
| **存量代码库** | 指定项目仓库或 `src/` 与数据库表结构目录 | 先扫描包结构、实体、库表与外部客户端，在第 7-2 节直接对照标出存量糟糕命名与重构目标 |

---

## 4. 支持的语言版本（5 种语言地道研发术语适配）

| 语言 | Step 1：限界上下文 | Step 2：独立统一语言 | Step 3：上下文映射 | 本地化研发标准术语亮点 |
|---|---|---|---|---|
| **简体中文 (`-zh-cn`)** | `bounded-contexts-zh-cn` | `ubiquitous-language-zh-cn` | `contexts-map-zh-cn` | 大陆研发惯用（`统一语言`、`限界上下文`、`聚合`、`值对象`、`枚举`、`领域服务`、`防腐层`、`共享内核`、`单测`） |
| **繁體中文 (`-zh-tw`)** | `bounded-contexts-zh-tw` | `ubiquitous-language-zh-tw` | `contexts-map-zh-tw` | 台湾研发惯用（`通用語言`、`限界上下文`、`值物件`、`列舉`、`領域服務`、`防腐層`、`共享核心`、`程式碼庫`） |
| **한국어 (`-ko`)** | `bounded-contexts-ko` | `ubiquitous-language-ko` | `contexts-map-ko` | 바운디드 컨텍스트, 유비쿼터스 언어, 애그리거트, 도메인 서비스, 부패 방지 계층(`ACL`), 불변식 |
| **English (`-en`)** | `bounded-contexts-en` | `ubiquitous-language-en` | `contexts-map-en` | `Bounded Context`, `Ubiquitous Language`, `Aggregate`, `Domain Service`, `ACL`, `OHS/PL`, `Invariants` |
| **日本語 (`-ja`)** | `bounded-contexts-ja` | `ubiquitous-language-ja` | `contexts-map-ja` | 日本 DDD 标准译名（`ユビキタス言語`、`境界づけられたコンテキスト`、`集約`、`値オブジェクト`、`腐敗防止層`） |

---

## 5. 安装指南

### 1）通过 `npx`（`skills` CLI）一键安装（推荐）

```bash
# 仅安装简体中文三阶段流水线（Claude Code + Codex + Gemini CLI + Antigravity）
npx -y skills add Jinhan-Han-Jeremy/ubiquitous-context-map -g -a claude-code codex gemini-cli antigravity -s bounded-contexts-zh-cn ubiquitous-language-zh-cn contexts-map-zh-cn --copy -y

# 或一次性安装全部语言版本
npx -y skills add Jinhan-Han-Jeremy/ubiquitous-context-map -g -a claude-code codex gemini-cli antigravity -s "*" --copy -y
```

| 平台 / 模型 | 安装命令或方法（简体中文三件套） | 安装目录 |
|---|---|---|
| **Claude**（Claude Code） | `npx -y skills add Jinhan-Han-Jeremy/ubiquitous-context-map -g -a claude-code -s bounded-contexts-zh-cn ubiquitous-language-zh-cn contexts-map-zh-cn --copy -y` | `~/.claude/skills/` |
| **GPT**（OpenAI Codex CLI） | `npx -y skills add Jinhan-Han-Jeremy/ubiquitous-context-map -g -a codex -s bounded-contexts-zh-cn ubiquitous-language-zh-cn contexts-map-zh-cn --copy -y` | `~/.codex/skills/` |
| **Gemini**（Gemini CLI · Antigravity） | `npx -y skills add Jinhan-Han-Jeremy/ubiquitous-context-map -g -a gemini-cli antigravity -s bounded-contexts-zh-cn ubiquitous-language-zh-cn contexts-map-zh-cn --copy -y` | `~/.agents/skills/`, `~/.gemini/config/skills/` |
| **Meta Muse**（Muse · Muse Code） | 将 `skills/<技能名>/SKILL.md` 复制到 `~/workspace/skills/<技能名>/SKILL.md`，或在 Muse 对话框粘贴 `SKILL.md` 并让其记住该 Skill | `~/workspace/skills/` *（或 `~/workspace/custom-skills/`）* |

> 仅安装到当前仓库请去掉 `-g`；后续升级运行 `npx skills update -g`。

### 2）作为 Claude Code 插件安装

```text
/plugin marketplace add Jinhan-Han-Jeremy/ubiquitous-context-map
/plugin install living-documentation@pathcraft
```

### 3）网页端免 CLI 使用（ChatGPT · Claude.ai · Gemini · Meta Muse 网页/App）

依次上传或粘贴 `skills/bounded-contexts-zh-cn/SKILL.md` → `skills/ubiquitous-language-zh-cn/SKILL.md` → `skills/contexts-map-zh-cn/SKILL.md`，配合下方示例提示词发送即可输出可直接保存的完整 Markdown。

---

## 6. 实战提示词示例（可直接复制输入）

> **调用前缀说明**：
> - **Claude Code / Gemini CLI / Antigravity / Meta Muse**：以 `/技能名` 开头（如 `/bounded-contexts-zh-cn`）
> - **OpenAI Codex CLI**：以 `$技能名` 开头（如 `$bounded-contexts-zh-cn`）

### A. 标准三步全链路执行（已有事件风暴或详细 PRD 时）

**Step 1 —— 划分细粒度限界上下文与物理隔离规格（`bounded-contexts.md`）**
```text
/bounded-contexts-zh-cn
请基于下方的项目说明与事件风暴产出，依据枢纽事件、策略触发器、变更频率与外部依赖果断细分边界，
生成 terminology-manual/bounded-contexts.md。
（部署形态：基于本地单文件 SQLite 的模块化单体 / 或分布式微服务）

[在此粘贴项目说明与事件风暴内容]
```

**Step 2 —— 提炼各上下文 100% 独立的统一语言与 TDD 不变量（`ubiquitous_language.md`）**
```text
/ubiquitous-language-zh-cn
请读取刚刚生成的 terminology-manual/bounded-contexts.md 与上述事件风暴资料，
在每个上下文内部独立定义名词（聚合/实体/值对象/领域服务）、动词（Command/Domain Event）、
状态机（Enum）、专属必填属性与业务不变量，生成 terminology-manual/ubiquitous_language.md。
```

**Step 3 —— 输出完整上下文映射与防腐契约（`contexts-map.md`）**
```text
/contexts-map-zh-cn
请读取 terminology-manual/bounded-contexts.md 与 terminology-manual/ubiquitous_language.md，
为所有跨上下文连线标定上下游（U/D）方向、9 大 DDD 模式（OHS/PL、ACL 等）、容错补偿策略、
防越界红线及 Mermaid 架构图，生成 terminology-manual/contexts-map.md。
```

---

### B. 常见研发场景提示词

**场景 1 —— 只有初步业务想法，希望快速拿到带假设标注的架构初稿**
```text
/bounded-contexts-zh-cn
我们要做一个二手奢侈品寄卖、鉴定与分账平台：卖家寄送商品后由鉴定师验真评级，买家下单支付进入担保托管，
签收满 7 天后扣除佣金给卖家结算。前期小团队采用 PostgreSQL 模块化单体架构。
未明确的业务规则请先按最佳实践推进，并用（假设）标注后列入待确认议题表。
```

**场景 2 —— 扫描现有老项目代码库，梳理模块化拆分边界与坏味道命名**
```text
/bounded-contexts-zh-cn
请扫描当前仓库 src/ 下的领域代码与数据库 Schema，诊断高耦合痛点，
输出面向模块化单体拆分的 terminology-manual/bounded-contexts.md。
```
*（随后运行 `/ubiquitous-language-zh-cn`，即可自动把存量老类名/方法名列入 `应避免的糟糕命名 / 存量代码` 对照表。）*

**场景 3 —— 迭代新增功能后增量更新活文档**
```text
/bounded-contexts-zh-cn
请在保留现有 terminology-manual/ 文档共识的前提下，评估新增的“渠道分销返佣结算”功能：
判断应并入现有上下文还是独立为新限界上下文，增量更新 bounded-contexts.md，
并同步列出 ubiquitous_language.md 与 contexts-map.md 需要联动的修改项。
```

---

## 隐私与许可

本工具包仅包含纯 Markdown 指令（`SKILL.md`），不执行任何代码、不发起网络请求、不收集任何数据（详见 [PRIVACY.md](PRIVACY.md)）。  
[MIT](LICENSE) © 2026 Jinhan Han (pathcraft - Path Creator)
