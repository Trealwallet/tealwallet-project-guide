# Changelog

Only verified public events are recorded here. A local candidate is not described as a release until its publication is confirmed.

## R71 — 3 December 2026 — Review preview

- Published the existing review preview; the production site was not changed.
- The R71 preview contained the same files as R70, so this publication did not introduce a new feature set.
- Scope: consumer website and read-only sample journeys. This was a limited review preview, not a commercial launch.
- Checks: 75 public HTTP assertions passed. Three inquiry-boundary requests were denied separately. The 75 checked responses had no Set-Cookie header.
- Not covered by those checks: browser visual review, real wallet use, repair intake or write flows, physical-device behavior, heat, battery, or commercial acceptance.

### 한국어 요약

- 검수용 미리보기를 공개했습니다. 운영 사이트는 변경하지 않았습니다.
- R71은 R70과 같은 파일을 담았으므로, 이번 공개 자체로 새 기능이 추가된 것은 아닙니다.
- 범위는 일반 웹 화면과 읽기 전용 예시 흐름입니다. 상용 출시가 아닙니다.
- 공개 HTTP 검사 75건을 확인했고, 문의 경계 요청 3건은 별도로 거절됐습니다. 확인한 75개 응답에는 Set-Cookie가 없었습니다.
- 이 검사로 브라우저 화면, 실제 지갑 사용, 수리 접수·저장, 실기기, 발열·배터리, 상용 인수는 확인되지 않았습니다.

## Reporting rule

Each future note will identify the public version, what changed, the checks that support the claim, and what remains outside that check. Source code, secrets, customer data, private test evidence, and large build artifacts do not belong in this repository.
