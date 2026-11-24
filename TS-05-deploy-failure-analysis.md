# TS-05. 배포 실패 원인 분석과 남은 과제

## 배경
배포가 실패하면 텔레그램으로 "실패" 알림은 오지만, **왜** 실패했는지는 GitHub Actions 로그를 열어 봐야 알 수 있었습니다.
프로젝트가 끝난 뒤 배포 기록 전체를 다시 분류해, 어떤 실패가 있었고 안전장치가 제대로 동작했는지 확인했습니다.

- 분석 시점: 2026-11-18, GitHub Actions 배포(main push) 실행 기록 기준
- 7월 초반 실행 로그는 보존 기간이 지나 열람할 수 없어, 단계 이름 · 시기 · 이후 수정 커밋으로 추정한 부분이 있습니다.

## 실패 분류 (조회된 21건)

| 분류 | 건수 | 내용 |
|---|---|---|
| 헬스체크 실패 → 배포 중단 | 11 | core 2, front 1, gateway 2, eureka 1, auth 1, notification 3, rule-engine 1. 새 버전이 정상 기동하지 못함(설정 · 환경변수 · 외부 연결 등) |
| 초기 구축기 deploy 단계 실패 | 6 | eureka 3, recommendation 3 (2026-07-09 ~ 07-14 파이프라인 셋업 시행착오) |
| 빌드 · 이미지 단계 실패 | 3 | payment 최초 배포 Dockerfile 누락(08-27), front(07-13) · recommendation(07-14) 초기 구축기 |
| 배포 스크립트 오류 | 1 | processing 서비스명 하드코딩 → [TS-04](./TS-04-single-instance-deploy-script) |

## 확인한 것
1. **실패는 초기 구축기와 신규 서비스의 첫 배포에 몰려 있었다.** 파이프라인이 자리 잡은 뒤에는 실패가 줄었다.
2. **헬스체크 실패 11건은 모두 1번 컨테이너에서 멈췄다.** 2번은 기존 버전으로 계속 요청을 받아, 배포 실패가 서비스 장애로 이어진 경우는 없었다. 안전장치가 의도대로 동작했다. → [DL-03](./DL-03-rolling-deploy-with-healthcheck)
3. 그중 gateway 2건은 원인이 배포 스크립트가 아니라 애플리케이션 보안 설정이었다. → [TS-01](./TS-01-healthcheck-blocked-by-jwt-filter)

## 남은 과제 (개선하고 싶은 점)
| 문제 | 개선 방향 |
|---|---|
| 실패해도 컨테이너 로그가 Actions에 남지 않아 원인 파악이 늦음 | 헬스체크 실패 시 `/actuator/health` 상세 응답과 `docker logs --tail 50`을 출력하고, 텔레그램 알림에 실패 단계를 함께 보냄. notification에서 한 번 넣었지만(2026-08-25) 이후 수정에서 빠져, 지금은 어느 서비스에도 없음 |
| 서비스명 · 포트가 스크립트에 하드코딩 | 대수 · 포트를 워크플로 `env`로 빼서 템플릿 하나로 관리 ([TS-03](./TS-03-eureka-healthcheck-port), [TS-04](./TS-04-single-instance-deploy-script)) |
| 이미지가 `:latest` 하나 | 커밋 SHA 태그를 함께 올려, 문제가 생기면 이전 이미지로 바로 되돌릴 수 있게 |
| 1번이 실패하면 1대로만 운영 | 실패 알림에 "현재 1대 운영 중"을 표시하고, 1번 컨테이너를 이전 이미지로 자동 복구 |
| Prometheus가 eureka-1만 바라봄 | eureka-2도 함께 지정 ([DL-07](./DL-07-prometheus-eureka-discovery)) |
| Nginx가 받는 사용자 IP가 터널 컨테이너 IP | Cloudflare가 붙여 주는 `CF-Connecting-IP` 헤더로 실제 IP 전달 |

## 근거
- 배포 실행 기록: 각 서비스 저장소의 Actions 탭 (`*CI/CD` 워크플로)
- 실패 로그 확인: core · front · gateway · notification ("1번 서버 구동 실패! 배포를 중단합니다")
- 실패 로그 출력 시도: `4iren-notification-service` 5305f01 (2026-08-25) "fix: 무중단 배포 실패 원인 출력"
