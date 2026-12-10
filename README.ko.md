# Living Documentation for Claude

[English README](README.md)

도메인 주도 설계(DDD)의 **유비쿼터스 언어(Ubiquitous Language)**부터 **바운디드 컨텍스트(Bounded Context)**, **컨텍스트 맵(Context Map)**까지 단계별로 생성하고 지속적으로 갱신하는 살아 있는 문서(Living Documentation) 플러그인입니다.

도메인 전문가·PM·개발자가 번역 없이 같은 어휘로 기획을 논의하고, 그 어휘를 그대로 도메인 경계와 아키텍처 설계까지 연결할 수 있도록 돕습니다.

## 한눈에 보는 2단계 흐름

```text
[1단계] 프로젝트 설명 (+ 이벤트 스토밍 결과 권장)
   │
   ▼  ubiquitous-language-ko / ubiquitous-language-en
   └─▶ terminology-manual/ubiquitous_language.md
       (유비쿼터스 언어, 추천 도메인 이름, 애그리거트, 도메인 이벤트 등)
   │
   ▼  bounded-contexts-and-context-map-ko / bounded-contexts-and-context-map-en
[2단계] terminology-manual/bounded-contexts-and-context-map-ko.md
       (Bounded Context 경계 정의, As-Is / To-Be Context Map, 통합·번역 규칙)
```

## 포함된 스킬

| 스킬 | 언어 | 입력 | 만들어주는 결과물 |
|---|---|---|---|
| `ubiquitous-language-ko` | 한국어 | 프로젝트 설명, PRD, 코드베이스 *(이벤트 스토밍 결과를 함께 넣으면 더 정교하게 생성)* | `terminology-manual/ubiquitous_language.md` — 유비쿼터스 언어(살아 있는 용어집), 추천 도메인 이름, 애그리거트(Aggregate), 도메인 이벤트, 컨텍스트별 동음이의어 비교 |
| `ubiquitous-language-en` | 영어 | Project description, PRD, codebase *(richer output with Event Storming)* | `terminology-manual/ubiquitous_language.md` — English version of the above |
| `bounded-contexts-and-context-map-ko` | 한국어 | `ubiquitous_language.md`와 도메인 이름 목록 (+ 프로젝트 설명) | `terminology-manual/bounded-contexts-and-context-map-ko.md` — Bounded Context 경계, 서브도메인 분류, 9가지 패턴 기반 As-Is / To-Be Context Map |
| `bounded-contexts-and-context-map-en` | 영어 | `ubiquitous_language.md` and domain names (+ project description) | `terminology-manual/bounded-contexts-and-context-map-en.md` — English version of the above |

> 각 스킬은 `-ko`와 `-en`이 동일한 절차와 품질 기준을 따르며, 언어만 다릅니다.

## 스킬별 상세 역할

### 1. `ubiquitous-language` (유비쿼터스 언어 생성)
프로젝트 설명을 입력하면(이벤트 스토밍 결과를 함께 넣으면 훨씬 정교해집니다) 다음을 구조화해 **`terminology-manual/ubiquitous_language.md`**로 만들어 줍니다.
- **유비쿼터스 언어 용어집**: 도메인 전문가·PM·개발자가 공통으로 쓰는 용어, 행위 주체·대상, 전제 조건, 예시
- **추천 도메인 이름 및 애그리거트(Aggregate)**: 비즈니스 개념에 맞는 클래스·메서드·애그리거트·도메인 이벤트 이름 제안
- **컨텍스트별 동음이의어 비교**: 같은 단어가 영역마다 다르게 쓰이는 지점을 포착해 혼선 방지
- **미확정 안건 및 변경 이력**: 추측하지 않고 `(가정)`으로 표시해 기획 논의 항목으로 분리

### 2. `bounded-contexts-and-context-map` (바운디드 컨텍스트 및 컨텍스트 맵 생성)
1단계에서 만든 유비쿼터스 언어와 도메인 이름을 바탕으로 **`terminology-manual/bounded-contexts-and-context-map-ko.md`**를 만들어 줍니다.
- **Bounded Context 경계 도출**: 서브도메인(`Core` / `Supporting` / `Generic`), 의미 충돌, 데이터 쓰기 소유권, 변경 주기를 근거로 경계를 확정
- **컨텍스트 명세**: 각 컨텍스트가 소유하는 애그리거트, 발행/구독 이벤트, 책임 범위 정리
- **Context Map (As-Is / To-Be)**: 팀 간 협상력·소통 비용·핵심 도메인 오염 위험을 기준으로 9가지 DDD 패턴(`ACL`, `OHS/PL`, `Customer-Supplier`, `Shared Kernel`, `Conformist`, `Partnership`, `Separate Ways`, `Big Ball of Mud`)을 분별해 Mermaid 다이어그램과 통합 규칙으로 명문화
- **양방향 동기화**: 경계가 분할·병합되면 `ubiquitous_language.md`의 갱신 항목도 함께 제안

## 설치

**Claude 플러그인 디렉토리에서** (등록 후): `living-documentation`을 검색해 설치합니다.

**이 저장소에서** (Claude Code):

```text
/plugin marketplace add Jinhan-Han-Jeremy/living-documentation
/plugin install living-documentation@pathcraft
```

**로컬 테스트** (저장소 루트에서):

```bash
claude --plugin-dir .
claude plugin validate .
```

## 사용법

### 1단계: 유비쿼터스 언어 · 도메인 이름 · 애그리거트 만들기
```text
아래 프로젝트 설명과 이벤트 스토밍 결과를 바탕으로 ubiquitous-language-ko 스킬을 사용해
유비쿼터스 언어, 추천 도메인 이름, 애그리거트를 정리해 줘.
```

### 2단계: 바운디드 컨텍스트 & 컨텍스트 맵 만들기
```text
생성된 terminology-manual/ubiquitous_language.md와 도메인 이름들을 참고해서
bounded-contexts-and-context-map-ko 스킬로 Bounded Context와 Context Map을 만들어 줘.
```

## 개인정보

이 플러그인은 지시문(Markdown)만 포함합니다. 코드를 실행하지 않고, 네트워크 요청을 하지 않으며, 어떤 데이터도 수집·저장·전송하지 않습니다. [PRIVACY.md](PRIVACY.md)를 참고하세요.

## 라이선스

[MIT](LICENSE) © 2026 Jinhan Han (pathcraft - Path Creator)
