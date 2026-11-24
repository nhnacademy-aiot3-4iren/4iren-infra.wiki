# DL-04. 빌드는 GitHub 호스티드 러너, 배포는 Self-hosted 러너

## 배경 / 문제
배포하려면 결국 우리 서버 안에서 `docker compose` 명령을 실행해야 합니다.
그런데 서버에서 Maven 빌드와 Docker 이미지 빌드까지 하면, 23개 컨테이너가 돌고 있는 서버의 CPU · 메모리를 빌드가 함께 쓰게 됩니다.
또 서버는 인바운드 포트를 열지 않기 때문에([DL-01](./DL-01-cloudflare-tunnel)) 밖에서 SSH로 들어와 배포하는 방식도 쓸 수 없었습니다.

## 대안
| 대안 | 장점 | 단점 |
|---|---|---|
| 서버에서 빌드 + 배포 (Self-hosted만) | 이미지 저장소 불필요 | 빌드가 운영 중인 서비스 자원을 같이 씀 |
| 호스티드 러너에서 SSH로 서버 접속 | 서버 자원 사용 적음 | SSH 포트를 열어야 함 |
| **호스티드 러너 빌드 → GHCR → Self-hosted 러너 배포** | 빌드는 GitHub 자원, 포트 개방 없이 배포 | 이미지 저장소(GHCR) 관리 필요 |

## 결정
워크플로를 두 job으로 나눴습니다.

- `build-and-push` (`runs-on: ubuntu-latest`): Maven 빌드 → Docker 이미지 빌드 → GHCR에 `:latest`로 업로드. GitHub가 발급하는 임시 토큰(`GITHUB_TOKEN`)으로 로그인
- `deploy` (`runs-on: self-hosted`): 서버 안에서 동작하는 러너가 GHCR에서 이미지를 받아 롤링 배포. Self-hosted 러너는 GitHub로 나가는 연결로 작업을 받아오므로 인바운드 포트가 필요 없음

## 결과
- 빌드 부하가 운영 서버에 걸리지 않음
- 서버 포트를 열지 않은 상태로 자동 배포
- 12개 서비스가 같은 템플릿을 써서, 새 서비스는 `IMAGE_NAME`만 바꿔 바로 배포 파이프라인을 붙일 수 있음

## 트레이드오프
- (단점) 이미지 업로드 · 다운로드 시간이 추가됨
- (단점) Self-hosted 러너가 멈추면 배포가 대기 상태로 멈춤
- (장점) 빌드와 운영의 자원 분리, 포트 개방 없는 배포

## 근거
- [`deploy/workflows/deploy.yml`](https://github.com/nhnacademy-aiot3-4iren/4iren-infra/blob/main/deploy/workflows/deploy.yml) (`build-and-push` / `deploy` / `notify` job)
- 템플릿화 커밋: `4iren-account-api` 2026-07-30 "배포 재시도 로직 추가 & 템플릿 화"
