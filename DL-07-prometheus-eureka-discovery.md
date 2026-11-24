# DL-07. Prometheus 수집 대상을 Eureka에서 자동으로

## 배경 / 문제
앱 컨테이너가 23개이고, 배포 때마다 다시 만들어집니다.
Prometheus에 수집 대상을 `static_configs`로 하나씩 적으면 서비스를 추가하거나 대수를 바꿀 때마다 Prometheus 설정을 고쳐야 합니다.

## 대안
| 대안 | 장점 | 단점 |
|---|---|---|
| `static_configs`에 23개 대상 나열 | 단순, 명확 | 서비스 추가 · 변경 때마다 수정 |
| Docker 서비스 디스커버리 | 컨테이너 단위 탐색 | Docker 소켓 노출 필요, 앱이 아닌 컨테이너도 섞임 |
| **`eureka_sd_configs`** | 이미 Eureka에 등록된 앱만 자동 수집 | Eureka에 등록되지 않은 컨테이너는 수집 안 됨 |

## 결정
모든 앱이 이미 Eureka에 등록되므로, Prometheus가 Eureka에서 서비스 목록을 받아 수집하도록 했습니다.

- `eureka_sd_configs`로 Eureka 레지스트리를 조회
- `relabel_configs`로 수집 경로를 Spring Boot 기본 경로 `/actuator/prometheus`로 고정
- Eureka 앱 이름을 `application` 라벨, 인스턴스 ID를 `instance` 라벨로 붙여 Grafana에서 서비스별로 묶어 보기 쉽게 함
- 수집 주기 15초

## 결과
- 서비스 추가 · 증설 · 재배포 때 Prometheus 설정을 고치지 않음
- Grafana에서 서비스 이름 단위로 JVM 지표 등을 바로 볼 수 있음

## 트레이드오프
- (단점) 현재 설정은 `team4-eureka-1` 한 곳만 바라봄. eureka-1이 내려가면 수집 대상 갱신이 멈춤 → eureka-2도 함께 지정하는 것이 개선 과제
- (단점) Eureka에 등록하지 않는 컨테이너(Nginx 등)는 이 방식으로 수집되지 않음
- (장점) 앱 지표 수집이 배포 · 확장과 분리됨

## 근거
- [`infra/monitoring/prometheus.yml`](https://github.com/nhnacademy-aiot3-4iren/4iren-infra/blob/main/infra/monitoring/prometheus.yml)
- 서비스별 Prometheus 설정 커밋: gateway(2026-08-21), config(09-02), rule-engine(09-07) "프로메테우스 설정/의존성 추가"
