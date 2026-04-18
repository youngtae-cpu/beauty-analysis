분석 대상 URL (미입력 시 https://medihealshop.com/ 사용): $ARGUMENTS

## 목적
mediheal-review 스킬로 경쟁사 분석을 완료한 뒤, 생성된 MD 파일을 즉시 notion-upload 스킬로 Notion에 업로드한다.

## 실행 순서

### STEP 1 — mediheal-review 실행

`$ARGUMENTS`를 URL로 사용하여 mediheal-review 스킬과 동일한 방식으로 4개 에이전트를 **단일 메시지에 병렬로** 실행한다.

아래 4개 분석을 단일 메시지에 4개의 Agent 툴 호출로 동시에 병렬 실행한다. 절대 순차 실행하지 않는다.

**[에이전트 1] web-designer — 시각 디자인 분석**
- 역할: 화장품 이커머스 웹 디자이너
- 분석 항목: 비주얼 아이덴티티, 레이아웃 구조, 히어로/배너 디자인, 상품 카드 UI, 모바일 UX, 차별화 디자인 요소, 종합 평가(Keep/Improve/Learn)
- 저장 파일명: `design-review_yyyymmdd_HH:mm:ss.md` (실행 시각 기준)
- 저장 경로: `C:\Users\Youngtae\desktop\claude_code_study\`

**[에이전트 2] service-planner — 서비스 기획 분석**
- 역할: 화장품 이커머스 서비스 기획자
- 분석 항목: 정보 구조(IA), 사용자 여정(User Flow), 핵심 기능 명세, 전환 최적화 설계, 모바일 서비스 기획, 데이터/개인화, 기획 완성도 점수 및 개선 과제
- 저장 파일명: `planning-review_yyyymmdd_HH:mm:ss.md` (실행 시각 기준)
- 저장 경로: `C:\Users\Youngtae\desktop\claude_code_study\`

**[에이전트 3] md-merchandiser — 상품 MD 분석**
- 역할: 화장품 이커머스 MD(머천다이저)
- 분석 항목: 상품 라인업 구성, 가격 전략, 베스트셀러/진열 전략, 프로모션/재고 운영, 유통 채널 전략, 트렌드 대응력, 매출 드라이버 핵심 상품
- 저장 파일명: `md-review_yyyymmdd_HH:mm:ss.md` (실행 시각 기준)
- 저장 경로: `C:\Users\Youngtae\desktop\claude_code_study\`

**[에이전트 4] marketer — 디지털 마케팅 분석**
- 역할: 화장품 이커머스 디지털 마케터
- 분석 항목: 브랜드 마케팅 전략, 퍼포먼스/전환 전략, SNS/소셜 연동, CRM/재구매 전략, 초개인화/AI 마케팅, 글로벌 마케팅, 고객 여정별 평가표
- 저장 파일명: `marketing-review_yyyymmdd_HH:mm:ss.md` (실행 시각 기준)
- 저장 경로: `C:\Users\Youngtae\desktop\claude_code_study\`

각 에이전트 공통 지시사항:
1. 지정된 URL을 WebFetch로 직접 fetch하여 실제 페이지 콘텐츠를 수집한다
2. 수집한 실제 데이터를 기반으로 분석하며, 추측 내용은 명확히 구분한다
3. 분석 결과는 한국어로 작성하고 마크다운 표·목록·섹션을 활용해 가독성을 높인다
4. 파일 저장 시 현재 시각을 `yyyymmdd_HH:mm:ss` 형식으로 파일명에 포함한다
5. Write 툴로 지정 경로에 파일을 저장하고, 저장 완료 후 파일명을 반환한다

4개 에이전트가 모두 완료되면 아래 형식으로 중간 리포트를 출력한다:

```
## [STEP 1 완료] mediheal-review

| 직군 | 파일명 | 상태 |
|------|--------|------|
| 웹 디자이너 | design-review_....md | 완료 |
| 서비스 기획자 | planning-review_....md | 완료 |
| MD | md-review_....md | 완료 |
| 마케터 | marketing-review_....md | 완료 |

→ STEP 2: Notion 업로드 시작
```

### STEP 2 — notion-upload 실행

STEP 1이 완전히 완료된 후 notion-upload 스킬과 동일한 방식으로 Notion 업로드를 수행한다.

**2-1. 최신 MD 파일 4개 탐색**

STEP 1에서 생성된 파일 4개(design-review, planning-review, md-review, marketing-review)를 모두 Read 툴로 읽는다.

**2-2. 통합 요약 보고서 작성**

4개 파일을 종합하여 아래 구조의 **통합 요약 보고서**를 작성한다:

```
# [브랜드명] 경쟁사 종합 분석 요약 — YYYY-MM-DD

## 분석 개요
- 분석 대상: (브랜드/사이트명)
- 분석 URL: (대상 URL)
- 분석 일시: (오늘 날짜)
- 원본 파일 4종: design-review / planning-review / md-review / marketing-review

## 핵심 인사이트 Top 5 (직군 종합)
1. ...
2. ...
3. ...
4. ...
5. ...

## 직군별 핵심 발견

### 웹 디자인
| 항목 | 내용 |
|------|------|
| 강점 | ... |
| 개선 필요 | ... |
| 벤치마킹 포인트 | ... |

### 서비스 기획
| 항목 | 내용 |
|------|------|
| 강점 | ... |
| 개선 필요 | ... |
| 벤치마킹 포인트 | ... |

### 상품 MD
| 항목 | 내용 |
|------|------|
| 강점 | ... |
| 개선 필요 | ... |
| 벤치마킹 포인트 | ... |

### 디지털 마케팅
| 항목 | 내용 |
|------|------|
| 강점 | ... |
| 개선 필요 | ... |
| 벤치마킹 포인트 | ... |

## 우리 브랜드 전략적 시사점
- 즉시 적용 가능한 요소:
- 중기 검토 사항:
- 차별화 방향:
```

**2-3. Notion 업로드 대상 결정**

`mcp__claude_ai_Notion__notion-search` 툴로 "경쟁사 분석" 또는 "competitive analysis"를 검색하여 적합한 페이지나 데이터베이스를 찾는다. 검색 결과가 없으면 Notion 루트에 새 페이지를 생성한다.

**2-4. Notion 페이지 생성**

`mcp__claude_ai_Notion__notion-create-pages` 툴로 통합 요약 보고서를 Notion 페이지로 생성한다.
- 페이지 제목: `[브랜드명] 경쟁사 종합 분석 요약 — YYYY-MM-DD`

### STEP 3 — 최종 완료 리포트

```
## mediheal-and-upload 완료

### 분석 파일
| 직군 | 파일명 | 상태 |
|------|--------|------|
| 웹 디자이너 | design-review_....md | 저장 완료 |
| 서비스 기획자 | planning-review_....md | 저장 완료 |
| MD | md-review_....md | 저장 완료 |
| 마케터 | marketing-review_....md | 저장 완료 |

### Notion 업로드
| 항목 | 내용 |
|------|------|
| 페이지 제목 | [제목] |
| 업로드 위치 | [부모 페이지명] |
| Notion URL | [생성된 URL] |
| 업로드 시각 | [현재 시각] |
```
