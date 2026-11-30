# 김진서 | DBA 포트폴리오

SQL Server, MySQL, PostgreSQL로 데이터베이스를 설계하고 운영하는 방법을 공부하고 있습니다. 쿼리를 튜닝할 때는 실행 계획과 측정값을 비교하고, 백업을 복원한 뒤에는 데이터가 원본과 일치하는지 확인합니다.

## 같은 쿼리인데 읽는 페이지 수가 달라진 이유는?

Forever RPG에서 같은 SQL Server 조회 쿼리를 두 가지 방식으로 각각 5회 실행했습니다. 전체 스캔에서는 논리적 읽기가 평균 **449회**, 복합 인덱스를 사용했을 때는 평균 **3회**였습니다. 실행 계획을 확인해 보니 필요한 데이터의 위치를 인덱스에서 찾아가는 `Index Seek`가 나타났습니다.

[Forever RPG의 인덱스와 측정 결과 보기](https://github.com/jinseo9797/forever-rpg-mssql-dba)

## DBA 실습

| 프로젝트 | 실습 내용 |
| --- | --- |
| [Forever RPG](https://github.com/jinseo9797/forever-rpg-mssql-dba) | SQL Server에서 게임 아이템 구매를 트랜잭션으로 처리하고, 두 세션에서 잠금과 데드락을 재현했습니다. |
| [SQL Server Operations Lab](https://github.com/jinseo9797/SQL-Server-Operations-Lab) | WideWorldImporters에서 시스템 뷰를 이용해 스키마별 테이블과 각 테이블의 행 수 및 할당 공간을 조회했습니다. |
| [AudioLog](https://github.com/jinseo9797/audiolog-mysql-dba) | MySQL에서 청취 기록 10만 건을 대상으로 최근 청취 이력 조회를 튜닝하고, 백업을 복원한 뒤 원본과 비교했습니다. |
| [PostgreSQL DBA Lab](https://github.com/jinseo9797/postgresql-dba-lab) | 전자상거래 DB를 설계하고 주문 트랜잭션과 인덱스 적용 전후의 실행 계획을 살펴봤습니다. |

## 데이터 분석 실습

- [H&M 고객 재구매 분석](https://github.com/jinseo9797/hm-repurchase-analysis)
- [커피숍 매출 분석](https://github.com/jinseo9797/coffee-shop-sales-analysis)

## SQL 실습

- [LeetCode SQL 문제 풀이](https://github.com/jinseo9797/leetcode-sql)
