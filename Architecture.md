# Architecture

4iren 인프라는 크게 4개의 흐름으로 나뉩니다.

- **요청 흐름**: 사용자 요청이 Cloudflare → Nginx → front → gateway → 각 서비스로 들어오는 길
- **서비스 탐색 · 설정 흐름**: 서비스가 Eureka에 자기 위치를 등록하고, Config 서버에서 설정을 받아오는 흐름
- **배포 흐름**: PR 품질 검사 → 이미지 빌드 → 롤링 배포 ([CI/CD Pipeline](./CI-CD-Pipeline)에서 자세히)
- **관측 흐름**: 지표(Prometheus), 로그(Filebeat → Elasticsearch), 추적(Zipkin)

모든 컨테이너는 한 대의 서버에서 `team4-aiot-network`라는 Docker 네트워크 하나로 묶여 있고,
서로를 IP가 아니라 **컨테이너 이름**으로 부릅니다.

---

## 1) 요청 흐름

```mermaid
flowchart LR
  U[사용자] -->|HTTPS| CF[Cloudflare<br/>DNS · TLS · DDoS 방어]
  CF -->|Tunnel| TN[cloudflared<br/>team4-tunnel]
  TN -->|HTTP 80| NG[Nginx<br/>least_conn]
  NG -->|/| F[front-1 / front-2]
  NG -->|/telegram/| NT[notification-1 / 2]
  F -->|Feign · 서비스 이름| GW[gateway-1 / gateway-2]
  GW -->|lb://서비스 이름| SVC[auth · account · core<br/>recommendation · payment<br/>notification · rule-engine · processing]
  OPS[팀원] -->|grafana · prometheus · eureka<br/>swagger · zipkin .4iren.site| AC{Cloudflare Access<br/>GitHub 로그인}
  AC --> TN
  TN -.->|운영 도구는 Nginx를 거치지 않음| TOOLS[grafana · prometheus · eureka-1<br/>gateway-1 Swagger · zipkin]
```

- 사용자는 Cloudflare와만 통신합니다. 서버의 실제 IP와 포트는 밖으로 드러나지 않습니다.
- `cloudflared` 컨테이너가 **서버 안에서 Cloudflare로 나가는 연결(Tunnel)** 을 맺고, 그 연결로 요청을 받아 Nginx 80번 포트로 넘깁니다. 그래서 서버는 인바운드 포트를 하나도 열지 않습니다. → [DL-01](./DL-01-cloudflare-tunnel)
- Nginx의 upstream은 **front와 notification(텔레그램 웹훅)** 두 개뿐입니다. 내부 서비스끼리는 Nginx를 거치지 않고 Eureka에서 이름으로 찾아 호출합니다. → [DL-02](./DL-02-nginx-edge-eureka-internal)
- front는 Feign으로 `4iren-gateway`를 부르고, gateway는 `lb://4iren-auth` 같은 라우트로 각 서비스에 요청을 나눕니다. 인증(JWT 검증)은 gateway에서 처리합니다.
- 운영 도구(Grafana · Prometheus · Eureka · Swagger · Zipkin)는 같은 터널에 주소를 따로 두고 각 컨테이너로 바로 연결합니다. 이 주소들은 **Cloudflare Access**로 묶어 GitHub 로그인을 거친 팀원만 들어올 수 있습니다. → [DL-09](./DL-09-cloudflare-access-ops-tools)

---

## 2) 컨테이너 배치

```mermaid
flowchart TB
  subgraph INFRA[infra · docker-compose-infra.yml]
    direction LR
    NG[nginx] --- TN[cloudflared] --- PR[prometheus] --- GF[grafana] --- FB[filebeat] --- ZK[zipkin]
  end
  subgraph APP[app · docker-compose.yml]
    direction LR
    EU[eureka 1·2] --- CFG[config 1·2]
    FR[front 1·2] --- GW[gateway 1·2]
    SV[auth · account · core · recommendation<br/>notification · payment · rule-engine 각 1·2]
    PC[processing 1]
  end
  INFRA ---|team4-aiot-network| APP
```

| 구분 | 컨테이너 | 대수 |
|---|---|---|
| 진입 | nginx, cloudflared | 1씩 |
| 서비스 탐색 · 설정 | eureka, config | 2씩 (이중화) |
| 앱 | front, gateway, auth, account, core, recommendation, notification, payment, rule-engine | 2씩 |
| 앱 | processing | 1 |
| 관측 | prometheus, grafana, filebeat, zipkin | 1씩 |

- 인프라(`/infra`)와 앱(`/app`)을 서로 다른 compose 파일로 나눴습니다. 앱을 여러 번 다시 배포해도 Nginx·모니터링은 그대로 둘 수 있습니다.
- 공통 설정(네트워크, 재시작 정책, 로그 회전 `max-size 10m · max-file 3`)은 YAML 앵커(`x-common-template`)로 한 곳에 모았습니다.
- 앱 서비스는 `depends_on`으로 config·eureka가 먼저 뜨도록 순서를 정했습니다.
- 이미지는 모두 GHCR(`ghcr.io/.../team4-<서비스>:latest`)에서 받아옵니다.

---

## 3) 서비스 탐색 · 설정 흐름

```mermaid
sequenceDiagram
  participant S as 서비스 (예: auth-1)
  participant C as Config 1/2
  participant E as Eureka 1/2
  participant G as Gateway

  S->>C: 기동 시 설정 요청 (공통 설정 + 서비스 설정)
  C-->>S: Git 저장소의 설정 ({cipher} 값은 복호화해서 전달)
  S->>E: 내 이름 · 위치 등록 (4iren-auth)
  E-->>E: eureka-1 ↔ eureka-2 레지스트리 복제
  G->>E: 4iren-auth 위치 조회
  E-->>G: auth-1, auth-2 주소
  G->>S: lb://4iren-auth 로 요청 분산
```

- **Config 서버**: 여러 서비스가 함께 쓰는 값(DB, Eureka 주소, 로그 패턴, 추적 설정 등)을 Git 저장소 하나에서 관리합니다. 민감한 값은 `{cipher}`로 암호화해 두고, Config 서버가 복호화해서 내려줍니다. → [DL-06](./DL-06-eureka-config-redundancy)
- **Eureka**: 서비스가 뜰 때 자기 위치를 등록하고, 호출하는 쪽은 IP 대신 서비스 이름으로 찾습니다. 컨테이너가 다시 만들어져 IP가 바뀌어도 설정을 고칠 필요가 없습니다.
- 두 서버 모두 2대씩 띄우고, Eureka는 서로를 `defaultZone`으로 바라보게 해 레지스트리를 복제합니다.

---

## 4) 관측 흐름

```mermaid
flowchart LR
  subgraph APPS[앱 컨테이너 23개]
    A1[/actuator/prometheus/]
    A2[컨테이너 로그]
    A3[추적 정보]
  end
  E[(Eureka)] -->|eureka_sd_configs| P[Prometheus]
  A1 -->|15초마다 수집| P --> G[Grafana]
  A2 -->|autodiscover 'team4' 컨테이너| F[Filebeat] --> ES[(Elasticsearch<br/>4iren-v2-log-날짜)]
  A3 --> Z[Zipkin]
```

- **지표**: Prometheus가 Eureka에서 서비스 목록을 받아 `/actuator/prometheus`를 15초마다 수집합니다. 서비스나 인스턴스가 늘어도 Prometheus 설정을 고치지 않습니다. → [DL-07](./DL-07-prometheus-eureka-discovery)
- **로그**: Filebeat가 Docker 컨테이너 중 이름에 `team4`가 들어간 것을 자동으로 찾아, 날짜별 인덱스(`4iren-v2-log-yyyy.MM.dd`)로 Elasticsearch에 보냅니다. Filebeat 자기 로그는 제외합니다.
- **추적**: Zipkin으로 서비스 간 호출을 추적합니다 (적용 범위는 일부 서비스).
- **접근 제한**: Grafana · Prometheus · Eureka · Swagger · Zipkin 주소는 Cloudflare Access 애플리케이션 하나로 묶어, GitHub 조직(`nhnacademy-aiot3-4iren`) 멤버 또는 지정한 이메일만 접근하게 했습니다. → [DL-09](./DL-09-cloudflare-access-ops-tools)
