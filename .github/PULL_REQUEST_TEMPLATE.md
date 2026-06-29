## 연결 이슈

- Refs #

## 작업 범위

- [ ] DAG / Orchestration
- [ ] Bronze / Raw 적재
- [ ] Silver 모델
- [ ] Gold 모델
- [ ] dbt test / contract
- [ ] Infra / 실행환경
- [ ] Docs / LessonRun

## 변경 요약

-

## dev 검증 결과

- 실행 환경:
- DAG run id:
- R2 bucket / prefix:
- Trino catalog / schema:
- dbt 명령:
- 최종 조회 결과:

## 데이터 영향

- 적재 소스 / API:
- 적재 패턴:
- 생성 또는 변경되는 table:
- 중복 제거 기준:
- event time 컬럼:
- ingest time 컬럼:

## prod 영향

- [ ] prod bucket/schema에 쓰지 않음
- [ ] prod schedule을 변경하지 않음
- [ ] backfill 또는 대량 재처리를 포함하지 않음
- [ ] 비용이나 rate-limit 영향을 검토함

prod 영향이 있다면 아래에 적어주세요.

-

## 보안 확인

- [ ] API key, token, password, secret을 코드/로그/PR 본문에 노출하지 않음
- [ ] request params에 secret이 포함될 경우 redaction 처리함
- [ ] `.env` 또는 로컬 설정 파일을 커밋하지 않음

## 리뷰어 확인 포인트

-

## 후속 작업

-
