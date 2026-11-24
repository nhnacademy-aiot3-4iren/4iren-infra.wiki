# DL-02. Nginx는 외부 진입점만, 내부 호출은 Eureka 이름 기반으로

## 배경 / 문제
12개 서비스가 각각 2대씩 떠 있어, 요청을 어떤 컨테이너로 보낼지 정해야 했습니다.
모든 서비스를 Nginx upstream에 적으면 컨테이너가 늘거나 바뀔 때마다 Nginx 설정을 고치고 다시 읽어야 합니다.

## 대안
| 대안 | 장점 | 단점 |
|---|---|---|
| 모든 서비스를 Nginx upstream으로 | 한 곳에서 라우팅 확인 | 서비스 추가 · 증설 때마다 Nginx 수정, 내부 호출도 Nginx를 거침 |
| **외부 진입만 Nginx, 내부는 Eureka + 클라이언트 로드밸런싱** | 서비스 추가 시 Nginx 수정 없음, IP 하드코딩 없음 | Eureka가 핵심 의존성이 됨 (→ [DL-06](./DL-06-eureka-config-redundancy)에서 이중화) |

## 결정
역할을 둘로 나눴습니다.

- **Nginx (외부 → 내부 경계)**: 외부에서 직접 받아야 하는 front와 텔레그램 웹훅(notification)만 upstream으로 두고, `least_conn`으로 연결 수가 적은 쪽에 보냄
- **Eureka (내부 ↔ 내부)**: front → gateway는 Feign `@FeignClient(name = "4iren-gateway")`, gateway → 각 서비스는 `lb://4iren-<서비스>` 라우트로 이름 기반 호출

Nginx에는 장애 대비 설정을 함께 넣었습니다.

- `max_fails=3 fail_timeout=10s`: 연속 3번 실패한 컨테이너는 10초 동안 제외
- `proxy_next_upstream error timeout ... http_502 http_503 http_504` + `tries 2`: 한쪽이 실패하면 다른 쪽으로 한 번 더 시도
- `X-Real-IP`, `X-Forwarded-For`, `X-Forwarded-Proto` 헤더 전달

## 결과
- 서비스를 추가하거나 대수를 바꿔도 Nginx 설정은 그대로 (front · notification 제외)
- 배포 중 한쪽 front가 내려가도 Nginx가 살아 있는 쪽으로 다시 보냄

## 트레이드오프
- (단점) 라우팅 정보가 Nginx · gateway 라우트 · Eureka 세 곳에 나뉘어 있어 처음 보는 사람이 흐름을 파악하기 어려움 → [Architecture](./Architecture)에 그림으로 정리
- (단점) Nginx는 기동 시점의 컨테이너 주소로 upstream을 잡기 때문에, 컨테이너를 다시 만들면 갱신이 필요 → [TS-02](./TS-02-traffic-loss-after-deploy)
- (장점) 내부 서비스 확장 · 교체가 Nginx와 분리됨

## 근거
- Nginx upstream: [`infra/nginx/4iren-site.conf`](https://github.com/nhnacademy-aiot3-4iren/4iren-infra/blob/main/infra/nginx/4iren-site.conf)
- front → gateway Feign 클라이언트: `4iren-front-server` (`@FeignClient(name = "4iren-gateway", ...)`)
- gateway 라우트: `4iren-gateway` (`lb://4iren-auth`, `lb://4iren-account`, ... 8개)
