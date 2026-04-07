# Briefr — Research-First Presentation & Report Generator

> 한 문장으로 시작해서, 리서치 기반 프레젠테이션 또는 보고서를 완성합니다.

## Trigger

사용자가 다음을 요청할 때 자동 트리거:
- 프레젠테이션, 피칭덱, 발표자료, 슬라이드 제작
- 보고서, 리포트, 분석 문서, 전략 문서 제작
- `/briefr` 명령

## Pipeline

```
[Stage 0: RESEARCH]  → briefr-research
[Stage 1: PLAN]      → briefr-plan
[Stage 2: DESIGN]    → briefr-design
[Stage 3: EXPORT]    → briefr-export
```

각 단계는 사용자 승인 후 다음 단계로 진행한다.

## Orchestration Rules

### 1. 입력 분석
사용자 요청에서 다음을 파악한다:
- **산출물 유형**: `presentation` | `report`
- **용도**: 투자자 피칭 | 사업 제안 | 시장 분석 | 교육/세미나 | 내부 보고 | 경쟁사 분석
- **대상 청중**: 투자자 | 경영진 | 팀원 | 외부 클라이언트 | 일반 대중
- **톤**: 공식 | 캐주얼 | 데이터 중심 | 스토리텔링
- **언어**: 한국어(기본) | 영어 | 혼합

파악이 불완전하면 **최소한의 질문**으로 보완한다 (최대 3개).

### 2. 리서치 필요성 판단
- 사용자가 충분한 자료를 이미 제공했으면 → Stage 0 건너뛰고 Stage 1로
- 주제만 제시했으면 → Stage 0 (briefr-research) 실행
- 사용자가 "리서치 없이" 또는 "내 자료로만" 요청하면 → Stage 0 건너뜀

### 3. 단계별 승인
각 단계 완료 후 사용자에게 결과를 보여주고 승인을 받는다:
- **Research 완료** → 리서치 노트 요약 제시 → 승인/수정
- **Plan 완료** → outline.md 제시 → 승인/수정
- **Design 완료** → 슬라이드 뷰어 또는 보고서 미리보기 → 승인/수정
- **Export 완료** → 최종 파일 전달

### 4. 포맷 분기

#### 프레젠테이션 (presentation)
- slides-grab CLI를 활용하여 HTML 슬라이드 생성
- `slides-grab validate` → `slides-grab build-viewer` → `slides-grab pdf`
- 명령어: `slides-grab edit`, `slides-grab convert`, `slides-grab figma`

#### 보고서 (report)
- Markdown 기반 구조화된 문서 생성
- styled HTML로 변환하여 PDF 출력
- 선택적: Notion 페이지, Google Docs 출력

### 5. 프레임워크 자동 선택
용도에 따라 최적 스토리텔링 프레임워크를 자동 선택한다:

| 용도 | 프레임워크 | 핵심 구조 |
|------|-----------|----------|
| 투자자 피칭 | Pyramid Principle | 결론 → 근거 → 데이터 |
| 사업 제안 | SCQA | 상황 → 문제 → 질문 → 답 |
| 시장 분석 | MECE + So What | 분류 → 분석 → 시사점 |
| 교육/세미나 | What-So What-Now What | 설명 → 의미 → 실행 |
| 내부 보고 | Problem-Solution | 문제 → 원인 → 해결 → 기대효과 |
| 경쟁사 분석 | 비교 매트릭스 | 기준 설정 → 비교 → 포지셔닝 |

사용자가 명시적으로 프레임워크를 지정하면 그것을 우선한다.

### 6. 품질 기준
- 모든 데이터/통계에는 출처 표기 필수
- 슬라이드: 1장 1메시지 원칙
- 보고서: "그래서 뭘 해야 하는가"에 답이 있어야 함
- 근거 없는 수식어 금지. 불확실하면 `[미검증]` 태그
- 한국어 기본, 기술 용어 영어 병기

## Example Usage

```
사용자: "ARK Point 시리즈A 피칭덱 만들어줘"

→ [분석] 산출물: presentation, 용도: 투자자 피칭, 프레임워크: Pyramid
→ [Stage 0] 시장 규모, 경쟁사, 트렌드 리서치
→ [Stage 1] Pyramid 구조 outline 생성
→ [Stage 2] slide-01.html ~ slide-15.html 생성
→ [Stage 3] PDF + PPTX 출력
```

```
사용자: "K-뷰티 시장 분석 보고서 작성해줘"

→ [분석] 산출물: report, 용도: 시장 분석, 프레임워크: MECE + So What
→ [Stage 0] 시장 데이터, 트렌드, 주요 플레이어 리서치
→ [Stage 1] MECE 구조 outline 생성
→ [Stage 2] report.md 작성 + styled HTML
→ [Stage 3] PDF 출력
```

## Dependencies

- `slides-grab` CLI (프레젠테이션 생성/검증/변환)
- WebSearch / WebFetch (리서치)
- Exa MCP (선택적, 딥리서치)
