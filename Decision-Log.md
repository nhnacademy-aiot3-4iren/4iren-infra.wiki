# Decision Log

4iren 인프라를 만들면서 **보안 · 무중단 · 운영 부담**을 기준으로 내린 결정들을 기록합니다.
각 문서는 **배경 → 대안 → 결정 → 결과 → 트레이드오프 → 근거(설정 · 커밋)** 순서로 정리했습니다.

## 목록
- [DL-01. Cloudflare Tunnel로 외부 진입 (인바운드 포트 0)](./DL-01-cloudflare-tunnel)
- [DL-02. Nginx는 외부 진입점만, 내부 호출은 Eureka 이름 기반으로](./DL-02-nginx-edge-eureka-internal)
- [DL-03. 서비스당 2대 + 헬스체크 기반 롤링 배포](./DL-03-rolling-deploy-with-healthcheck)
- [DL-04. 빌드는 GitHub 호스티드 러너, 배포는 Self-hosted 러너](./DL-04-hosted-build-self-hosted-deploy)
- [DL-05. 커버리지 게이트를 한 번에 켜지 않고 단계적으로](./DL-05-staged-quality-gate)
- [DL-06. Eureka · Config 이중화와 설정 중앙 관리](./DL-06-eureka-config-redundancy)
- [DL-07. Prometheus 수집 대상을 Eureka에서 자동으로](./DL-07-prometheus-eureka-discovery)
- [DL-08. 알림은 필요한 순간에만, 알림 실패가 배포를 막지 않게](./DL-08-telegram-notification)
- [DL-09. 운영 도구는 Cloudflare Access로 팀원만](./DL-09-cloudflare-access-ops-tools)

## 공통 원칙
- **밖에서 들어오는 길은 하나로**: 외부 요청은 Cloudflare → Nginx → front 한 경로로만 들어온다.
- **배포가 실패해도 서비스는 살아 있게**: 새 버전이 정상임을 확인하기 전에는 기존 버전을 내리지 않는다.
- **사람이 손으로 고치는 설정을 줄인다**: 주소는 Eureka로, 설정은 Config로, 수집 대상은 자동 탐색으로.
- **팀이 따라올 수 있는 속도로 기준을 올린다**: 강제 전에 먼저 보이게 만든다.
