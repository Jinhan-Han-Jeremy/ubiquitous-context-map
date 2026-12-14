# Changelog

All notable changes to this project are documented here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses [Semantic Versioning](https://semver.org/).

## [1.2.0] - 2026-12-15

### Added
- Dedicated 3-stage DDD Living Documentation pipeline across all 5 developer locales (`en`, `ko`, `zh-cn`, `zh-tw`, `ja`):
  - Stage 2: `bounded-contexts-{en,ko,zh-cn,zh-tw,ja}` → `terminology-manual/bounded-contexts.md` (aggressive separation via Event Storming triggers, 6-item specs, 1:1 package & DB schema isolation, stateless query filtering).
  - Stage 3: `ubiquitous-language-{en,ko,zh-cn,zh-tw,ja}` → `terminology-manual/ubiquitous_language.md` (100% context-isolated Aggregates, Entities, Value Objects, `Domain Service` types, state machines, and TDD invariants).
  - Stage 4: `contexts-map-{en,ko,zh-cn,zh-tw,ja}` → `terminology-manual/contexts-map.md` (9 DDD patterns, topology-matched MSA vs. modular monolith/local DB async & compensation rules, anti-cyclic-sync rule between `Core` contexts, Mermaid parser-safe `subgraph` / companion diagrams).
- Comprehensive usage guides in all 5 localized `README*.md` files covering when to use, artifact execution order, required project inputs, and copy-ready prompts.

## [1.1.0] - 2026-12-13

### Added
- Multilingual developer-idiomatic skills (`zh-cn`, `zh-tw`, `ja`) and combined `bounded-contexts-and-context-map-*` skills.

## [1.0.0] - 2026-12-03

### Added
- `ubiquitous-language-en` and `ubiquitous-language-ko` skills.
- Plugin manifest, marketplace manifest, MIT license, and privacy policy.
