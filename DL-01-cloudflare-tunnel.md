# DL-01. Cloudflare Tunnel로 외부 진입 (인바운드 포트 0)

## 배경 / 문제
서비스를 `4iren.site` 도메인으로 공개해야 했습니다. 일반적인 방법은 서버의 80/443 포트를 열고, 도메인을 서버 IP에 연결하고, HTTPS 인증서를 직접 발급 · 갱신하는 것입니다.
이 방식은 다음 문제가 있었습니다.

- 서버 IP가 그대로 드러나 포트 스캐닝이나 직접 공격의 대상이 됨
- 인증서 발급 · 갱신을 직접 관리해야 함
- 비정상 트래픽(DDoS, 악성 봇)을 서버가 그대로 받음

## 대안
| 대안 | 장점 | 단점 |
|---|---|---|
| 포트 개방 + Nginx에서 직접 HTTPS(Let's Encrypt) | 구성 요소가 적음 | IP 노출, 인증서 갱신 관리, 방어 기능 없음 |
| Cloudflare 프록시(DNS) + 포트 개방 | IP 숨김, 무료 HTTPS | 서버 포트는 여전히 열려 있어야 함 |
| **Cloudflare Tunnel** | 포트를 열지 않음, IP 숨김, 무료 HTTPS, DDoS · 봇 1차 차단 | 진입이 Cloudflare에 의존, 컨테이너 1개 추가 |

## 결정
서버 안에 `cloudflared` 컨테이너(`team4-tunnel`)를 띄워 **서버에서 Cloudflare 쪽으로 나가는 연결**을 맺고, 그 연결로 들어온 요청을 Nginx 80번 포트로 넘기도록 했습니다.

- HTTPS는 Cloudflare에서 끝나고, Cloudflare → 서버 구간은 Tunnel로 전달
- Nginx는 `listen 80`만 하고 인증서를 다루지 않음
- 터널 토큰은 compose에 직접 쓰지 않고 환경변수(`CLOUDFLARE_TUNNEL_TOKEN`)로 주입
- 같은 터널에 운영 도구 주소도 추가하고 Cloudflare Access로 보호 → [DL-09](./DL-09-cloudflare-access-ops-tools)

## 결과
- 서버의 인바운드 포트를 **하나도 열지 않고** 서비스를 공개
- 인증서 발급 · 갱신 작업이 사라짐
- 외부에서 보이는 주소는 Cloudflare뿐이라 서버 IP가 드러나지 않음

## 트레이드오프
- (단점) 외부 진입이 Cloudflare 서비스 상태에 의존
- (단점) Nginx 입장에서 모든 요청이 터널 컨테이너에서 오는 것처럼 보여, 실제 사용자 IP는 Cloudflare가 붙여 주는 헤더로 따로 받아야 함
- (장점) 보안 · 인증서 · 1차 방어를 설정 몇 줄로 해결

## 근거
- 터널 컨테이너: [`infra/docker-compose-infra.yml`](https://github.com/nhnacademy-aiot3-4iren/4iren-infra/blob/main/infra/docker-compose-infra.yml) (`team4-tunnel`, `tunnel --no-autoupdate run`)
- Nginx 80번 포트: [`infra/nginx/4iren-site.conf`](https://github.com/nhnacademy-aiot3-4iren/4iren-infra/blob/main/infra/nginx/4iren-site.conf) ("cloudflare가 처리하고 80포트로 요청을 보내줌")
