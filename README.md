# Living Documentation (Bounded Contexts · Ubiquitous Language · Context Map)

**English** | [한국어](README.ko.md) | [简体中文](README.zh-CN.md) | [繁體中文（台灣）](README.zh-TW.md) | [日本語](README.ja.md)

A 3-stage Domain-Driven Design (DDD) **Living Documentation** skill toolkit that guides teams and AI coding agents from **Bounded Context Discovery (`bounded-contexts`) → Context-Isolated Ubiquitous Language (`ubiquitous-language`) → Topology-Aware Context Mapping (`contexts-map`)**, keeping architecture specs and code identifiers continuously synchronized.

Works out of the box across **Claude (Claude Code), GPT (OpenAI Codex), Gemini (Gemini CLI & Antigravity), Meta Muse (Muse & Muse Code)**, and web chat assistants (ChatGPT, Claude.ai, Gemini Web).

---

## 1. When Should You Use These Skills?

Reach for this toolkit in four high-leverage engineering moments:

1. **Greenfield / MVP Kickoff (Right After Event Storming or PRD)**
   - Lock down **1:1 top-level package structures (`1 Context = 1 Package = 1 DB Schema`), class/method/`Enum` names, TDD domain invariants, and inter-module contracts** before writing a single line of application code.
2. **Before Dispatching Parallel Developers or Multi-Agent Coding Workflows**
   - Prevent merge conflicts, overlapping table writes, and semantic drift when multiple engineers or AI subagents implement features concurrently.
3. **Modularizing a Monolith or Breaking Up God Classes (`50-column User / Order`)**
   - Carve clean domain boundaries out of an existing codebase (`Big Ball of Mud`), introduce Anti-Corruption Layers (`ACL`), and map legacy identifiers to domain-aligned names.
4. **Eliminating PM–Domain–Engineering Translation Friction Over Time**
   - Evolve your architecture docs incrementally as new features and policies arrive—preserving agreed terms, logging rationale in a Living Changelog, and flagging reverse-sync updates across files.

---

## 2. In What Order Are Outputs Generated? (3-Stage Pipeline)

The pipeline enforces a strict causal order: **separate boundaries aggressively first (Step 1) → isolate each boundary's internal vocabulary 100% independently (Step 2) → wire up every inter-context edge with defensive contracts last (Step 3)**. All artifacts live under `terminology-manual/`.

```text
[Input] Project description / PRD / Existing codebase (★ Event Storming output yields highest precision)
   │
   ▼  Step 1. bounded-contexts-en (Pipeline Stage 2: Aggressive Boundary Separation)
   ├─▶ 📄 terminology-manual/bounded-contexts.md
   │   • Splits boundaries via Pivot Events (★), Policy triggers, rates of change, and external dependencies
   │   • 6-item specs: Subdomain tier, 1:1 package & DB schema ownership, Inbound/Outbound, Out of Scope
   │   • Filters stateless reads into Inbound Queries so fake query events never pollute downstream stages
   │
   ▼  Step 2. ubiquitous-language-en (Pipeline Stage 3: Per-Context Isolated Vocabulary)
   ├─▶ 📄 terminology-manual/ubiquitous_language.md
   │   • Automatically reads bounded-contexts.md to lock down 100% context-independent glossaries
   │   • Core nouns (Aggregate/Entity/VO/Domain Service + exclusive attributes) → prevents God Classes
   │   • Core verbs (Command / past-tense Domain Event), State Machines (Enum), and TDD Invariants
   │   • 4-category cross-context overloaded-term comparison table & Open Questions for PM review
   │
   ▼  Step 3. contexts-map-en (Pipeline Stage 4: Defensive Integration & Context Mapping)
   └─▶ 📄 terminology-manual/contexts-map.md
       • Automatically reads both upstream docs to map every Upstream/Downstream (U/D) edge across 9 DDD patterns
       • Topology-matched architecture: Distributed MSA (Broker·Outbox·DLQ·Saga) vs. Modular Monolith/Local DB (In-Process Bus·Local Outbox·Savepoint)
       • Breaks cyclic sync calls between Core contexts, bans cross-schema FKs/JOINs (Weak IDs/snapshots), and outputs parser-safe Mermaid diagrams
```

> **Shortcut Options**:
> - For lightweight features or early glossary alignment, you can run **`ubiquitous-language-en` standalone**.
> - Legacy 2-step all-in-one skills (`bounded-contexts-and-context-map-*`) remain included for teams wanting a single combined overview file.

---

## 3. What Project Information Is Expected?

Provide whatever artifacts you already have. **The skills never fabricate missing business rules**—they either ask **one consolidated batch of clarifying questions** or, if you say `"just proceed"`, tag inferences with `(Assumption)` and promote them to an **Open Questions** table.

| Input Tier | What to Provide | How the Skill Responds |
|---|---|---|
| **Highest Precision (Recommended)** | **Event Storming Output** (full domain event pool, pivot events `★`, automated policies `A → B`, rule clusters/Aggregates, state tables, open issues) | **Generates full draft immediately with zero extra questions**, migrating every `?`, `Unknown`, and `(Assumption)` into Open Questions |
| **Freeform Chat / PRD** | Share as much of these **5 essentials** as you know:<br>1. **Product Purpose & Core Flows**: Who faces what problem + 1–3 end-to-end scenarios<br>2. **Actors & Policy Owners**: User roles, operators, AI/automated actors, and team structure (multi-team vs. solo/small team)<br>3. **Key Lifecycle States & Rules**: Stages core objects pass through and non-negotiable invariants<br>4. **External Systems & Deployment Topology**: 3rd-party APIs/files/legacy systems + **Distributed MSA vs. Modular Monolith / Local Single DB**<br>5. **Pain Points & Confusing Words**: Terms that mean different things across workflows, release bottlenecks, or cascading failures | Extracts everything already answered and asks **only missing critical items in one batch** |
| **Existing Codebase** | Point to your repository or `src/` + DB schema directories | Scans packages, entities, tables, and API clients first, contrasting legacy anti-patterns directly in Section 7-2 |

---

## 4. Supported Languages (Idiomatic Regional Engineering Terminology)

Every locale is crafted using authentic DDD and software engineering terminology used by practitioners in that region—not literal machine translation.

| Locale | Step 1: Boundaries | Step 2: Isolated Language | Step 3: Context Map | Regional Developer Terminology Highlights |
|---|---|---|---|---|
| **English (`-en`)** | `bounded-contexts-en` | `ubiquitous-language-en` | `contexts-map-en` | `Bounded Context`, `Ubiquitous Language`, `Aggregate`, `Domain Service`, `ACL`, `OHS/PL`, `Invariants` |
| **한국어 (`-ko`)** | `bounded-contexts-ko` | `ubiquitous-language-ko` | `contexts-map-ko` | 바운디드 컨텍스트, 유비쿼터스 언어, 애그리거트, 도메인 서비스, 부패 방지 계층(`ACL`), 불변식 |
| **简体中文 (`-zh-cn`)** | `bounded-contexts-zh-cn` | `ubiquitous-language-zh-cn` | `contexts-map-zh-cn` | Mainland Chinese (`统一语言`, `限界上下文`, `聚合`, `值对象`, `枚举`, `防腐层`, `共享内核`, `代码库`, `单测`) |
| **繁體中文 (`-zh-tw`)** | `bounded-contexts-zh-tw` | `ubiquitous-language-zh-tw` | `contexts-map-zh-tw` | Taiwanese Engineering (`通用語言`, `限界上下文`, `值物件`, `列舉`, `防腐層`, `共享核心`, `程式碼庫`, `單元測試`) |
| **日本語 (`-ja`)** | `bounded-contexts-ja` | `ubiquitous-language-ja` | `contexts-map-ja` | Japanese Evans/Vernon (`ユビキタス言語`, `境界づけられたコンテキスト`, `集約`, `値オブジェクト`, `腐敗防止層`) |

---

## 5. Installation

### 1) Install via `npx` (`skills` CLI — Recommended)

```bash
# Install all languages globally across Claude Code, Codex, Gemini CLI, and Antigravity
npx -y skills add Jinhan-Han-Jeremy/ubiquitous-context-map -g -a claude-code codex gemini-cli antigravity -s "*" --copy -y

# Or install only the English 3-skill pipeline
npx -y skills add Jinhan-Han-Jeremy/ubiquitous-context-map -g -a claude-code codex gemini-cli antigravity -s bounded-contexts-en ubiquitous-language-en contexts-map-en --copy -y
```

| Platform / Agent | Install Command (English 3-Skill Example) | Target Directory |
|---|---|---|
| **Claude** (Claude Code) | `npx -y skills add Jinhan-Han-Jeremy/ubiquitous-context-map -g -a claude-code -s bounded-contexts-en ubiquitous-language-en contexts-map-en --copy -y` | `~/.claude/skills/` |
| **GPT** (OpenAI Codex CLI) | `npx -y skills add Jinhan-Han-Jeremy/ubiquitous-context-map -g -a codex -s bounded-contexts-en ubiquitous-language-en contexts-map-en --copy -y` | `~/.codex/skills/` |
| **Gemini** (Gemini CLI & Antigravity) | `npx -y skills add Jinhan-Han-Jeremy/ubiquitous-context-map -g -a gemini-cli antigravity -s bounded-contexts-en ubiquitous-language-en contexts-map-en --copy -y` | `~/.agents/skills/`, `~/.gemini/config/skills/` |
| **Meta Muse** (Muse / Muse Code) | Copy `skills/<name>/SKILL.md` into `~/workspace/skills/<name>/SKILL.md`, or paste `SKILL.md` into Muse chat and ask it to remember the skill | `~/workspace/skills/` *(or `~/workspace/custom-skills/`)* |

> Omit `-g` for project-local installation. Run `npx skills update -g` anytime to update.

### 2) Install as a Claude Code Plugin

```text
/plugin marketplace add Jinhan-Han-Jeremy/ubiquitous-context-map
/plugin install living-documentation@pathcraft
```

### 3) Use in Web Chat (ChatGPT · Claude.ai · Gemini Web · Meta Muse Web/App)

Attach or paste `skills/bounded-contexts-en/SKILL.md` → `skills/ubiquitous-language-en/SKILL.md` → `skills/contexts-map-en/SKILL.md` into a Custom GPT, Claude Project, Gemini Gem, or chat thread alongside the example prompts below.

---

## 6. Copy-Paste Example Prompts

> **Invocation Prefix by Agent**:
> - **Claude Code / Gemini CLI / Antigravity / Meta Muse**: `/skill-name` (e.g., `/bounded-contexts-en`)
> - **OpenAI Codex CLI**: `$skill-name` (e.g., `$bounded-contexts-en`)

### A. Standard 3-Stage Pipeline (With Event Storming or Detailed PRD)

**Step 1 — Discover Bounded Contexts & 1:1 Physical Isolation (`bounded-contexts.md`)**
```text
/bounded-contexts-en
Based on the project description and Event Storming output below, aggressively separate our
Bounded Contexts using pivot events, policy triggers, rates of change, and external dependencies,
and generate terminology-manual/bounded-contexts.md.
(Deployment topology: modular monolith on PostgreSQL / or distributed microservices)

[Paste project description & Event Storming output here]
```

**Step 2 — Lock Down Context-Isolated Ubiquitous Language & TDD Invariants (`ubiquitous_language.md`)**
```text
/ubiquitous-language-en
Read terminology-manual/bounded-contexts.md and our Event Storming spec, and define each Context's
nouns (Aggregate/Entity/VO/Domain Service), verbs (Command/Domain Event), state machines (Enum),
exclusive attributes, and TDD invariants independently in terminology-manual/ubiquitous_language.md.
```

**Step 3 — Generate Context Map & Defensive Integration Contracts (`contexts-map.md`)**
```text
/contexts-map-en
Read terminology-manual/bounded-contexts.md and terminology-manual/ubiquitous_language.md to map
every Upstream/Downstream edge, 9 DDD patterns (OHS/PL, ACL, etc.), topology-matched resilience rules,
boundary guardrails, and Mermaid diagrams into terminology-manual/contexts-map.md.
```

---

### B. Scenario-Specific Prompts

**Scenario 1 — Early Product Idea (Fast Draft with Explicit Assumptions)**
```text
/bounded-contexts-en
We are building a B2B equipment rental & maintenance marketplace: owners list heavy machinery,
contractors book rentals with security deposits, inspectors log pre/post-rental damage checks,
and automated payouts settle 3 days after return. Solo team modular monolith on Postgres.
Just proceed and flag any unconfirmed policies as (Assumption) under Open Questions.
```

**Scenario 2 — Refactoring an Existing Tangled Monolith**
```text
/bounded-contexts-en
Scan our domain modules under src/ and our database schema, diagnose coupling bottlenecks,
and generate terminology-manual/bounded-contexts.md for a clean modular monolith split.
```
*(Follow with `/ubiquitous-language-en` to map legacy class/method anti-patterns directly to clean domain identifiers.)*

**Scenario 3 — Incremental Update When Adding a New Feature**
```text
/bounded-contexts-en
Keep our existing terminology-manual/ specs intact and evaluate a new "Partner Referral Commission & Payout"
feature. Decide whether it belongs in an existing Context or a new Bounded Context, update bounded-contexts.md,
and list the sync updates needed for ubiquitous_language.md and contexts-map.md.
```

---

## Privacy & License

This package contains pure Markdown instructions (`SKILL.md`) only. It executes no code, makes no network requests, and collects no user data. See [PRIVACY.md](PRIVACY.md).

[MIT](LICENSE) © 2026 Jinhan Han (pathcraft - Path Creator)
