# Tech Stack

각 기술이 4iren 인프라에서 맡은 역할과, 그 기술을 고른 이유입니다.

## 진입 · 네트워크
| 기술 | 역할 | 선택 이유 |
|---|---|---|
| **Cloudflare** (DNS · Tunnel · Access) | 사용자가 가장 먼저 만나는 진입점. 도메인 연결, HTTPS, 터널로 서버까지 전달, 운영 도구 GitHub 로그인 보호 | 무료 HTTPS(인증서 발급 · 갱신 불필요), 서버 IP 숨김, DDoS · 악성 봇 1차 차단, 인바운드 포트 없이 공개 → [DL-01](./DL-01-cloudflare-tunnel), 운영 도구는 Access로 팀원만 → [DL-09](./DL-09-cloudflare-access-ops-tools) |
| **Nginx** | 터널로 들어온 요청을 front · notification으로 분배하는 리버스 프록시 | 이벤트 기반이라 동시 접속에 강하고 가벼움. 내부 컨테이너를 밖에 직접 노출하지 않음. `least_conn` 분산과 장애 시 다른 서버로 재시도 → [DL-02](./DL-02-nginx-edge-eureka-internal) |
| **Docker Compose** | 앱 23개 · 인프라 6개 컨테이너를 파일로 정의하고 한 번에 실행 | 설정을 코드로 관리(IaC), 컨테이너 이름으로 통신하는 내부 네트워크 자동 구성, 누구나 명령 한 줄로 같은 환경 재현 |

## MSA 기반
| 기술 | 역할 | 선택 이유 |
|---|---|---|
| **Spring Cloud Netflix Eureka** | 서비스 등록 · 탐색 | 하드코딩된 IP 대신 서비스 이름으로 호출. 컨테이너가 다시 만들어져도 설정 수정 불필요 → [DL-06](./DL-06-eureka-config-redundancy) |
| **Spring Cloud Config** | 설정 중앙 관리 | 공통 값이 바뀔 때 모든 서비스를 고쳐 다시 배포하던 문제 해결. `{cipher}`로 민감 값 암호화 → [DL-06](./DL-06-eureka-config-redundancy) |
| **Spring Cloud Gateway** | API 진입점, JWT 인증, `lb://` 라우팅 | 인증을 한 곳에서 처리하고, Eureka와 연동해 서비스별로 요청 분산 |

## CI/CD · 품질
| 기술 | 역할 | 선택 이유 |
|---|---|---|
| **GitHub Actions** (호스티드 + Self-hosted 러너) | PR 검사, 이미지 빌드, 서버 배포 | 저장소와 바로 연결. 빌드는 GitHub 자원으로, 배포는 포트 개방 없이 서버 안 러너로 → [DL-04](./DL-04-hosted-build-self-hosted-deploy) |
| **GHCR** | Docker 이미지 저장소 | GitHub 권한 · 토큰을 그대로 사용, 별도 레지스트리 운영 불필요 |
| **SonarQube** | 정적 분석, 커버리지 리포트 | PR마다 코드 품질을 숫자로 확인 → [DL-05](./DL-05-staged-quality-gate) |
| **JaCoCo** | 라인 커버리지 측정, main PR 60% 게이트 | Maven 빌드에 바로 붙고, 결과(jacoco.xml)를 PR 댓글로 보여줄 수 있음 → [DL-05](./DL-05-staged-quality-gate) |
| **Telegram Bot** | PR 생성 · 리뷰 요청 · 배포 결과 알림 | 팀 채팅방에서 바로 확인 → [DL-08](./DL-08-telegram-notification) |

## 관측
| 기술 | 역할 | 선택 이유 |
|---|---|---|
| **Prometheus** | 지표 수집 (`/actuator/prometheus`, 15초) | Eureka 서비스 디스커버리 연동으로 수집 대상 자동 관리 → [DL-07](./DL-07-prometheus-eureka-discovery) |
| **Grafana** | 지표 대시보드 | Prometheus 데이터를 서비스별로 시각화 |
| **Filebeat → Elasticsearch** | 컨테이너 로그 통합 | `team4` 컨테이너를 자동으로 찾아 날짜별 인덱스로 수집, 여러 컨테이너 로그를 한 곳에서 검색 |
| **Zipkin** | 분산 추적 | 서비스 간 호출 경로 확인 (일부 서비스 적용) |
