# Living Documentation (Bounded Contexts · Ubiquitous Language · Context Map)

[English](README.md) | **한국어** | [简体中文](README.zh-CN.md) | [繁體中文（台灣）](README.zh-TW.md) | [日本語](README.ja.md)

도메인 주도 설계(DDD)의 **바운디드 컨텍스트 식별(`bounded-contexts`) → 컨텍스트별 독립 유비쿼터스 언어 정제(`ubiquitous-language`) → 격리·계약 컨텍스트 맵 작성(`contexts-map`)**을 단계별로 연결해 생성하고, 코드베이스 진화에 맞춰 지속적으로 갱신하는 **살아 있는 문서(Living Documentation) 스킬 패키지**입니다.

**Claude (Claude Code), GPT (Codex), Gemini (Gemini CLI · Antigravity), Meta Muse (Muse · Muse Code)** 및 각종 웹 채팅(ChatGPT, Claude.ai, Gemini 웹)에서 모두 동일하게 동작합니다.

---

## 1. 언제 이 스킬들을 사용하나요? (When to Use)

다음 4가지 순간에 가장 강력한 효과를 발휘합니다.

1. **신규 프로젝트 / MVP 구현 착수 직전 (이벤트 스토밍 · PRD 완성 직후)**
   - 코드를 한 줄 작성하기 전에 **패키지 디렉터리 구조(`1 Context = 1 최상위 패키지 = 1 독립 DB 스키마`), 클래스·메서드·`Enum` 명칭, TDD 단위 테스트 불변식, 모듈 간 이벤트 계약**을 한 번에 확정할 때 사용합니다.
2. **여러 개발자 또는 다수의 AI 코딩 에이전트를 병렬 투입할 때**
   - 여러 에이전트(서브에이전트/워크트리)가 동시에 코딩해도 파일 수정 충돌, 테이블 쓰기(Write) 권한 겹침, 용어 혼선이 발생하지 않도록 물리적·논리적 경계를 먼저 그을 때 사용합니다.
3. **거대 모놀리스 / 만능 클래스(`User`, `Order`에 컬럼 50개)를 리팩토링·분리할 때**
   - 얽혀 있는 레거시 코드베이스(`Big Ball of Mud`)에서 도메인 경계를 발라내고, 부패 방지 계층(`ACL`)과 비동기 이벤트 경계를 안전하게 도입할 때 사용합니다.
4. **기획(PM) · 도메인 전문가 · 개발자 사이의 용어 오해를 없애고 문서를 계속 살려 둘 때**
   - 새 기능이나 정책이 추가될 때마다 기존 문서를 덮어쓰지 않고 **변경 이력(Living Changelog)과 역방향 동기화 제안**으로 기획서와 코드의 정합성을 유지할 때 사용합니다.

---

## 2. 어떤 순서로 결과물들이 출력되나요? (Pipeline & Output Order)

전체 파이프라인은 **경계를 먼저 과감히 분리한 뒤(Step 1) → 각 경계 내부 언어를 오염 없이 독립 고정하고(Step 2) → 마지막에 경계 간 연결선과 방어 계약을 촘촘히 배치(Step 3)**하는 인과 순서로 동작합니다. 모든 산출물은 프로젝트 루트의 `terminology-manual/` 아래에 저장됩니다.

```text
[사전 입력] 프로젝트 설명 / PRD / 기존 코드베이스 (★ 이벤트 스토밍 결과 포함 시 최고 정밀도)
   │
   ▼  Step 1. bounded-contexts-ko (파이프라인 2단계: 공격적 경계 분리)
   ├─▶ 📄 terminology-manual/bounded-contexts.md
   │   • 피벗 이벤트(★)·자동 정책·변경 주기·외부 의존성 기준 Bounded Context 세분화
   │   • 6항목 상세 명세 (서브도메인 등급, 1:1 패키지·DB 스키마 소유권, Inbound/Outbound, 제외 범위)
   │   • 무상태 단순 조회는 Inbound Query로 분리해 가짜 도메인 이벤트 오염 원천 차단
   │
   ▼  Step 2. ubiquitous-language-ko (파이프라인 3단계: 컨텍스트별 독립 언어 고정)
   ├─▶ 📄 terminology-manual/ubiquitous_language.md
   │   • bounded-contexts.md를 자동 조회해 컨텍스트별 100% 독립 용어집 구축
   │   • 핵심 명사(Aggregate/Entity/VO/Domain Service + 전용 필수 속성) → God Class 방지
   │   • 핵심 동사(Command/과거형 Domain Event), 상태 머신(Enum·역전 금지), 불변식(TDD 테스트 직결)
   │   • 4대 범주 교차 스캔 기반 컨텍스트별 동음이의어 비교표 및 미확정 기획 안건(Open Questions)
   │
   ▼  Step 3. contexts-map-ko (파이프라인 4단계: 격리·계약 패턴 전면 배치)
   └─▶ 📄 terminology-manual/contexts-map.md
       • 위 두 문서를 자동 조회해 모든 연결선(Edge)의 상하류(U/D) 방향 및 9가지 DDD 패턴 배치
       • 배포 토폴로지 맞춤 처방: 분산 MSA(Broker·Outbox·DLQ·Saga) vs 로컬/모놀리스(In-Process Bus·로컬 Outbox·Savepoint)
       • 두 Core 간 상호 동기 순환 호출 차단, 물리 FK 금지(Weak ID/스냅샷), 직접 SQL JOIN·import 금지 가드레일
       • 파싱 오류 없는 Mermaid 아키텍처 다이어그램 (As-Is / To-Be + 횡단 백업 보조 맵 분리)
```

> **빠른 단축 경로 안내**:
> - 소규모 기능이나 초기 아이디어 정리만 필요하면 **`ubiquitous-language-ko`만 단독 실행**해도 됩니다.
> - 바운디드 컨텍스트와 컨텍스트 맵을 문서 1장으로 빠르게 요약하고 싶을 때를 위해 하위 호환용 통합 스킬(`bounded-contexts-and-context-map-*`)도 함께 포함되어 있습니다.

---

## 3. 어떤 프로젝트 내용들을 요구하나요? (Required Project Inputs)

가지고 있는 자료 수준에 맞춰 넣으면 됩니다. **부족한 정보가 있어도 억지로 지어내지 않고**, 핵심 누락 항목만 **한 번에 모아서 질문**하거나 `"알아서 진행해 줘"`라고 하면 `(가정)` 표시와 함께 **미확정 논의 안건(Open Questions)** 표로 깔끔하게 분리해 줍니다.

| 입력 수준 | 넣어 주면 좋은 프로젝트 내용 | 스킬 동작 방식 |
|---|---|---|
| **최고 정밀도 입력 (가장 추천)** | **이벤트 스토밍(Event Storming) 산출물** (전체 도메인 이벤트 목록, 피벗 이벤트 `★`, 자동 정책 `A → B`, 규칙 묶음/Aggregate, 상태값, 미해결 이슈 표) | **추가 질문 없이 즉시 초안 생성** + 문서 내 `?`·`모름`·`(가정)` 항목을 미확정 안건 표로 100% 자동 이관 |
| **자유 설명 / 기획서(PRD) 입력** | 아래 **5가지 핵심 요소**를 아는 만큼 서술:<br>1. **서비스 정의 및 핵심 흐름**: 누구의 어떤 문제를 푸는지 + 대표 시나리오 1~3개<br>2. **참여 역할 및 결정권자**: 사용자, 운영자, 자동 규칙/AI 에이전트, 팀 구성(다수 팀 vs 1인/소규모 팀)<br>3. **주요 상태 변화와 규칙**: 핵심 대상이 거치는 단계와 절대 깨지면 안 되는 규칙<br>4. **외부 연동·레거시 및 배포 형태**: 외부 API/파일/레거시 유무 + **분산 MSA vs 모듈러 모놀리스/로컬 단일 DB** 여부<br>5. **현재 고통 지점 / 혼동 용어**: 영역마다 뜻이 다른 단어, 배포 병목, 장애 전파 지점 | 이미 적힌 내용은 자동 추출하고, **비어 있는 핵심 항목만 1회 묶음 질문** 후 생성 |
| **기존 코드베이스 입력** | 로컬 저장소(또는 주요 도메인 폴더·DB 스키마) 지정 | 패키지·엔티티·테이블·API 클라이언트를 먼저 스캔해 레거시 나쁜 네이밍과 결합 병목까지 대조 표에 반영 |

---

## 4. 지원 언어 및 포함된 스킬 목록 (5개 국어 현지 개발자 용어 최적화)

단순 기계 번역이 아니라 **각 국가 개발 현장에서 실제로 쓰는 DDD·소프트웨어 공학 표준 용어**로 작성되어 있습니다.

| 언어 | Step 1: 경계 식별 | Step 2: 독립 언어 정제 | Step 3: 컨텍스트 맵 | 현지 개발자 표준 용어 특징 |
|---|---|---|---|---|
| **한국어 (`-ko`)** | `bounded-contexts-ko` | `ubiquitous-language-ko` | `contexts-map-ko` | 바운디드 컨텍스트, 유비쿼터스 언어, 애그리거트, 도메인 서비스, 부패 방지 계층(`ACL`), 불변식 |
| **English (`-en`)** | `bounded-contexts-en` | `ubiquitous-language-en` | `contexts-map-en` | `Bounded Context`, `Ubiquitous Language`, `Aggregate`, `Domain Service`, `ACL`, `OHS/PL`, `Invariants` |
| **简体中文 (`-zh-cn`)** | `bounded-contexts-zh-cn` | `ubiquitous-language-zh-cn` | `contexts-map-zh-cn` | 중국 본토 표준 (`统一语言`, `限界上下文`, `聚合`, `值对象`, `枚举`, `防腐层`, `共享内核`, `代码库`, `单测`) |
| **繁體中文 (`-zh-tw`)** | `bounded-contexts-zh-tw` | `ubiquitous-language-zh-tw` | `contexts-map-zh-tw` | 대만 엔지니어 표준 (`通用語言`, `限界上下文`, `值物件`, `列舉`, `防腐層`, `共享核心`, `程式碼庫`, `單元測試`) |
| **日本語 (`-ja`)** | `bounded-contexts-ja` | `ubiquitous-language-ja` | `contexts-map-ja` | 일본 에반스/버논 번역 표준 (`ユビキタス言語`, `境界づけられたコンテキスト`, `集約`, `値オブジェクト`, `腐敗防止層`) |

---

## 5. 설치 방법 (Installation)

표준 `SKILL.md` 형식으로 작성되어 **Claude, GPT(Codex), Gemini(CLI · Antigravity), Meta Muse** 어디서나 바로 설치됩니다.

### 1) `npx` (`skills` CLI)로 한 번에 설치 (가장 추천)

```bash
# 전체 언어 스킬 글로벌 설치 (Claude Code + Codex + Gemini CLI + Antigravity)
npx -y skills add Jinhan-Han-Jeremy/ubiquitous-context-map -g -a claude-code codex gemini-cli antigravity -s "*" --copy -y
```

**한국어 3단계 파이프라인만 선택 설치:**

```bash
npx -y skills add Jinhan-Han-Jeremy/ubiquitous-context-map -g -a claude-code codex gemini-cli antigravity -s bounded-contexts-ko ubiquitous-language-ko contexts-map-ko --copy -y
```

**플랫폼별 설치 경로 요약:**

| 플랫폼 / 모델 | 설치 명령어 (한국어 3종 예시) | 설치 경로 |
|---|---|---|
| **Claude** (Claude Code) | `npx -y skills add Jinhan-Han-Jeremy/ubiquitous-context-map -g -a claude-code -s bounded-contexts-ko ubiquitous-language-ko contexts-map-ko --copy -y` | `~/.claude/skills/` |
| **GPT** (OpenAI Codex CLI) | `npx -y skills add Jinhan-Han-Jeremy/ubiquitous-context-map -g -a codex -s bounded-contexts-ko ubiquitous-language-ko contexts-map-ko --copy -y` | `~/.codex/skills/` |
| **Gemini** (Gemini CLI · Antigravity) | `npx -y skills add Jinhan-Han-Jeremy/ubiquitous-context-map -g -a gemini-cli antigravity -s bounded-contexts-ko ubiquitous-language-ko contexts-map-ko --copy -y` | `~/.agents/skills/`, `~/.gemini/config/skills/` |
| **Meta Muse** (Muse · Muse Code) | `skills/<스킬명>/SKILL.md`를 Muse 워크스페이스(`~/workspace/skills/<스킬명>/SKILL.md`)에 복사하거나, Muse 채팅에 붙여 넣고 *"이 DDD 스킬을 기억해 줘"*라고 지시 | `~/workspace/skills/` *(또는 `~/workspace/custom-skills/`)* |

> 현재 프로젝트에만 설치하려면 `-g`를 빼고 실행하세요. 추후 업데이트는 `npx skills update -g`로 진행합니다.

### 2) Claude Code 플러그인으로 설치

```text
/plugin marketplace add Jinhan-Han-Jeremy/ubiquitous-context-map
/plugin install living-documentation@pathcraft
```

### 3) 웹 채팅 (ChatGPT · Claude.ai · Gemini 웹 · Meta Muse 웹/앱)에서 CLI 없이 쓰기

1. `skills/bounded-contexts-ko/SKILL.md` → `skills/ubiquitous-language-ko/SKILL.md` → `skills/contexts-map-ko/SKILL.md` 파일을 순서대로 대화창(또는 Custom GPT / Claude Project / Gemini Gem)에 첨부합니다.
2. 아래 **6번 예시 프롬프트**와 프로젝트 설명을 함께 보내면 복사·저장 가능한 완성본 마크다운을 출력해 줍니다.

---

## 6. 실전 예시 프롬프트 (Copy-Paste Prompts)

> **플랫폼별 호출 팁**:
> - **Claude Code / Gemini CLI / Antigravity / Meta Muse**: `/스킬명`으로 시작 (예: `/bounded-contexts-ko`)
> - **OpenAI Codex CLI**: `$스킬명`으로 시작 (예: `$bounded-contexts-ko`)

### A. 정석 3단계 파이프라인 실행 (이벤트 스토밍 또는 상세 기획서가 있을 때)

**Step 1 — 바운디드 컨텍스트 경계 및 6항목 명세 도출 (`bounded-contexts.md`)**
```text
/bounded-contexts-ko
아래 프로젝트 설명과 이벤트 스토밍 결과를 바탕으로 피벗 이벤트, 정책 트리거, 변경 주기,
외부 의존성 기준으로 경계를 세분화해서 terminology-manual/bounded-contexts.md를 생성해 줘.
(배포 형태: 로컬 단일 SQLite 기반 모듈러 모놀리스 / 또는 분산 MSA)

[여기에 프로젝트 설명 및 이벤트 스토밍 내용 붙여넣기]
```

**Step 2 — 컨텍스트별 100% 독립 유비쿼터스 언어 및 TDD 불변식 정제 (`ubiquitous_language.md`)**
```text
/ubiquitous-language-ko
방금 생성된 terminology-manual/bounded-contexts.md와 위 이벤트 스토밍 내용을 바탕으로,
각 컨텍스트 내부의 명사(Aggregate/VO/Domain Service), 동사(Command/Event), 상태 머신(Enum),
전용 필수 속성과 불변식을 독립적으로 정의해서 terminology-manual/ubiquitous_language.md를 만들어 줘.
```

**Step 3 — 전체 연결선 격리·계약 컨텍스트 맵 완성 (`contexts-map.md`)**
```text
/contexts-map-ko
terminology-manual/bounded-contexts.md와 terminology-manual/ubiquitous_language.md를 읽고,
모든 컨텍스트 간 상하류(U/D) 의존 방향, 9가지 DDD 패턴(OHS/PL, ACL 등), 실패 보상 전략,
경계 침범 금지 규칙과 Mermaid 다이어그램을 포함해 terminology-manual/contexts-map.md를 작성해 줘.
```

---

### B. 상황별 활용 프롬프트 예시

**상황 1 — 아직 기획 초안뿐이라 빠르게 가설 포함 초안을 뽑고 싶을 때**
```text
/bounded-contexts-ko
중고 명품 위탁 판매·감정·정산 플랫폼을 만들려고 해. 판매자가 상품을 맡기면 감정사가 진품 감정 후
등급을 매기고, 구매자가 결제하면 에스크로 보관 후 배송 완료 7일 뒤 판매자에게 수수료를 떼고 정산해.
1인 개발 모듈러 모놀리스(PostgreSQL)로 시작할 거야. 부족한 정책은 알아서 진행하되 (가정)으로 표시해서
미확정 안건으로 빼 줘.
```

**상황 2 — 기존 모놀리스 코드베이스를 분석해 리팩토링 경계와 나쁜 네이밍을 잡고 싶을 때**
```text
/bounded-contexts-ko
현재 저장소의 src/ 아래 도메인 코드와 DB 스키마를 스캔해서 결합도가 높은 지점을 진단하고,
모듈러 모놀리스 분리를 위한 terminology-manual/bounded-contexts.md를 만들어 줘.
```
*(이어서 `/ubiquitous-language-ko`를 실행하면 기존 레거시 클래스·메서드명을 `피해야 할 나쁜 네이밍` 열에 자동으로 대조해 리팩토링 가이드를 만들어 줍니다.)*

**상황 3 — 신규 기능 추가 후 살아 있는 문서를 증분 업데이트할 때**
```text
/bounded-contexts-ko
기존 terminology-manual/ 문서들을 유지한 상태에서 "파트너스 리퍼럴 리워드 정산" 기능이 새로 추가됐어.
기존 컨텍스트에 합칠지 새 Bounded Context로 분리할지 판정해서 bounded-contexts.md를 갱신하고,
ubiquitous_language.md와 contexts-map.md에서 함께 수정해야 할 동기화 항목도 알려 줘.
```

---

## 개인정보 및 라이선스

이 패키지는 순수 마크다운 지시문(`SKILL.md`)만 포함합니다. 별도 코드를 실행하거나 외부 네트워크 요청을 보내지 않으며 어떠한 데이터도 수집·전송하지 않습니다. 자세한 내용은 [PRIVACY.md](PRIVACY.md)를 참고하세요.

[MIT](LICENSE) © 2026 Jinhan Han (pathcraft - Path Creator)
