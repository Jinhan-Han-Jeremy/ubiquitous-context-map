# Living Documentation (Ubiquitous Language & Context Map)

**English** | [한국어](README.ko.md) | [简体中文](README.zh-CN.md) | [繁體中文（台灣）](README.zh-TW.md) | [日本語](README.ja.md)

A Domain-Driven Design (DDD) Living Documentation skill package that helps teams progress cleanly from **Ubiquitous Language** to **Bounded Contexts** and **Context Mapping**, keeping documentation continuously aligned with the evolving codebase. Works across **Claude (Claude Code), GPT (Codex), Gemini (Gemini CLI & Antigravity), Meta Muse (Muse / Muse Code)**, and web chat assistants.

Domain experts, PMs, and developers share a single vocabulary for planning discussions, and then carry that exact vocabulary directly into domain boundaries and system architecture.

## Two-Step Workflow at a Glance

```text
[Step 1] Project description (+ Event Storming output recommended)
   │
   ▼  ubiquitous-language-en / ubiquitous-language-ko
   └─▶ terminology-manual/ubiquitous_language.md
       (Ubiquitous Language, recommended domain names, Aggregates, Domain Events, etc.)
   │
   ▼  bounded-contexts-and-context-map-en / bounded-contexts-and-context-map-ko
[Step 2] terminology-manual/bounded-contexts-and-context-map-en.md
       (Bounded Context boundaries, As-Is / To-Be Context Map, integration & translation rules)
```

## Skills

| Skill | Language | Input | Output |
|---|---|---|---|
| `ubiquitous-language-en` | English | Project description, PRD, or codebase *(including Event Storming output produces more precise results)* | `terminology-manual/ubiquitous_language.md` — Living Glossary, recommended domain names, Aggregates, Domain Events, and overloaded-term comparisons |
| `ubiquitous-language-ko` | Korean (한국어) | 프로젝트 설명, PRD, 코드베이스 *(이벤트 스토밍 포함 시 더 정교하게 생성)* | `terminology-manual/ubiquitous_language.md` — Korean version of the above |
| `bounded-contexts-and-context-map-en` | English | `ubiquitous_language.md` and finalized domain names (+ project context) | `terminology-manual/bounded-contexts-and-context-map-en.md` — Bounded Context specs, subdomain classification, and As-Is / To-Be Context Map across 9 DDD patterns |
| `bounded-contexts-and-context-map-ko` | Korean (한국어) | `ubiquitous_language.md` 및 도메인 이름 목록 (+ 프로젝트 설명) | `terminology-manual/bounded-contexts-and-context-map-ko.md` — Korean version of the above |
| `ubiquitous-language-zh-cn` / `bounded-contexts-and-context-map-zh-cn` | Simplified Chinese (简体中文) | Project description / Event Storming → `ubiquitous_language.md` | Mainland Chinese developer-idiomatic versions (`统一语言`, `限界上下文`, `防腐层`, etc.) |
| `ubiquitous-language-zh-tw` / `bounded-contexts-and-context-map-zh-tw` | Traditional Chinese (繁體中文·台灣) | Project description / Event Storming → `ubiquitous_language.md` | Taiwanese developer-idiomatic versions (`通用語言`, `值物件`, `共享核心`, `程式碼庫`, etc.) |
| `ubiquitous-language-ja` / `bounded-contexts-and-context-map-ja` | Japanese (日本語) | Project description / Event Storming → `ubiquitous_language.md` | Japanese developer-idiomatic versions (`ユビキタス言語`, `境界づけられたコンテキスト`, `腐敗防止層`, etc.) |

> All 5 language variants (`-en`, `-ko`, `-zh-cn`, `-zh-tw`, `-ja`) follow the same workflow and quality standards; only the language and regional engineering terminology differ.

## What Each Skill Produces

### 1. `ubiquitous-language` (Ubiquitous Language Generator)
Given a project description (and ideally Event Storming results for higher precision), generates and maintains **`terminology-manual/ubiquitous_language.md`**:
- **Living Glossary**: Shared business terms with clear definitions, actors, targets, preconditions, and examples.
- **Recommended Domain Names & Aggregates**: Code-ready naming proposals for domain concepts, Aggregates, methods, and past-tense Domain Events.
- **Overloaded Term Comparison**: Surfaces words that carry different meanings across contexts before they cause modeling bugs.
- **Open Questions & Changelog**: Flags inferred details as `(Assumption)` for team alignment and tracks terminology changes over time.

### 2. `bounded-contexts-and-context-map` (Bounded Contexts & Context Map Generator)
Takes the Ubiquitous Language and domain names produced in Step 1 to generate and maintain **`terminology-manual/bounded-contexts-and-context-map-en.md`**:
- **Bounded Context Discovery**: Establishes explicit boundaries using subdomain classification (`Core` / `Supporting` / `Generic`), semantic conflicts, write authority, and rate of change.
- **Context Specifications**: Documents each context's owned Aggregates, inbound/outbound events, and responsibility boundaries.
- **As-Is & To-Be Context Maps**: Classifies relationships across the 9 DDD Context Mapping patterns (`ACL`, `OHS/PL`, `Customer-Supplier`, `Shared Kernel`, `Conformist`, `Partnership`, `Separate Ways`, `Big Ball of Mud`) based on team power asymmetry, coordination cost, and core domain pollution risk — complete with Mermaid diagrams and integration rules.
- **Bidirectional Sync**: Proposes corresponding updates to `ubiquitous_language.md` whenever contexts are split, merged, or renamed.

## Installation

These skills follow the standard `SKILL.md` format and run across **Claude, GPT (Codex), Gemini (CLI & Antigravity), and Meta Muse**.

### 1. Install via `npx` (`skills` CLI — Claude, GPT/Codex, Gemini/Antigravity)

No separate npm package publish is required—`npx skills` installs directly from this GitHub repository.

**Install all 4 skills globally for Claude, GPT (Codex), and Gemini (CLI/Antigravity) at once:**

```bash
npx -y skills add Jinhan-Han-Jeremy/ubiquitous-context-map -g -a claude-code codex gemini-cli antigravity -s "*" --copy -y
```

**Install per agent:**

| Platform / Model | Install Method | Install Directory |
|---|---|---|
| **Claude** (Claude Code) | `npx -y skills add Jinhan-Han-Jeremy/ubiquitous-context-map -g -a claude-code -s "*" --copy -y` | `~/.claude/skills/` |
| **GPT** (OpenAI Codex CLI) | `npx -y skills add Jinhan-Han-Jeremy/ubiquitous-context-map -g -a codex -s "*" --copy -y` | `~/.codex/skills/` |
| **Gemini** (Gemini CLI & Antigravity) | `npx -y skills add Jinhan-Han-Jeremy/ubiquitous-context-map -g -a gemini-cli antigravity -s "*" --copy -y` | `~/.agents/skills/`, `~/.gemini/config/skills/` |
| **Meta Muse** (Muse / Muse Code) | Place `skills/<name>/SKILL.md` into your Muse workspace (`~/workspace/skills/<name>/SKILL.md`), or paste `SKILL.md` into Muse chat and ask it to save/remember the skill | `~/workspace/skills/` *(or `~/workspace/custom-skills/`)* |

**Install English skills only (or Korean skills only):**

```bash
# English only
npx -y skills add Jinhan-Han-Jeremy/ubiquitous-context-map -g -a claude-code codex gemini-cli antigravity -s ubiquitous-language-en bounded-contexts-and-context-map-en --copy -y

# Korean only
npx -y skills add Jinhan-Han-Jeremy/ubiquitous-context-map -g -a claude-code codex gemini-cli antigravity -s ubiquitous-language-ko bounded-contexts-and-context-map-ko --copy -y
```

> Omit `-g` to install only into the current project. Update later with `npx skills update -g`.

### 2. Install as a Claude Code Plugin

**From the Claude plugin directory** (once listed): search for `living-documentation` and install it.

**From this repository** in Claude Code:

```text
/plugin marketplace add Jinhan-Han-Jeremy/ubiquitous-context-map
/plugin install living-documentation@pathcraft
```

### 3. Use in Web Chat (ChatGPT, Claude.ai, Gemini Web, Meta Muse Web/App) Without CLI

Upload or attach the `SKILL.md` files to a **Custom GPT / Claude Project / Gemini Gem / Meta Muse chat** (in Muse, paste `SKILL.md` and tell it to remember the skill for future DDD tasks) along with your project description:
- Step 1: `skills/ubiquitous-language-en/SKILL.md` *(Korean: `ubiquitous-language-ko/SKILL.md`)*
- Step 2: `skills/bounded-contexts-and-context-map-en/SKILL.md` *(Korean: `bounded-contexts-and-context-map-ko/SKILL.md`)*

### 4. Local Testing (from a cloned repository)

```bash
git clone https://github.com/Jinhan-Han-Jeremy/ubiquitous-context-map.git
cd ubiquitous-context-map
claude --plugin-dir .
claude plugin validate .
```

## Usage

### How to Invoke by Platform

| Platform | Invocation |
|---|---|
| **Claude Code / Gemini CLI / Antigravity / Meta Muse** | Run `/ubiquitous-language-en` → `/bounded-contexts-and-context-map-en` (or prompt naturally by skill name) |
| **GPT (OpenAI Codex CLI)** | Run `$ubiquitous-language-en` → `$bounded-contexts-and-context-map-en` (or reference the skill name in your prompt) |
| **Web Chat (ChatGPT, Claude.ai, Gemini, Meta Muse)** | Attach/paste `SKILL.md` and send the Step 1 / Step 2 prompts with your project description *(outputs copy-ready Markdown when file tools are unavailable)* |

### Step 1: Generate Ubiquitous Language, Domain Names & Aggregates
```text
/ubiquitous-language-en
Build our living glossary, recommended domain names, and aggregates into
terminology-manual/ubiquitous_language.md from this project description and Event Storming output.
```

### Step 2: Generate Bounded Contexts & Context Map
```text
/bounded-contexts-and-context-map-en
Read terminology-manual/ubiquitous_language.md and the domain names to define
our Bounded Contexts and As-Is / To-Be Context Map.
```

## Privacy

This plugin contains only instructions (Markdown). It runs no code, makes no network requests, and collects, stores, or transmits no data. See [PRIVACY.md](PRIVACY.md).

## License

[MIT](LICENSE) © 2026 Jinhan Han (pathcraft - Path Creator)
