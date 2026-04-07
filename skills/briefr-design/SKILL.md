# Briefr Design — Stage 2: 디자인 & 콘텐츠 생성

> 승인된 outline을 기반으로 프레젠테이션 슬라이드(HTML) 또는 보고서(Markdown/HTML)를 생성합니다.

## Goal

outline.md를 실제 콘텐츠로 변환한다. 프레젠테이션은 slides-grab의 디자인 시스템을 활용하고, 보고서는 구조화된 Markdown + styled HTML로 생성한다.

## Inputs

- **outline.md**: Stage 1에서 승인된 구조
- **research-notes.md** (선택): 리서치 데이터
- **output_type**: `presentation` | `report`
- **theme** (선택): 테마 선택
- **brand** (선택): 브랜드 가이드라인 (ark-point, beorami 등)

## Presentation Mode

### slides-grab 연동

프레젠테이션 생성 시 slides-grab의 디자인 시스템과 CLI를 활용한다.

#### 디자인 원칙
1. **1장 1메시지**: 각 슬라이드에 하나의 핵심 메시지만
2. **3초 테스트**: 청중이 3초 안에 핵심을 파악할 수 있는가
3. **시각적 앵커**: 장식이 아닌 실제 정보를 전달하는 비주얼
4. **여백 존중**: 채우기보다 비우기
5. **일관성**: 색상, 폰트, 여백이 전체적으로 통일

#### 워크플로우
1. Visual thesis 정의 (전체 분위기 1문장)
2. 디자인 토큰 설정 (배경색, 텍스트색, 액센트)
3. `slide-01.html` ~ `slide-XX.html` 생성
4. `slides-grab validate --slides-dir <path>` 실행
5. 검증 실패 시 자동 수정 후 재검증
6. `slides-grab build-viewer --slides-dir <path>` 실행
7. 사용자에게 뷰어로 검토 요청

#### 슬라이드 HTML 규칙 (slides-grab 호환)
- 크기: `720pt × 405pt` (16:9)
- 폰트: Pretendard (HTML/PDF용), Arial (PPTX 변환용)
- 텍스트는 반드시 시맨틱 태그 (`<p>`, `<h1>`-`<h6>`, `<ul>`, `<ol>`)
- `<div>`에 텍스트 직접 배치 금지
- CSS gradient 사용 금지 (PNG로 사전 렌더링)
- 로컬 에셋은 `<slides-dir>/assets/`에 저장
- 원격 URL 사용 금지

#### 이미지 생성
- `slides-grab image --prompt "<프롬프트>" --slides-dir <path>` (Nano Banana Pro)
- `slides-grab tldraw --input <path>` (다이어그램)
- 웹 이미지 → 로컬 다운로드 후 사용

#### 테마 선택
| 테마 | 용도 |
|------|------|
| executive | 투자자, 경영진 발표 (기본값) |
| sage | 교육, 세미나 |
| modern-dark | 기술, 스타트업 |
| corporate | 기업 공식 |
| warm | 커뮤니티, 소셜 |
| ark-point | ARK Point 브랜드 (커스텀) |

## Report Mode

### 보고서 생성

#### 디자인 원칙
1. **스캔 가능성**: 헤딩, 볼드, 표로 빠르게 훑을 수 있는 구조
2. **데이터 우선**: 서술 최소화, 표와 수치로 말한다
3. **액션 지향**: 모든 섹션이 "그래서 뭘 해야 하는가"로 수렴
4. **출처 투명성**: 모든 데이터에 출처 표기

#### 워크플로우
1. outline.md 기반 Markdown 본문 작성
2. 데이터 포인트에 출처 연결
3. 표, 차트 설명 삽입
4. styled HTML 변환 (보고서 템플릿 적용)
5. 사용자 검토 요청

#### 보고서 Markdown 규칙
```markdown
# 보고서 제목

> **핵심 요약**: [1-2문장 요약]

## 1. Executive Summary

### 핵심 발견
1. **[발견 1]**: [구체적 수치와 시사점]
2. **[발견 2]**: ...

### 권고사항
| 우선순위 | 액션 | 기대효과 | 일정 |
|---------|------|---------|------|
| 1 | ... | ... | ... |

## 2. [본론 섹션]

[본문 — 데이터 기반, 서술 최소화]

| 항목 | 수치 | 출처 |
|------|------|------|
| ... | ... | ... |

> **시사점**: [이 데이터가 의미하는 바]

...
```

#### 보고서 스타일
- A4 기준 (210mm × 297mm)
- 폰트: Pretendard
- 헤딩 크기: H1 24pt, H2 18pt, H3 14pt, Body 11pt
- 여백: 상하좌우 25mm
- 색상: 흑백 기반 + 1 액센트 컬러
- 표: 헤더 배경색, 짝수 행 살짝 음영

## Rules

- 검증 통과 전까지 사용자에게 결과를 제시하지 않는다
- outline의 Key Message를 충실히 반영한다
- 데이터가 부족한 부분은 `[데이터 필요]`로 표시하고 진행
- 브랜드 스킬이 지정되면 해당 브랜드 가이드라인을 적용한다
- 사용자가 명시적으로 승인할 때까지 수정 루프를 유지한다
