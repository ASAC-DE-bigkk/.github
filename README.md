# .github — 공통 파일

ASAC-DE-bigkk 조직의 **기본(default) 커뮤니티 파일** 저장소.
여기 둔 파일은 자체 파일이 없는 조직 내 모든 repo에 자동 적용됩니다.

## 현재 제공
- `.github/ISSUE_TEMPLATE/` — 이슈 템플릿 3종
  - 🐛 버그 신고 (`bug_report.yml`)
  - ✨ 기능 제안 (`feature_request.yml`)
  - 📥 데이터 적재 요청 (`data-ingestion.yml`)
- `.github/PULL_REQUEST_TEMPLATE.md` — 조직 공용 PR 템플릿
- `docs/contract_pr_gate.md` — schema/test/blast radius PR gate 초안

> 특정 repo가 자체 `.github/ISSUE_TEMPLATE/` 또는 PR 템플릿을 가지면 그 repo에서는 자체 템플릿이 우선합니다.
