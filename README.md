# 김진서 | 데이터 분석 포트폴리오

게임 QA 2년 1개월 동안 SQL로 게임 데이터의 정합성을 검증했고, 공개 데이터로 SQL Server·Python 분석 프로젝트를 만들고 있습니다. 결과를 단정하기 전에 원본과 대조하고 기준 구간과 비교하는 방식을 씁니다.

## 분석 프로젝트

| 프로젝트 | 분석한 내용 | 사용 도구 |
| --- | --- | --- |
| [WoW 확장팩 출시 후 복귀 분석](https://github.com/jinseo9797/game-data-analysis) | 출시 전 4주간 보이지 않던 캐릭터 1,489개 중 334개(22.43%)가 출시 후 28일 안에 돌아왔습니다. 평소 범위 안이라 출시 효과로 단정하지 않았고, 실제 서비스라면 어떻게 확인할지 A/B 테스트를 설계하고 표본 크기를 계산했습니다. 원본 CSV와 대조해 적재 오류(138행 누락)의 원인도 찾았습니다. | SQL Server · Python · Tableau |
| [H&M 고객 재구매 분석](https://github.com/jinseo9797/hm-repurchase-analysis) | 첫 구매가 관측된 뒤 30일간 추적할 수 있는 고객을 대상으로, 구매 시점과 채널에 따라 재구매율이 어떻게 달라지는지 비교했습니다. | Python · pandas · Matplotlib |
| [커피숍 매출 분석](https://github.com/jinseo9797/coffee-shop-sales-analysis) | 3개 매장의 월매출 변화를 월별 일수, 하루 평균 거래 기록 수, 기록당 매출로 나누어 살펴봤습니다. | SQL Server · Tableau |

## SQL 실습

- [LeetCode SQL 문제 풀이](https://github.com/jinseo9797/leetcode-sql)

- 데이터베이스 실습: [audiolog-mysql-dba](https://github.com/jinseo9797/audiolog-mysql-dba) · [postgresql-dba-lab](https://github.com/jinseo9797/postgresql-dba-lab) · [forever-rpg-mssql-dba](https://github.com/jinseo9797/forever-rpg-mssql-dba)
