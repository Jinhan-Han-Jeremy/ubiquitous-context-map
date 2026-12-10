# Living Documentation for Claude

[한국어 README](README.ko.md)

A Domain-Driven Design (DDD) Living Documentation plugin for Claude that helps teams progress cleanly from **Ubiquitous Language** to **Bounded Contexts** and **Context Mapping**, keeping documentation continuously aligned with the evolving codebase.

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

> Each `-en` and `-ko` pair follows the same workflow and quality standards; only the language differs.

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

**From the Claude plugin directory** (once listed): search for `living-documentation` and install it.

**From this repository** in Claude Code:

```text
/plugin marketplace add Jinhan-Han-Jeremy/living-documentation
/plugin install living-documentation@pathcraft
```

**For local testing** (from the repository root):

```bash
claude --plugin-dir .
claude plugin validate .
```

## Usage

### Step 1: Generate Ubiquitous Language, Domain Names & Aggregates
```text
Using the ubiquitous-language-en skill, build our living glossary, recommended domain names,
and aggregates from this project description and Event Storming output.
```

### Step 2: Generate Bounded Contexts & Context Map
```text
Using the bounded-contexts-and-context-map-en skill, read terminology-manual/ubiquitous_language.md
and the domain names to define our Bounded Contexts and As-Is / To-Be Context Map.
```

## Privacy

This plugin contains only instructions (Markdown). It runs no code, makes no network requests, and collects, stores, or transmits no data. See [PRIVACY.md](PRIVACY.md).

## License

[MIT](LICENSE) © 2026 Jinhan Han (pathcraft - Path Creator)
