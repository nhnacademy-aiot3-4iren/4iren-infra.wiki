# DL-09. 운영 도구는 Cloudflare Access로 팀원만

## 배경 / 문제
Grafana, Prometheus, Eureka 대시보드, Swagger, Zipkin은 팀원이 학원 밖에서도 봐야 했습니다.
하지만 이 도구들이 그대로 공개되면 서비스 구조, 지표, API 명세가 누구에게나 보이게 됩니다.

- Prometheus · Eureka · Zipkin은 기본 설정에 로그인 기능이 없음
- Grafana · Swagger는 도구마다 인증 방식이 달라 따로 설정 · 관리해야 함
- 서버는 인바운드 포트를 열지 않는 구조라([DL-01](./DL-01-cloudflare-tunnel)), 도구별 포트를 따로 열 수도 없음

## 대안
| 대안 | 장점 | 단점 |
|---|---|---|
| 도구마다 자체 로그인 설정 | 도구 안에서 권한 세분화 가능 | 로그인 기능이 없는 도구가 있음, 계정 관리가 도구 수만큼 늘어남 |
| Nginx Basic Auth | 설정이 간단 | 공유 비밀번호, 팀원 단위 관리 불가 |
| VPN | 내부망 그대로 사용 | 팀원 모두 VPN 설치 · 접속 필요 |
| **Cloudflare Access** | 이미 쓰는 터널에 붙이기만 하면 됨, GitHub 계정으로 로그인 | 설정이 Cloudflare 대시보드에 있어 코드로 남지 않음 |

## 결정
- 같은 터널(`4iren-tunnel`)에 운영 도구 hostname 5개를 추가하고, 각 컨테이너로 바로 연결

| 주소 | 연결 대상 |
|---|---|
| `4iren.site`, `www.4iren.site` | `team4-nginx:80` (서비스) |
| `grafana.4iren.site` | `team4-grafana:3000` |
| `prometheus.4iren.site` | `team4-prometheus:9090` |
| `eureka.4iren.site` | `team4-eureka-1:8761` |
| `swagger.4iren.site` | `team4-gateway-1:8080` |
| `zipkin.4iren.site` | `team4-zipkin:9411` |

- Cloudflare Access 셀프 호스팅 애플리케이션 하나(`4iren-acess`)로 운영 도구 5개 도메인을 묶어 보호
- 로그인 방법은 **GitHub** (Cloudflare Zero Trust에 GitHub IdP 연결)
- 정책 `4iren 팀원 허용`(Allow): **GitHub 조직 `nhnacademy-aiot3-4iren` 멤버** 또는 **지정한 이메일** 중 하나에 해당하면 접근 허용

```mermaid
flowchart LR
  T[팀원] -->|grafana / prometheus / eureka<br/>swagger / zipkin .4iren.site| A{Cloudflare Access<br/>GitHub 로그인}
  A -->|조직 멤버 또는 지정 이메일| TN[cloudflared] --> TOOLS[grafana · prometheus · eureka-1<br/>gateway-1 · zipkin]
  A -->|그 외| X[차단]
  U[사용자] -->|4iren.site| TN2[cloudflared] --> NG[Nginx] --> F[front]
```

## 결과
- 로그인 기능이 없는 도구까지 포함해 운영 도구 5개를 **한 번의 설정**으로 보호
- 팀원은 따로 계정을 만들 필요 없이 GitHub 계정으로 접속
- 서버 포트를 하나도 열지 않은 상태 유지
- 앱 코드 · compose에는 인증 설정이 없음 (그래서 저장소에서는 이 보호 장치가 보이지 않음)

## 트레이드오프
- (단점) 설정이 Cloudflare 대시보드에만 있어 코드로 남지 않음 → 이 문서로 기록
- (단점) eureka · swagger 라우트가 `eureka-1`, `gateway-1` 한 대만 바라봄. 그 컨테이너를 배포하거나 장애가 나면 대시보드 · Swagger 접속이 잠시 끊김 (서비스 요청에는 영향 없음)
- (단점) 다단계 인증(MFA)은 켜지 않음
- (장점) 운영 도구 접근 관리가 GitHub 조직 멤버십 하나로 정리됨

## 근거
- Cloudflare Zero Trust 설정 (2026-11-24 확인): Access 애플리케이션 `4iren-acess`, 정책 `4iren 팀원 허용`, Identity provider `GitHub`
- Cloudflare Tunnel `4iren-tunnel` 라우트 7개
