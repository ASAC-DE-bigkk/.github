# Contract PR gate guide

이 문서는 ASAC-DE-bigkk 조직 repo에서 PR을 리뷰할 때 공통으로 확인할
contract/test/blast radius gate 초안을 정리한다. 실제 GitHub Actions 적용은 각 repo의
실행 방식이 확정된 뒤 진행하고, 지금 단계에서는 PR template과 수동 검증 기준을 먼저
맞춘다.

## 공통 gate 원칙

- PR은 어떤 source/table/model/DAG가 바뀌는지 명시해야 한다.
- schema/source/model 변경은 contract 변경으로 보고 리뷰한다.
- validation을 못 돌렸으면 "미실행"으로 끝내지 말고 이유와 대체 검증을 적는다.
- secret 원문은 코드, 로그, PR 본문, 이슈, handoff 문서에 남기지 않는다.
- blast radius는 변경된 파일 목록이 아니라 영향받는 downstream table/model/DAG 기준으로 적는다.

## ASAC-DAG 최소 gate

| 항목 | 기준 |
|---|---|
| Python syntax | `python3 -m compileall <changed-domain>` |
| Unit test | `python3 -m pytest <changed tests>` |
| Airflow import | 가능하면 Airflow 컨테이너에서 DAG import 또는 DAG list 확인 |
| Raw lineage | `raw_object_key`, `request_id`, `dag_run_id`, `collected_at` 보존 여부 |
| Idempotency | 재시도 시 같은 run scope 중복 적재 방지 여부 |
| Completeness | partial row, zero-row, pagination, expected count 검증 여부 |
| Secret scan | webhook/API key/token 원문 검색 |

예시:

```text
python3 -m pytest domains/weather/tests domains/traffic/tests
python3 -m compileall domains/weather domains/traffic
git diff --check
rg -n "api/webhooks|SERVICE_KEY=|OPEN_API_KEY=" .
```

## ASAC-DBT 최소 gate

| 항목 | 기준 |
|---|---|
| Parse | `dbt parse` |
| Build/test | 변경 범위에 따라 `dbt run`, `dbt test`, 또는 `dbt build` |
| Source contract | `models/sources.yml`에 source/table/critical columns/test 명시 |
| Model contract | `models/schema.yml`에 grain, not_null, unique, accepted_values 등 명시 |
| Freshness | Bronze source는 가능한 한 `loaded_at_field: collected_at` 기준 freshness 명시 |
| Coverage | expected count/grid/page/request audit 같은 completeness test 명시 |
| Blast radius | source -> silver -> gold 영향 model/table 나열 |

예시:

```text
dbt parse --target dev
dbt run --target dev --select <changed models>
dbt test --target dev --select <changed models> <changed tests>
git diff --check
```

## PR 본문에 반드시 남길 것

- 연결 이슈
- 실행 환경
- source table과 target table
- event time과 ingest time
- dedup/grain 기준
- freshness/coverage 기준
- 실행한 test/command와 결과
- 미실행 검증과 이유
- downstream 영향(blast radius)
- prod 영향 여부
- secret scan 결과

## merge 차단 기준 초안

다음 중 하나라도 해당하면 바로 merge하지 않는다.

- 변경된 schema/source/model이 PR 본문에 설명되지 않음
- dbt/Python 검증이 없고 미실행 사유도 없음
- secret 원문 또는 `.env`가 포함됨
- prod bucket/schema/schedule 영향이 불명확함
- partial 수집, zero-row 정상 응답, 재시도 중복 적재 가능성을 검토하지 않음
- 다른 도메인 파일 삭제/수정이 설명 없이 포함됨

## 예외 처리 기준

검증을 못 돌릴 수는 있다. 단, PR 본문에는 다음을 남긴다.

- 왜 못 돌렸는지
- 대신 무엇을 확인했는지
- 머지 전 누가 어느 환경에서 확인해야 하는지
- 실패 시 rollback 또는 후속 조치가 무엇인지

## 후속 자동화 후보

- repo별 GitHub Actions로 `git diff --check`, secret pattern scan 실행
- ASAC-DAG: changed domain 기준 `pytest`/`compileall`
- ASAC-DBT: changed domain 기준 `dbt parse`/`dbt test`
- PR comment bot으로 changed source/model/table 목록 자동 작성
