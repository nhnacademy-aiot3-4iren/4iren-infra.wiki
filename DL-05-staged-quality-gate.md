# DL-05. 커버리지 게이트를 한 번에 켜지 않고 단계적으로

## 배경 / 문제
PR마다 테스트와 커버리지를 확인하는 품질 게이트를 넣고 싶었습니다.
하지만 프로젝트 초반에는 서비스마다 테스트 코드 양이 크게 달랐고, 처음부터 "커버리지 60% 미만이면 PR 실패"를 켜면 기능 개발 자체가 막히는 상황이었습니다.

## 대안
| 대안 | 장점 | 단점 |
|---|---|---|
| 처음부터 전 서비스에 강제 | 기준이 명확 | 테스트가 없는 서비스는 머지가 막혀 일정 지연 |
| 리포트만 보여주고 강제하지 않음 | 개발 속도 유지 | 커버리지가 오르지 않음 |
| **리포트로 먼저 보이게 → 테스트가 갖춰진 서비스부터 강제** | 팀이 따라올 수 있는 속도로 기준 상향 | 서비스마다 기준이 다름 |

## 결정
세 단계로 적용했습니다.

1. **분석 붙이기 (7월 말)**: 모든 서비스 PR에 SonarQube 분석과 JaCoCo 커버리지 추출을 넣고, 결과를 PR 댓글로 보여줌
2. **강제는 잠시 끔 (8월 초)**: 테스트가 부족한 서비스에서 PR이 계속 막혀 JaCoCo 강제를 임시로 끔
3. **갖춰진 서비스부터 강제 (9월 초)**: 테스트를 채운 서비스부터 main 대상 PR에 `-Djacoco.haltOnFailure=true`(60%)를 켬

| 시점 | 내용 | 근거 커밋 |
|---|---|---|
| 2026-07-29 ~ 07-31 | SonarQube 분석, 커버리지 표시, PR 댓글 | eureka · account · recommendation "sonarqube 검사 추가", "coverage 추가" |
| 2026-08-05 ~ 08-11 | JaCoCo 강제 임시 해제 | auth "jacoco 커버리지 검사 임시 제거", core "커버리지 검사 옵션 일단 꺼놓기" |
| 2026-09-07 ~ 09-08 | main PR에서 60% 강제 | rule-engine · account · auth · core "jacoco 커버리지 검사 활성화" |

develop 대상 PR은 끝까지 리포트만 남기고, main 대상 PR에서만 강제했습니다.
SonarQube 품질 게이트는 PR을 막지 않고 리포트로만 쓰고, PR을 막는 기준은 JaCoCo 하나로 정했습니다.

## 결과
- 최종적으로 6개 서비스(account, auth, core, recommendation, rule-engine, processing)가 main PR에서 60% 미만이면 실패
- 나머지 서비스(front, gateway, eureka, notification, payment)는 리포트만 남김
- PR 댓글에 커버리지 %와 실패 원인 가이드가 바로 보여, 로그를 열지 않고도 무엇을 고쳐야 하는지 알 수 있음

## 트레이드오프
- (단점) 서비스마다 기준이 달라 "모든 서비스 60% 이상"이라고는 말할 수 없음
- (단점) SonarQube 신규 코드 기준(80%)은 강제하지 않음
- (장점) 개발 속도를 막지 않으면서 테스트를 채운 서비스부터 기준을 올림

## 근거
- PR 검사 템플릿: [`deploy/workflows/pr-check.yml`](https://github.com/nhnacademy-aiot3-4iren/4iren-infra/blob/main/deploy/workflows/pr-check.yml)
- 서비스별 적용 현황: [CI/CD Pipeline](./CI-CD-Pipeline) 표
