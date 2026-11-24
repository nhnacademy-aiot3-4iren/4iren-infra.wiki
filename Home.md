# 4iren Infra

이 위키는 `4iren` 프로젝트에서 **인프라와 CI/CD**를 담당하면서,
12개 마이크로서비스를 **한 대의 서버 위에서 끊기지 않게 배포하고 운영하기 위해** 어떤 구조를 만들었고
왜 그 기술을 골랐는지, 운영 중에 어떤 문제를 만나 어떻게 해결했는지를 기록한 문서입니다.

> 목표: "Docker로 띄웠다"보다, **배포 중에도 서비스가 멈추지 않는 구조**와
> **실패해도 기존 서버를 지키는 배포 파이프라인**을 보여주는 것

---

## 한눈에 보기

| 항목 | 내용 |
|---|---|
| 서비스 | 12개 (front, gateway, eureka, config, auth, account, core, recommendation, notification, payment, rule-engine, processing) |
| 컨테이너 | 서비스당 2대 (processing만 1대) → 앱 컨테이너 23개 + 인프라 컨테이너 6개 |
| 외부 진입 | Cloudflare → Cloudflare Tunnel → Nginx → front |
| 배포 | GitHub Actions + GHCR + Self-hosted Runner, 헬스체크 기반 롤링 배포 |
| 품질 검사 | PR마다 SonarQube 분석 + JaCoCo 커버리지 리포트 (6개 서비스는 main PR에서 60% 미만이면 실패) |
| 관측 | Prometheus(Eureka 자동 탐색) · Grafana · Filebeat → Elasticsearch · Zipkin |
| 운영 도구 접근 | Cloudflare Access + GitHub 로그인 (조직 멤버만) |
| 배포 결과 | 프로젝트 기간 배포 288회 중 265회 성공 (실패는 헬스체크에서 멈춰 기존 서버 유지) |

---

## 목차

1. [Architecture](./Architecture): 요청 흐름, 컨테이너 배치, 서비스 탐색·설정 관리, 관측 구조
2. [CI/CD Pipeline](./CI-CD-Pipeline): PR 품질 검사부터 무중단 롤링 배포까지
3. [Decision Log](./Decision-Log): 기술 선택과 설계 결정의 이유
    - [DL-01. Cloudflare Tunnel로 외부 진입 (인바운드 포트 0)](./DL-01-cloudflare-tunnel)
    - [DL-02. Nginx는 외부 진입점만, 내부 호출은 Eureka 이름 기반으로](./DL-02-nginx-edge-eureka-internal)
    - [DL-03. 서비스당 2대 + 헬스체크 기반 롤링 배포](./DL-03-rolling-deploy-with-healthcheck)
    - [DL-04. 빌드는 GitHub 호스티드 러너, 배포는 Self-hosted 러너](./DL-04-hosted-build-self-hosted-deploy)
    - [DL-05. 커버리지 게이트를 한 번에 켜지 않고 단계적으로](./DL-05-staged-quality-gate)
    - [DL-06. Eureka · Config 이중화와 설정 중앙 관리](./DL-06-eureka-config-redundancy)
    - [DL-07. Prometheus 수집 대상을 Eureka에서 자동으로](./DL-07-prometheus-eureka-discovery)
    - [DL-08. 알림은 필요한 순간에만, 알림 실패가 배포를 막지 않게](./DL-08-telegram-notification)
    - [DL-09. 운영 도구는 Cloudflare Access로 팀원만](./DL-09-cloudflare-access-ops-tools)
4. [Troubleshooting](./Troubleshooting): 운영 중 만난 문제와 해결
    - [TS-01. 헬스체크가 Gateway 인증 필터에 막혀 배포 실패](./TS-01-healthcheck-blocked-by-jwt-filter)
    - [TS-02. 배포 직후 front 요청 실패 (Nginx 라우팅)](./TS-02-traffic-loss-after-deploy)
    - [TS-03. Eureka 헬스체크 포트 불일치](./TS-03-eureka-healthcheck-port)
    - [TS-04. 1대짜리 서비스의 배포 스크립트 하드코딩](./TS-04-single-instance-deploy-script)
    - [TS-05. 배포 실패 원인 분석과 남은 과제](./TS-05-deploy-failure-analysis)
5. [Tech Stack](./Tech-Stack): 사용 기술과 각 기술의 역할

---

## 핵심 결정 요약
- **인바운드 포트를 열지 않는다**: Cloudflare Tunnel이 서버 안에서 바깥으로 연결 → 서버 IP 비공개, HTTPS는 Cloudflare가 처리
- **운영 도구는 팀원만**: Grafana · Prometheus · Eureka · Swagger · Zipkin을 Cloudflare Access + GitHub 로그인으로 한 번에 보호
- **실패한 배포는 기존 서버를 건드리지 않는다**: 1번 컨테이너가 헬스체크를 통과해야 2번을 교체
- **빌드와 배포를 나눈다**: 무거운 빌드는 GitHub 클라우드에서, 배포만 우리 서버에서
- **품질 기준은 단계적으로 강제한다**: 리포트부터 보여주고, 테스트가 갖춰진 서비스부터 60% 게이트 적용

➡️ 자세한 내용은 [Decision Log](./Decision-Log)와 [Troubleshooting](./Troubleshooting)에서 확인할 수 있습니다.

---

## 관련 링크
- [4iren-infra](https://github.com/nhnacademy-aiot3-4iren/4iren-infra): 인프라 설정 파일 (docker compose, nginx, prometheus, filebeat, 워크플로 템플릿)
- [4iren Organization](https://github.com/nhnacademy-aiot3-4iren): 서비스별 저장소
- [4iren 팀 위키](https://github.com/nhnacademy-aiot3-4iren/4iren-wiki/wiki): 서비스별 세부 기능
