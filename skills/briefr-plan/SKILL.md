# Briefr Plan — Stage 1: 구조화 & 스토리라인

> 리서치 결과(또는 사용자 입력)를 기반으로 최적의 스토리텔링 프레임워크를 선택하고, outline.md를 생성합니다.

## Goal

프레젠테이션 또는 보고서의 구조를 설계한다. 용도에 맞는 프레임워크를 자동 선택하고, 사용자 승인이 날 때까지 outline을 반복 수정한다.

## Inputs

- **research_notes** (선택): `research-notes.md` — Stage 0 결과물
- **user_materials** (선택): 사용자가 직접 제공한 자료
- **output_type**: `presentation` | `report`
- **purpose**: 용도 (투자자 피칭, 시장 분석 등)
- **audience**: 대상 청중
- **tone**: 톤/무드
- **constraints** (선택): 슬라이드 수 제한, 시간 제한, 특정 포함 사항

## Workflow

### Step 1: 프레임워크 선택

`references/frameworks.md`를 참고하여 용도에 맞는 프레임워크를 자동 선택한다.

| 용도 | 프레임워크 | 이유 |
|------|-----------|------|
| 투자자 피칭 | **Pyramid Principle** | 결론 먼저, 바쁜 투자자의 시간 존중 |
| 사업 제안 | **SCQA** | 문제 인식 → 해결책 제시의 설득 구조 |
| 시장 분석 | **MECE + So What** | 빠짐없는 분류 + 각 항목의 시사점 |
| 교육/세미나 | **What-So What-Now What** | 학습 → 이해 → 실행의 자연스러운 흐름 |
| 내부 보고 | **Problem-Solution** | 경영진이 원하는 문제 해결 중심 구조 |
| 경쟁사 분석 | **비교 매트릭스** | 객관적 기준으로 포지셔닝 시각화 |

사용자가 프레임워크를 직접 지정하면 그것을 우선한다.

### Step 2: 구조 설계

#### 프레젠테이션 (presentation)

**Three-Act 구조**를 기본으로 프레임워크를 적용한다:

```
Opening (2-3 슬라이드)
├── 타이틀 — 임팩트 있는 헤드라인 (15자 이내)
├── 핵심 요약 — 3-5개 핵심 메시지
└── 목차/아젠다

Body (주제당 3-5 슬라이드)
├── 주제 개요
├── 핵심 데이터/근거
├── 사례/시각화
└── 시사점

Closing (2-3 슬라이드)
├── 핵심 요약 (Key Takeaways)
├── 제안/권고사항
└── CTA / Q&A
```

**슬라이드 타입 선택** (`references/slide-types.md` 참조):
- Cover, Executive Summary, Context/Background
- Data/Statistics, Comparison, Process/Timeline
- Case Study, Quote/Evidence, Recommendations
- Summary, Q&A

**1장 1메시지 원칙**: 각 슬라이드에는 단 하나의 핵심 메시지만.

#### 보고서 (report)

**구조화된 섹션 기반**:

```
1. Executive Summary (1페이지)
   — 핵심 발견 + 권고사항 요약

2. Background / Context
   — 왜 이 보고서가 필요한가

3. Methodology (선택)
   — 분석 방법론

4. Findings (본론)
   — 프레임워크에 따른 섹션 구성
   — 각 섹션: 데이터 → 분석 → 시사점

5. Recommendations
   — 구체적 액션 아이템 + 우선순위 + 기대효과

6. Appendix (선택)
   — 상세 데이터, 출처 목록
```

### Step 3: outline.md 생성

#### 프레젠테이션 outline 형식:
```markdown
# [프레젠테이션 제목]

## Meta
- **Purpose**: [용도]
- **Audience**: [대상]
- **Framework**: [선택된 프레임워크]
- **Tone**: [톤]
- **Slide Count**: N slides
- **Aspect Ratio**: 16:9

## Story Arc
[2-3문장으로 전체 서사 요약: 어디서 시작해서 어디로 도달하는가]

## Slide Composition

### Slide 1 — Cover
- **Type**: Cover
- **Title**: [임팩트 헤드라인]
- **Subtitle**: [부제]

### Slide 2 — Executive Summary
- **Type**: Executive Summary
- **Key Message**: [핵심 메시지]
- **Points**: 
  1. [포인트 1]
  2. [포인트 2]
  3. [포인트 3]

### Slide N — [제목]
- **Type**: [슬라이드 타입]
- **Key Message**: [이 슬라이드의 단 하나의 메시지]
- **Data/Visual**: [필요한 데이터 또는 시각화 설명]
- **Source**: [출처]
...
```

#### 보고서 outline 형식:
```markdown
# [보고서 제목]

## Meta
- **Purpose**: [용도]
- **Audience**: [대상]
- **Framework**: [선택된 프레임워크]
- **Tone**: [톤]
- **Estimated Pages**: N pages

## Thesis
[1문장으로 이 보고서의 핵심 주장]

## Section Composition

### 1. Executive Summary
- **Key Findings**: [3-5개]
- **Recommendations**: [2-3개]

### 2. [섹션 제목]
- **Key Message**: [이 섹션의 핵심]
- **Data Points**: [사용할 데이터]
- **Visual**: [차트/표/다이어그램 설명]
...
```

### Step 4: 사용자 승인 루프

outline.md를 사용자에게 제시하고 피드백을 받는다:
- **승인** → Stage 2 (Design)로 진행
- **수정 요청** → outline 수정 후 재제시
- **프레임워크 변경** → Step 1부터 재설계

## Rules

- outline 단계에서는 **절대 HTML이나 최종 콘텐츠를 생성하지 않는다**
- 구조와 서사에만 집중한다
- 각 슬라이드/섹션의 Key Message가 명확하지 않으면 진행하지 않는다
- 데이터가 부족한 슬라이드는 `[데이터 필요]`로 표시한다
- 사용자가 명시적으로 승인할 때까지 반복한다
