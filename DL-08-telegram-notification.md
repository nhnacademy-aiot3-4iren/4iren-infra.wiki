# DL-08. 알림은 필요한 순간에만, 알림 실패가 배포를 막지 않게

## 배경 / 문제
9명이 12개 저장소에서 동시에 작업하다 보니, PR이 올라왔는지 · 배포가 성공했는지를 GitHub에 들어가 일일이 확인해야 했습니다.
처음 PR 알림을 붙였을 때는 PR 검사가 도는 모든 순간(커밋을 올릴 때 `synchronize` 포함)에 알림이 와서 정작 중요한 알림이 묻혔고, 텔레그램 전송이 실패하면 PR 검사 전체가 실패로 표시되는 문제도 있었습니다.

## 결정
- **PR 알림은 두 순간에만**: PR이 처음 생성됐을 때(`opened`)와 리뷰어가 지정됐을 때(`review_requested`). 둘을 다른 메시지로 나눠, 리뷰 요청 알림에는 지정된 리뷰어를 표시
- **배포 결과는 항상**: `notify` job을 `if: always()`로 두어, 빌드나 배포가 실패해도 빌드 · 배포 결과와 커밋 메시지를 알림
- **알림 실패는 무시**: PR 알림 단계에 `continue-on-error: true`를 걸어(auth · account · core · recommendation 적용), 텔레그램 전송이 실패해도 PR 품질 검사가 계속 진행되게 함 (배포 결과 알림은 배포가 끝난 뒤 별도 job으로 보내므로 배포 자체에는 영향이 없음)

## 결과
- 팀 채팅방에서 PR 생성 · 리뷰 요청 · 배포 성공/실패를 바로 확인
- 커밋마다 오던 알림이 사라져 알림 피로가 줄어듦
- 텔레그램 쪽 문제로 PR 검사가 실패로 표시되는 일이 없어짐

## 트레이드오프
- (단점) 배포 실패 알림에는 "실패"만 있고 원인은 Actions 로그를 열어야 알 수 있음 → [TS-05](./TS-05-deploy-failure-analysis)의 개선 과제
- (장점) 꼭 봐야 하는 이벤트만 알림

## 근거
- 템플릿: [`deploy/workflows/pr-check.yml`](https://github.com/nhnacademy-aiot3-4iren/4iren-infra/blob/main/deploy/workflows/pr-check.yml), [`deploy/workflows/deploy.yml`](https://github.com/nhnacademy-aiot3-4iren/4iren-infra/blob/main/deploy/workflows/deploy.yml)
- 커밋: eureka 2026-07-22 "pr시, 텔레그램 알람 추가" · config 07-23 "telegram PR 알람 조건 추가" · auth 09-08 "텔레그램 실패해도 계속 진행" · auth 09-10 "pr 생성 & 리뷰어 지정 알림 분기"
