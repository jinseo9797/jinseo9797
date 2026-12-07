# 김진서 | DBA · 데이터베이스 엔지니어 지망

게임 QA로 약 2년 동안 SQL로 게임 데이터의 정합성을 검증했습니다. 지금은 Oracle·SQL Server·MySQL·PostgreSQL을 직접 구축해 백업·복원, 장애 재현, 인덱스 튜닝을 실습하고 결과를 수치로 기록하고 있습니다.

데이터가 저장됐는지만 보지 않고, 복원한 데이터가 원본과 같은지, 장애가 실제로 해소됐는지를 다시 조회해 확인합니다.

## DBA 실습 프로젝트

| 프로젝트 | DBMS | 직접 확인한 결과 |
| --- | --- | --- |
| [Oracle DBA Lab](https://github.com/jinseo9797/oracle-dba-lab) | Oracle 26ai Free | 예약 테이블(30만 건) 삭제 장애를 RMAN으로 SCN 시점까지 PDB 복구 (복원·복구 8초) · 건수·운임 합계 일치, 고아 예약 0건, 제약조건 11개 ENABLED 확인 |
| [Forever RPG](https://github.com/jinseo9797/forever-rpg-mssql-dba) | SQL Server | Blocking을 재현해 DMV로 원인 세션을 찾고 해소 확인 · Deadlock(오류 1205) XML 분석 · FULL 백업 후 별도 DB 복원 검증 · 복합 인덱스로 논리적 읽기 449 → 3 |
| [AudioLog](https://github.com/jinseo9797/audiolog-mysql-dba) | MySQL 8.4 | mysqldump 백업 후 별도 DB에 복원하고 원본과 양방향 비교해 불일치 0건 확인 · 청취 기록 10만 건 생성 · 실행계획 비교 · Python 상태 점검 |
| [PostgreSQL DBA Lab](https://github.com/jinseo9797/postgresql-dba-lab) | PostgreSQL 16 | 인덱스 설계로 조회 시 읽은 버퍼 2,442 → 66 · 트랜잭션 오류 후 ROLLBACK 검증 · `pg_stat_activity`로 장기 트랜잭션 감지 |

모든 수치는 가상 데이터를 사용한 로컬 실습 결과입니다.

## 진행 중

| 프로젝트 | 내용 |
| --- | --- |
| [SQL Server Operations Lab](https://github.com/jinseo9797/SQL-Server-Operations-Lab) | Microsoft 샘플 DB를 인수인계받은 상황을 가정한 운영 실습 (현황 파악 → 모니터링 → 장애 대응 → 특정 시점 복구) |
| [AWS SAA 학습 기록](https://github.com/jinseo9797/AWS-SAA-study) | AWS Solutions Architect Associate 준비, RDS Multi-AZ·스냅샷 복구·DMS 마이그레이션 실습 예정 |

## 기술

| 구분 | 사용 경험 |
| --- | --- |
| DBMS | Oracle 26ai Free, SQL Server, MySQL 8.4 (InnoDB), PostgreSQL 16 |
| 운영 | RMAN 백업·특정 시점 복구, 백업·복원 검증, Blocking·Deadlock 분석, 실행계획 분석, 인덱스 설계, 스키마 패치 버전 관리 |
| 도구 | SQL*Plus, RMAN, SSMS, MySQL Workbench, pgAdmin, Docker |
| 언어 | SQL (T-SQL), Python |

## SQL 문제 풀이

- [LeetCode SQL](https://github.com/jinseo9797/leetcode-sql)

## 데이터 분석 프로젝트

QA 경험을 바탕으로 데이터를 원본과 대조하며 분석한 프로젝트입니다.

| 프로젝트 | 내용 | 사용 도구 |
| --- | --- | --- |
| [WoW 확장팩 출시 후 복귀 분석](https://github.com/jinseo9797/game-data-analysis) | 원본 CSV와 대조해 적재 오류(138행 누락)의 원인을 찾고, 복귀율을 평소 범위와 비교 | SQL Server · Tableau |
| [H&M 고객 재구매 분석](https://github.com/jinseo9797/hm-repurchase-analysis) | 구매 시점과 채널에 따른 30일 재구매율 비교 | Python · pandas |
| [커피숍 매출 분석](https://github.com/jinseo9797/coffee-shop-sales-analysis) | 3개 매장의 월매출 변화를 일수·거래 수·건당 매출로 분해 | SQL Server · Tableau |
