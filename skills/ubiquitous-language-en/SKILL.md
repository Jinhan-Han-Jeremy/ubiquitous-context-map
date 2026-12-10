---
name: ubiquitous-language-en
description: "Use when creating or updating terminology-manual/ubiquitous_language.md from project descriptions, Event Storming outputs, PRDs, or existing codebases so domain experts, PMs, and developers share one precise DDD Ubiquitous Language for planning and code naming. Use for English requests; for Korean requests use the ubiquitous-language-ko skill."
license: MIT
metadata:
  author: "Jinhan Han (pathcraft - Path Creator)"
  version: "1.1.0"
  language: "en"
---

# Ubiquitous Language Generator (`terminology-manual/ubiquitous_language.md`)

## Purpose & Core Principles
Extract business concepts, behaviors, and lifecycles from the user's project description, specs, Event Storming output, or codebase, resolve ambiguity, and generate or update **`terminology-manual/ubiquitous_language.md`** so **domain experts, PMs, and developers** can align on planning and code naming without mental translation.

### Operating Principles
- **Default Output Path**: Save to `terminology-manual/ubiquitous_language.md` at the repository root unless the user specifies another path. (If file-writing tools are unavailable, output the complete copy-ready Markdown.)
- **Create vs. Update Mode (Living Documentation)**: Create the file if it does not exist. If it already exists, preserve agreed terms, apply additions/revisions, and log the change rationale and impact in **Section 8 (Changelog)**.
- **Single Verification Criterion**: Domain experts and PMs must be able to read the document and code identifiers (classes, methods, events) and immediately recognize the business concepts.
- **No Arbitrary Naming or Fabrication**: Never invent unconfirmed rules. Prefix inferred items with `(Assumption)` and promote them to **Section 6 (Open Questions)**. If a table genuinely has no entries (e.g., no overloaded terms), write `Verified — None` instead of fabricating rows.
- **Audience Separation**: Keep **Part A** in plain business language so PMs and domain experts can make decisions directly; isolate code identifiers and refactoring mappings in **Part B**.
- **No Example Leakage**: Examples in this skill (such as insurance claims) illustrate notation only. Never copy example terms into the output; use **only** concepts from the input project.
- **Empty Cell Convention**: When a table cell has no applicable or relevant information, write `-` instead of leaving it blank.

### Why Alignment Matters (The Cost of Translation)
The same word means different things across roles. To a developer, `"client"` is a controllable HTTP/RPC object; to a domain expert or PM, it is a paying customer. Leaving this gap unresolved forces constant mental translation and creates structural bugs that tests cannot catch.

**Translation Cost Examples:**
| Poor Code Name | Domain-Aligned Name | Domain Expert Reaction | Resulting Risk |
|---|---|---|---|
| `UserEntity` | `Policyholder` | "User? We don't have users, we have policyholders" | Models a concept the business does not recognize; edge cases are missed |
| `processData()` | `adjudicateClaim()` | "Process what? Which business operation?" | Core business rules are buried in implementation; impossible to validate |
| `status = 3` | `ClaimStatus.APPROVED` | "What does 3 mean?" | Magic numbers hide meaningful domain states |
| `ServiceManager` | `ClaimAdjudicator` | "Manager of what?" | Catch-all class accumulates unrelated responsibilities (God class) |

---

## Step 1. Identify Input Type & Gather Context
Determine the input format first to avoid unnecessary back-and-forth.

- **A. Freeform Description (Chat)**: Check the description against the 5-item intake checklist below. Fill in what is already answered and ask **only the missing critical items in one batch**. If the user says `"just go ahead"`, infer carefully, prefix with `(Assumption)`, and add each assumption to **Section 6 (Open Questions)**.
- **B. Structured Document (Event Storming, PRD, Spec)**: Generate the draft immediately without extra questions. Migrate every `(Assumption)`, `Unknown`, `?`, and open issue into **Section 6 (Open Questions)**. If domain directory paths exist, link them in Part B's Context column.
- **C. Existing Codebase**: Scan domain models, enums, services, and schemas first. Capture mismatched legacy identifiers in **Section 7** under `Names to Avoid / Legacy Code`.

### Intake Checklist (For Freeform Input)
1. **Product Definition**: Who faces what problem, and how does this system solve it? (Include value exchange / revenue model.)
2. **Actors & Roles**: Which user types, internal roles, or automated actors interact with the system?
3. **Core Workflows**: What are the 1–3 primary end-to-end scenarios from start to finish?
4. **Key States & Transitions**: What lifecycle stages do core objects pass through, and what triggers each transition?
5. **Confusing or Overloaded Terms**: Which words do people use inconsistently or with different meanings across areas?

---

## Step 2. Extract Domain Language & Run the 4 Conflict Checks
Walk through the scenarios end to end (Model Exploration Whirlpool) to extract terms and expose gaps.

### 4 Extraction Targets
- **Concepts (Nouns)**: Core domain entities, roles, and value objects
- **Operations (Verbs)**: Business commands and actions performed by actors on targets
- **States**: Lifecycle stages along with entry/exit conditions
- **Domain Events (Past Tense)**: Significant business facts that occurred

### Participant Activity Archetypes
When filling `(Activity Type)` in the templates, select one or more archetypes from the table below.  
Format example: `(Backer)` or `(Maker, Connector)`

| Archetype | Core Activity | Related Concepts |
|---|---|---|
| `Backer` | Provides owned assets (capital, space, rights) for others to use | Assets · Resources · Ownership · Risk-bearing · Credit · Leverage |
| `Maker` | Invests materials, time, or skill to create or transform value (products, services, work) | Value creation · Production · Transformation · Execution · Craft |
| `Connector` | Matches two sides that need each other | Brokerage · Matching · Networking · Distribution · Transaction-cost reduction |
| `Consumer` | Exchanges money, time, or attention to receive a product, service, or experience | Demand · Consumption · Utility · Selection · Willingness to pay |
| `Watcher` | Collects, measures, and records facts to create visibility for others | Information · Observation · Measurement · Logging · Visibility |
| `Judge` | Evaluates information to assign quality, rank, grade, or pass/fail verdicts | Assessment · Rating · Trust · Signaling · Certification · Authority |
| `Guard` | Defines or enforces boundaries of what is allowed, with authority to permit or block | Permissions · Rules · Order · Control · Enforcement · Governance |

### 4 Language Conflict Checks (Record Immediately)
1. **Synonym Check**: Are multiple words used for the same concept? → Standardize on one term and list the rest in **Section 4 (Forbidden Synonyms)**.
2. **Overloaded Term Check (2-Pass Cross-Context Scan)**: Identify words that carry different meanings, attributes, or rules across Bounded Contexts and document them in **Section 5**:
   - **Pass 1 — 4-Category Candidate Scan**: From Section 2 and the input scenarios, pull **2–20 candidate words** that appear across 2 or more contexts across these 4 categories:
     1. **Core Subject Nouns**: Entities whose role or fields change across write model, read view, billing, or backup *(e.g., Task, Board, Customer, Product)*
     2. **Shared Abstract Nouns**: Terms referring to different concrete things per context *(e.g., Status, Connection, Reference, Position, Event, History)*
     3. **Action Verbs**: Operations whose severity or side effects differ *(e.g., Validate, Cancel, Delete, Restore, Approve)*
     4. **Boundary / Timing Terms**: Moments that differ between operational flow and reporting/settlement *(e.g., Start, Complete, Restart, Cutoff)*
   - **Pass 2 — Material Difference Filter**: Keep **only** candidates that are genuinely defined differently by **2 or more distinct contexts**. Drop candidates that do not meet this bar (no fabricated rows).
3. **Boundary & Transition Check**: Are preconditions for moving between concepts or states explicit? → Record ambiguities in **Section 6 (Open Questions)**.
4. **Vague Verb Check**: Replace generic words (`process`, `manage`, `handle`, `data`, `update status`) with precise domain operations anchored by **Actor / Target / Precondition**.

### Scope Guardrails
- **Core Glossary (Section 2)**: Target **10–25** core domain terms proportional to project size. Exclude UI chrome (buttons, modals) and technical terms (`Repository`, `Service`, `Controller`, `DTO`, table names, API endpoints).
- **Lifecycle & States (Section 3)**: Focus on **at most 3 core concepts** that have **3 or more states**. Absorb simple 2-state flags (`ON`/`OFF`, `Active`/`Deleted`) into Section 2 definitions.

---

## Step 3. Code Naming & Refactoring Rules (Part B Reference)
Project the agreed business vocabulary directly onto classes, methods, and events.

### 3 Code Naming Rules
- **Classes / Types (Domain Concepts)**: Singular nouns the business recognizes.
  - Use: `LoanApplication`, `CreditDecision`, `PaymentSchedule`
  - Avoid: `ApplicationDTO`, `PaymentService`, `DataProcessor`, `BaseEntityAbstractFactory`
- **Methods (Domain Operations)**: Read like sentences a domain expert would say, without hiding rules behind generic verbs.
  - Use: `policy.renew(effectiveDate)`, `claim.submitForAdjudication()`, `account.debit(amount)`
  - Avoid: `policy.update(data)`, `claim.process()`, `account.calculate()`, `order.setStatus(3)`
- **Events (Past-Tense Domain Facts)**: Describe business occurrences, not storage mutations.
  - Use: `PolicyIssued`, `ClaimDenied`, `PaymentOverdue`
  - Avoid: `PolicyUpdated`, `ClaimProcessed`, `DataChanged`, `RecordModified`

### Detecting Design Flaws Through Naming
- If a helper is needed (`OrderProcessorHelper`), move the behavior into the owning concept (`Order`) or extract a proper domain concept.
- If a class name is vague (`MiscService`, `DataValidator`), split it until each piece enforces a clear domain rule (e.g., `CreditApplicationValidator`, `AddressVerifier`).
- If one name hides diverging behaviors by state or context, split the type or context (e.g., `PendingOrder` vs. `ConfirmedOrder`).

### Evolution Triggers & 6-Step Refactoring Scope
Update the glossary and code together whenever these signals appear:
- **Triggers**: (1) Awkward explanations, (2) Type-switching workarounds (`if x.type == ...`), (3) Domain expert corrections, (4) New domain distinctions (e.g., cancel vs. void).
- **Synchronized 6-Step Refactoring**: (1) `terminology-manual/ubiquitous_language.md` → (2) Domain classes → (3) Repositories → (4) Domain events → (5) DB tables/columns (via migration) → (6) API routes/schemas (versioned).

---

## Step 4. Generate `terminology-manual/ubiquitous_language.md` (Output Template)
Follow the exact structure and placeholders below. If a table has no genuine entries, write `Verified — None`.

````markdown
# <Project Name> Ubiquitous Language

> Last Updated: <YYYY-MM-DD> | Purpose: Single source of truth for domain experts, PMs, and developers across planning and code naming  
> Input Source: <Summary of input>

---

## Part A. Shared Business & Planning Language (Domain Experts · PMs · Developers)

### 1. Product Summary & Bounded Contexts
- **Product Definition**: <One sentence: who has what problem and how this system solves it>

| Bounded Context | Core Responsibility | Key Roles (Activity Type) | Core Concepts |
|---|---|---|---|
| <Context Name> | <Scope of responsibility> | <Role (Archetype)> | <Representative domain terms> |

### 2. Core Domain Glossary (Living Glossary)
| Term | Definition | Actor (Activity Type) | Target / Recipient | Precondition / Trigger | Context | Example |
|---|---|---|---|---|---|---|
| <Term> | <Clear business definition> | <Actor (Archetype)> | <Target object or role> | <When/why this term applies> | <Owning Context> | "<Concrete business sentence>" |

### 3. Core Lifecycles & States
> Cover at most 3 core concepts with 3+ states

| Concept | State | Meaning | Entry Condition | Allowed Next Actions | Forbidden Actions / Constraints |
|---|---|---|---|---|---|
| <Concept> | <State Name> | <Business meaning> | <Trigger condition> | <Permitted actions> | <Blocked actions / invariants> |

### 4. Confusing Terms & Forbidden Synonyms
| Standard Term (Use) | Forbidden Synonyms (Do Not Use) | Distinction & Rationale |
|---|---|---|
| <Standard Term> | <Banned aliases> | <Why they differ or must be unified> |

### 5. Overloaded Terms Across Contexts (Same Word, Different Meanings)
> Declare **2–5 context perspectives** based on the project, include only terms passing the **Step 2 4-Category Scan** (defined differently by 2+ contexts), and expand columns dynamically as `<Context>: Meaning`. Mark non-applicable cells with `-`. (If only 1 context exists or no conflicts exist, write `Verified — None`.)
> - **Context Perspectives (2–5)**: `<Context 1>`, `<Context 2>` *(up to `<Context 5>`)*

| Term | <Context 1>: Meaning | <Context 2>: Meaning | ... (up to <Context 5>: Meaning) | Planning & Integration Notes |
|---|---|---|---|---|
| <Overloaded Term> | <Meaning in Context 1 or `-`> | <Meaning in Context 2 or `-`> | <Meaning or `-`> | <UI / Spec / API disambiguation rule> |

### 6. Open Questions for Planning Review
| Priority | Term / Area | Ambiguity or Conflict | Decision Owner | Confirmation Question |
|---|---|---|---|---|
| <[High]/[Medium]/[Low]> | <Term or Context> | <Summary including `(Assumption)` items> | <PM / Domain Lead / Tech Lead> | <Concise yes/no or multiple-choice question> |

---

## Part B. Engineering & Code Mapping Guide (Developers)

### 7. Domain Code Identifier Mapping
> Record every cross-context Domain Event without omission and keep event names 100% identical to the Outbound Events in the Context Map document.

| Standard Term | Context (Optional: Directory Path) | Class / Type (Concept) | Key Methods (Operations) | Domain Events (Past-Tense Facts) | Names to Avoid / Legacy Code |
|---|---|---|---|---|---|
| <Term> | <Context (`path`)> | `<PascalCase>` | `<camelCase()>` | `<PastTenseEvent>` | `<Banned or legacy names>` |

### 8. Terminology Changelog
| Date | Previous Term | New Term | Rationale | Code · DB · API Impact |
|---|---|---|---|---|
| <YYYY-MM-DD> | <(Initial draft) or old term> | <New term> | <Reason for change> | <Affected artifacts> |
````

---

## Step 5. Pre-Output Self-Check
Verify every item before saving or outputting `terminology-manual/ubiquitous_language.md`:

- [ ] **Output Path**: Saved to `terminology-manual/ubiquitous_language.md` unless another path was requested.
- [ ] **No Fabrication**: Unconfirmed items are marked `(Assumption)` and listed in **Section 6 (Open Questions)**; empty sections use `Verified — None`.
- [ ] **No Example Leakage**: None of the skill's insurance examples (`Policyholder`, `Adjudication`, etc.) leaked into the output.
- [ ] **Table Completeness & Archetypes**: All 7 glossary columns and `(Activity Type)` annotations follow the rules, with `-` used for non-applicable cells.
- [ ] **4-Category Overloaded Term Scan**: Scanned 2–20 candidates across core nouns, abstract nouns, verbs, and timing terms, retaining only words defined differently by 2+ contexts.
- [ ] **No Technical Jargon in Part A**: Part A contains no technical implementation terms (`Repository`, `Service`, `Controller`, `DTO`, DB table names, API endpoints).
- [ ] **Audience Separation**: PMs and domain experts can run planning discussions using Part A (Sections 1–6) alone.
- [ ] **4 Naming Anti-Patterns Avoided**: Part B contains no (1) internal jargon, (2) cryptic abbreviations (`CustAcctMgr`), (3) mixed synonyms within one context, or (4) persistence suffixes (`Record`, `Row`, `Table`) and vague verbs (`Manager`, `Processor`, `update()`, `process()`).
