# 알바지킴이 RAG 문서 출처 목록

받은 날짜: 2026-11-24 (모든 파일 동일)
받은 방법: 공식 사이트에서 직접 내려받음. 법령은 국가법령정보센터 웹 본문을 받아 텍스트로 변환했고, 필요 조문만 따로 뽑았습니다.

## 1. 법령 (rag_docs/laws)

| 파일 | 내용 | 기준 버전 | 출처 URL |
|---|---|---|---|
| labor_standards_act_full.txt / _selected.txt | 근로기준법 전문 / 제2·11·17·18·36·43·48·49·54·55·56조 | 법률 제21533호, 2026.4.7. 공포, 2026.10.8. 시행 | https://www.law.go.kr/법령/근로기준법 |
| labor_standards_act_enforcement_decree_full.txt / _selected.txt | 근로기준법 시행령 전문 / 제7조의2·27조의2·30조 | 대통령령 제35436호, 2025.4.8. 공포, 2025.10.23. 시행 | https://www.law.go.kr/법령/근로기준법 시행령 |
| labor_standards_act_enforcement_decree_byl1.pdf / .hwp / .txt | 시행령 [별표 1] 상시 4명 이하 사업장 적용 법규정 (txt는 PDF를 옮겨 적은 것) | 개정 2018.6.29. | https://www.law.go.kr/LSW/flDownload.do?flSeq=150839753&bylClsCd=110201 (PDF), flSeq=150839751 (HWP) |
| fixed_term_part_time_act_full.txt / _selected.txt | 기간제 및 단시간근로자 보호 등에 관한 법률 전문 / 제6조 | 법률 제18177호, 2021.5.18. 시행 | https://www.law.go.kr/법령/기간제 및 단시간근로자 보호 등에 관한 법률 |
| minimum_wage_act_full.txt / _selected.txt | 최저임금법 전문 / 제6조 | 법률 제17326호, 2020.5.26. 시행 | https://www.law.go.kr/법령/최저임금법 |
| selected_articles.jsonl | 위에서 뽑은 18개 조문을 한 줄에 하나씩 (law, article, title, efYd, ancYd, ancNo, text) | | |
| raw/*.html | 국가법령정보센터에서 받은 본문 HTML 원본 (재가공용) | | https://www.law.go.kr/LSW/lsInfoR.do |

## 2. 가이드·행정 자료 (rag_docs/guides)

| 파일 | 내용 | 출처 URL | 확인 상태 |
|---|---|---|---|
| moel_minimum_wage_2026_press_release.pdf / .txt | 고용노동부 보도자료(2025.8.5.) "2026년 적용 최저임금 시간급 10,320원", 월 환산 2,156,880원(209시간) | https://www.moel.go.kr/news/enews/report/enewsView.do?news_seq=18144 | 원문에서 금액 확인함 |
| moel_minimum_wage_2027_notice_2026-60.pdf / .txt | 고용노동부고시 제2026-60호 "2027년 적용 최저임금 고시"(2026.8.5.), 시간급 10,700원, 월 환산 2,236,300원, 적용 2027.1.1.~12.31. | https://www.moel.go.kr/info/lawinfo/instruction/view.do?bbs_seq=20260800150 | 원문에서 고시 번호와 금액 확인함 |
| moel_wage_statement_guide_2021-11.pdf / .txt | 고용노동부 「(21.11.19.시행) 개정 근로기준법 설명자료」(2021.11.), 임금명세서 기재사항·작성례·FAQ 포함, 62쪽 | https://www.moel.go.kr/policy/policydata/view.do?bbs_seq=20211101053 | txt는 PDF 자동 추출이라 표지·표가 일부 깨짐 |
| moel1350_wage_statement_faq.txt | 1350 고객상담센터 FAQ "임금명세서 작성시 어떤 항목을 기재해야 하나요"(2021-11-22) | https://1350.moel.go.kr/home/hp/data/faqView.do?faq_idx=1000000947 | 공식 FAQ |
| moel1350_weekly_holiday_pay_qa.txt | 1350 모바일 실시간 상담 답변(2026.06.10): 주휴수당 발생 요건 | https://1350.moel.go.kr/rtmview.do?id=1000324133 | 공식 FAQ가 아닌 개별 상담 답변임 |
| labor_portal_unpaid_wage_procedure.txt | 노동포털 "체불임금 해결방법": 진정/고소 절차, 대지급금, 생계비 융자, 법률구조, 민사소송, 도산 시 해결방법 | https://labor.moel.go.kr/minwonSysInfo/wagesolway.do | 웹페이지 텍스트, 처리절차 그림은 빠짐 |

## 참고 메모
- 법령은 받은 날 기준 국가법령정보센터의 현행 버전입니다. 이후 개정되면 다시 받아야 합니다.
- 시행령 별표 1에는 근로기준법 제56조(가산수당)와 제55조제2항(공휴일 유급휴일)이 없습니다. 즉 상시 4명 이하 사업장에는 가산수당이 적용되지 않습니다.
- 제외 확정 항목(노무관리 가이드북 전체, 최저임금법 시행규칙)은 받지 않았습니다.
