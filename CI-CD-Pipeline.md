# CI/CD Pipeline

12개 서비스 저장소에 같은 구조의 워크플로 2개를 템플릿으로 넣었습니다.
템플릿 원본은 [4iren-infra/deploy/workflows](https://github.com/nhnacademy-aiot3-4iren/4iren-infra/tree/main/deploy/workflows)에 있습니다.

- `pr-check.yml`: PR이 열리거나 코드가 바뀔 때 빌드 · 테스트 · SonarQube 분석 · 커버리지 리포트
- `deploy.yml`: main에 머지되면 이미지 빌드 → GHCR 업로드 → 서버에서 롤링 배포 → 텔레그램 알림

![CI/CD 흐름](https://github.com/nhnacademy-aiot3-4iren/4iren-infra/blob/main/img/4iren-infra-architecture.png?raw=true)

---

## 1) PR 품질 검사 (`pr-check.yml`)

```mermaid
flowchart LR
  PR[PR 생성 · 수정 · 리뷰어 지정<br/>main / develop 대상] --> T{생성 또는<br/>리뷰어 지정?}
  T -->|예| TG[텔레그램 알림]
  PR --> B[mvn clean verify<br/>+ SonarQube 분석<br/>실패 시 3회 재시도]
  B --> J[jacoco.xml에서<br/>라인 커버리지 추출]
  J --> OK{결과}
  OK -->|성공| C1[PR 댓글: 통과 + 커버리지 % + 리포트 링크]
  OK -->|실패| C2[PR 댓글: 실패 + 커버리지 % + 원인 가이드]
```

- **트리거**: `opened`, `synchronize`, `review_requested` · 대상 브랜치 `main`, `develop`
- **댓글은 하나만**: `sticky-pull-request-comment`로 같은 헤더의 댓글을 지우고 다시 써서, PR에 검사 댓글이 쌓이지 않게 했습니다.
- **실패 가이드**: 실패 댓글에 흔한 원인 3가지(전체 커버리지 60% 미달 / 새 코드 커버리지 80% 미달 / 컴파일·테스트 에러)를 적어, 로그를 열기 전에 방향을 잡을 수 있게 했습니다.
- **커버리지 강제 범위**: 아래 표처럼 서비스마다 다릅니다. 이유는 [DL-05](./DL-05-staged-quality-gate)에 있습니다.

| 서비스 | SonarQube 분석 | main PR에서 JaCoCo 60% 강제 |
|---|---|---|
| account, auth, core, recommendation, rule-engine, processing | O | **O (미달 시 PR 실패)** |
| front, gateway, eureka, notification, payment | O | 리포트만 |
| config | - (텔레그램 알림만) | - |

> SonarQube 품질 게이트(`sonar.qualitygate.wait`)는 모든 서비스에서 기다리지 않도록 두었습니다. SonarQube 결과는 리포트로 보고, PR을 막는 기준은 JaCoCo 하나로 정했습니다.

---

## 2) 배포 (`deploy.yml`)

```mermaid
sequenceDiagram
  participant GH as GitHub 호스티드 러너
  participant R as GHCR
  participant SH as Self-hosted 러너 (우리 서버)
  participant N as Nginx
  participant TG as 텔레그램

  Note over GH: main push
  GH->>GH: mvn clean package (실패 시 3회 재시도)
  GH->>R: docker build & push (:latest)
  SH->>R: docker pull
  SH->>SH: 1번 컨테이너 교체 (--no-deps)
  SH->>SH: 30초 대기 → /actuator/health 최대 20회 (5초 간격)
  alt 1번 UP 아님
    SH-->>TG: 배포 중단 (2번은 기존 버전 그대로)
  else 1번 UP
    SH->>N: nginx -s reload
    SH->>SH: 2번 컨테이너 교체 → 30초 대기 → 헬스체크
    SH->>N: nginx -s reload
  end
  SH-->>TG: 빌드 · 배포 결과 알림 (실패해도 항상 전송)
```

- **빌드와 배포 분리**: 빌드는 GitHub 클라우드 러너에서, 배포만 서버 안의 Self-hosted 러너에서 합니다. → [DL-04](./DL-04-hosted-build-self-hosted-deploy)
- **롤링 배포**: 1번이 헬스체크를 통과해야 2번을 교체합니다. 1번이 실패하면 거기서 멈추기 때문에 2번은 기존 버전으로 계속 요청을 받습니다. → [DL-03](./DL-03-rolling-deploy-with-healthcheck)
- **`--no-deps`**: 교체하는 컨테이너만 다시 만들고, `depends_on`으로 엮인 config · eureka는 건드리지 않습니다.
- **헬스체크 위치**: `docker exec <컨테이너> wget localhost:<포트>/actuator/health`로 컨테이너 안에서 직접 확인합니다. 그래서 애플리케이션의 보안 설정이 헬스체크 경로를 막으면 배포가 실패합니다. → [TS-01](./TS-01-healthcheck-blocked-by-jwt-filter)
- **Nginx reload**: 컨테이너를 교체할 때마다 Nginx 라우팅을 갱신합니다. → [TS-02](./TS-02-traffic-loss-after-deploy)
- **예외**: processing은 1대라 롤링 없이 `processing-1`만 교체합니다. → [TS-04](./TS-04-single-instance-deploy-script)

---

## 3) 일시적인 실패를 흡수하는 장치

- Maven 빌드와 SonarQube 분석 단계에 `nick-fields/retry`로 **최대 3회 재시도(5초 간격, 10분 제한)** 를 걸었습니다. 코드 문제가 아닌 일시적인 실패로 PR 검사나 배포가 깨지는 일을 줄이기 위해서입니다.
- PR 텔레그램 알림 단계는 실패해도 품질 검사가 계속 진행되게 했습니다(`continue-on-error`). → [DL-08](./DL-08-telegram-notification)

---

## 4) 배포 결과

- 프로젝트 기간 배포 **288회 중 265회 성공**
- 실패한 배포 대부분은 헬스체크에서 멈춰 **기존 서버가 그대로 요청을 받았습니다**. 실패 내역 분석은 [TS-05](./TS-05-deploy-failure-analysis)에 있습니다.
