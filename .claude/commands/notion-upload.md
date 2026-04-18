업로드할 Notion 페이지/데이터베이스 ID (미입력 시 자동 검색): $ARGUMENTS

## 목적
프로젝트 루트에서 가장 최근 생성된 경쟁사 분석 MD 파일을 읽고, 핵심 인사이트 요약 보고서를 Notion에 업로드한다.

## 실행 순서

### STEP 1 — 최신 MD 파일 탐색

아래 기준으로 `C:\Users\Youngtae\desktop\claude_code_study\` 에서 가장 최근 수정된 분석 MD 파일을 찾는다.

- 제외 파일: `CLAUDE.md`, `company_intro.md`
- 대상 패턴: `*_review_*.md`, `*_main_*.md`, 또는 날짜 포함 파일명
- 방법: Bash 명령어로 수정 시각 기준 정렬 후 첫 번째 파일 선택

```bash
ls -lt C:/Users/Youngtae/desktop/claude_code_study/*.md | grep -v 'CLAUDE\|company_intro' | head -1
```

파일명과 경로를 확인하고 Read 툴로 전체 내용을 읽는다.

### STEP 2 — 요약 보고서 작성

읽은 MD 파일 내용을 기반으로 아래 구조의 **요약 보고서**를 작성한다.

```
# [브랜드명] 경쟁사 분석 요약 — YYYY-MM-DD

## 분석 개요
- 분석 대상: (브랜드/사이트명)
- 분석 유형: (디자인 / 기획 / MD / 마케팅 / 종합)
- 분석 일시: (파일 생성 기준)
- 원본 파일: (파일명)

## 핵심 인사이트 (Top 5)
1. ...
2. ...
3. ...
4. ...
5. ...

## 직군별 주요 발견

### [해당 직군] 관점
| 항목 | 내용 |
|------|------|
| 강점 | ... |
| 약점 | ... |
| 벤치마킹 포인트 | ... |

## 전략적 시사점
- 우리 브랜드에 적용 가능한 요소:
- 차별화 방향:
- 우선순위 액션 아이템:

## 원문 링크
로컬 파일: C:\Users\Youngtae\desktop\claude_code_study\[파일명]
```

### STEP 3 — Notion 업로드 대상 결정

`$ARGUMENTS`가 제공된 경우: 해당 ID를 부모 페이지/데이터베이스로 사용한다.

`$ARGUMENTS`가 비어 있는 경우: `mcp__claude_ai_Notion__notion-search` 툴로 "경쟁사 분석" 또는 "competitive analysis"를 검색하여 적합한 페이지나 데이터베이스를 찾는다. 검색 결과가 없으면 Notion 루트에 새 페이지를 생성한다.

### STEP 4 — Notion 페이지 생성

`mcp__claude_ai_Notion__notion-create-pages` 툴을 사용하여 STEP 2에서 작성한 요약 보고서를 Notion 페이지로 생성한다.

- 페이지 제목: `[브랜드명] 경쟁사 분석 요약 — YYYY-MM-DD`
- 부모: STEP 3에서 결정한 페이지/데이터베이스
- 내용: STEP 2의 요약 보고서 전체 (마크다운 → Notion 블록 변환)

### STEP 5 — 완료 리포트

업로드 완료 후 아래 형식으로 결과를 출력한다:

```
## notion-upload 완료

| 항목 | 내용 |
|------|------|
| 원본 파일 | [파일명] |
| 분석 유형 | [유형] |
| Notion 페이지 | [페이지 제목] |
| 업로드 위치 | [부모 페이지명] |
| Notion URL | [생성된 페이지 URL] |
| 업로드 시각 | [현재 시각] |
```
