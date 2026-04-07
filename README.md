# Briefr

Research-first presentation & report generator for [Claude Code](https://claude.ai/code).

**한 문장으로 시작해서, 리서치 기반 프레젠테이션 또는 보고서를 완성합니다.**

## What it does

```
"투자자 피칭덱 만들어줘"
    ↓
[Research]  웹 검색 → 데이터 수집 → 출처 검증
    ↓
[Plan]      프레임워크 자동 선택 → 스토리라인 설계
    ↓
[Design]    슬라이드 HTML 또는 보고서 Markdown 생성
    ↓
[Export]    PDF / PPTX / Notion
```

## Features

- **Research-first**: 주제만 던지면 웹 검색부터 자동 시작. 모든 데이터에 출처 등급(A~D) 부여
- **6종 스토리텔링 프레임워크**: 용도에 따라 자동 선택
  - Pyramid Principle (투자자 피칭)
  - SCQA (사업 제안)
  - MECE + So What (시장 분석)
  - What-So What-Now What (교육/세미나)
  - Problem-Solution (내부 보고)
  - Comparison Matrix (경쟁사 분석)
- **프레젠테이션 + 보고서**: 하나의 스킬로 둘 다 생성
- **slides-grab 연동**: 검증된 HTML→PDF/PPTX 파이프라인 활용
- **단계별 승인**: 각 단계마다 사용자 확인 후 진행

## Install

```bash
npm install github:hslee-byte/briefr
```

## Usage

Claude Code에서:

```
/briefr
```

Or just ask naturally:

```
"시리즈A 피칭덱 만들어줘"
"K-뷰티 시장 분석 보고서 작성해줘"
"경쟁사 분석 리포트 만들어줘"
```

## Pipeline

| Stage | Skill | Output |
|-------|-------|--------|
| 0. Research | `briefr-research` | `research-notes.md` |
| 1. Plan | `briefr-plan` | `outline.md` |
| 2. Design | `briefr-design` | `slide-XX.html` or `report.md` |
| 3. Export | `briefr-export` | `.pdf` / `.pptx` |

## Frameworks

| Purpose | Framework | Structure |
|---------|-----------|-----------|
| Investor pitch | Pyramid Principle | Conclusion → Evidence → Data |
| Business proposal | SCQA | Situation → Complication → Question → Answer |
| Market analysis | MECE + So What | Classification → Analysis → Implications |
| Education/seminar | What-So What-Now What | Explain → Meaning → Action |
| Internal report | Problem-Solution | Problem → Cause → Solution → Impact |
| Competitor analysis | Comparison Matrix | Criteria → Compare → Position → Recommend |

## Dependencies

- [slides-grab](https://github.com/uxjoseph/slides-grab) — HTML slide generation, validation, and PDF/PPTX export

## License

MIT

## Author

HS Lee ([@hslee-byte](https://github.com/hslee-byte))
