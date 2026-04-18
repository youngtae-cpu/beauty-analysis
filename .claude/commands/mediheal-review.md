분석 대상 URL: $ARGUMENTS (미입력 시 https://medihealshop.com/ 사용)

## 목적
화장품 이커머스 경쟁사 분석을 4개 직군 관점에서 **동시에(병렬로)** 수행하고 각각 MD 파일로 저장한다.

## 실행 방법

아래 4개 분석을 **단일 메시지에 4개의 Agent 툴 호출**로 동시에 병렬 실행한다. 절대 순차 실행하지 않는다.

### 병렬 실행할 4개 에이전트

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

## 각 에이전트 공통 지시사항

1. 지정된 URL을 WebFetch로 직접 fetch하여 실제 페이지 콘텐츠를 수집한다
2. 수집한 실제 데이터를 기반으로 분석하며, 추측 내용은 명확히 구분한다
3. 분석 결과는 한국어로 작성하고 마크다운 표·목록·섹션을 활용해 가독성을 높인다
4. 파일 저장 시 현재 시각을 `yyyymmdd_HH:mm:ss` 형식으로 파일명에 포함한다
5. Write 툴로 지정 경로에 파일을 저장하고, 저장 완료 후 파일명을 반환한다

## 완료 후 리포트

4개 에이전트가 모두 완료되면 아래 형식으로 요약 리포트를 출력한다:

```
## mediheal-review 완료

| 직군 | 파일명 | 상태 |
|------|--------|------|
| 웹 디자이너 | design-review_....md | 완료 |
| 서비스 기획자 | planning-review_....md | 완료 |
| MD | md-review_....md | 완료 |
| 마케터 | marketing-review_....md | 완료 |
```
