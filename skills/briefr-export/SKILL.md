# Briefr Export — Stage 3: 내보내기

> 완성된 프레젠테이션 또는 보고서를 최종 포맷으로 변환합니다.

## Goal

승인된 디자인 결과물을 사용자가 원하는 최종 포맷으로 내보낸다.

## Inputs

- **output_type**: `presentation` | `report`
- **slides_dir** (presentation): 슬라이드 HTML 디렉토리
- **report_file** (report): 보고서 Markdown/HTML 파일
- **format**: 원하는 출력 포맷
- **output_path** (선택): 저장 경로

## Presentation Export

### 지원 포맷

| 포맷 | 명령어 | 상태 | 비고 |
|------|--------|------|------|
| **PDF** | `slides-grab pdf --slides-dir <path> --output <name>.pdf` | Stable | 기본 권장 |
| **PDF (텍스트 선택 가능)** | `slides-grab pdf --slides-dir <path> --mode print --output <name>.pdf` | Stable | 검색/복사 가능 |
| **PPTX** | `slides-grab convert --slides-dir <path> --output <name>.pptx` | Experimental | 레이아웃 차이 가능 |
| **Figma** | `slides-grab figma --slides-dir <path> --output <name>-figma.pptx` | Experimental | Figma Slides 수동 임포트 |

### 해상도 옵션
- `--resolution 720p` (미리보기용)
- `--resolution 1080p` (일반)
- `--resolution 2160p` (4K, 기본값)

### Export 워크플로우
1. 사용자에게 원하는 포맷 확인 (기본: PDF)
2. 해당 slides-grab 명령 실행
3. 결과 파일 경로 전달
4. PPTX/Figma의 경우 experimental 경고 포함

### PPTX Export 주의사항
- Web-safe 폰트만 지원 (Arial, Helvetica 등)
- CSS gradient → PNG 사전 렌더링 필요
- 복잡한 레이아웃은 차이 발생 가능
- 내보내기 후 수동 검토 권장
- 색상 코드에서 `#` 제거 필요 (PptxGenJS 규칙)

### Figma Export 주의사항
- Figma Slides에서 수동 임포트 필요
- 폰트 대체 발생 가능 (Pretendard → Figma 기본)
- 한 번 임포트하면 업데이트 불가 (새 파일 생성)
- 복잡한 레이아웃, 그림자, 차트 수동 확인 필요

## Report Export

### 지원 포맷

| 포맷 | 방법 | 상태 | 비고 |
|------|------|------|------|
| **PDF** | styled HTML → Playwright PDF | Stable | 기본 권장 |
| **Notion** | Markdown → Notion API | 선택적 | MCP 필요 |
| **Google Docs** | Markdown → Docs API | 선택적 | MCP 필요 |
| **Markdown** | 원본 그대로 | Stable | 항상 가능 |

### Report PDF 워크플로우
1. Markdown → styled HTML 변환 (보고서 템플릿 적용)
2. Playwright로 A4 PDF 렌더링
3. 페이지 번호, 헤더/푸터 추가
4. 결과 파일 경로 전달

### Report PDF 스타일
```css
@page {
  size: A4;
  margin: 25mm;
}
body {
  font-family: 'Pretendard', sans-serif;
  font-size: 11pt;
  line-height: 1.6;
  color: #1a1a1a;
}
h1 { font-size: 24pt; font-weight: 700; }
h2 { font-size: 18pt; font-weight: 600; border-bottom: 1px solid #e0e0e0; }
h3 { font-size: 14pt; font-weight: 600; }
table { border-collapse: collapse; width: 100%; }
th { background: #f5f5f5; font-weight: 600; }
td, th { border: 1px solid #e0e0e0; padding: 8pt 12pt; }
tr:nth-child(even) { background: #fafafa; }
blockquote { border-left: 3px solid #333; padding-left: 16pt; color: #555; }
```

### Notion Export (선택적)
- `mcp__notion` 사용
- Markdown 블록을 Notion 블록으로 변환
- 표, 인용, 코드 블록 지원
- 페이지 생성 또는 기존 페이지에 추가

## Rules

- Export 전에 디자인이 사용자 승인을 받았는지 확인
- 콘텐츠를 수정하지 않는다 (포맷 변환만)
- Export 실패 시 원인 진단 후 HTML/CSS 수정 제안
- PPTX/Figma는 항상 "experimental" 경고 포함
- 최종 파일 경로를 명확히 전달
