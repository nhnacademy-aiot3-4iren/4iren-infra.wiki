# TS-02. 배포 직후 front 요청 실패 (Nginx 라우팅)

## 증상
front에 롤링 배포를 적용한 직후, 배포가 "성공"으로 끝났는데도 배포 직후 front로 가는 요청 일부가 유실됐습니다.
헬스체크는 통과했기 때문에 컨테이너 자체는 정상이었습니다.

## 원인
**Nginx가 예전 컨테이너 주소를 들고 있었던 것**으로 판단했습니다.
Nginx는 설정을 읽을 때 upstream의 컨테이너 이름(`team4-front-1`)을 주소로 바꿔 기억합니다. `docker compose up`으로 컨테이너를 다시 만들면 내부 IP가 바뀔 수 있는데, Nginx는 설정을 다시 읽기 전까지 예전 주소로 요청을 보냅니다.

(Nginx의 upstream 주소 해석 방식에 따른 원인 추정입니다. 당시 요청 로그는 남아 있지 않습니다.)

함께, 컨테이너를 띄우자마자 헬스체크를 시작하던 것을 Spring Boot 초기화 시간을 두고 시작하도록 바꿨습니다.

## 해결
배포 스크립트에 두 가지를 넣었습니다.

```bash
docker compose up -d --no-deps team4-front-1
echo "스프링부트 초기화 대기 중 (30초)..."
sleep 30
# ... 헬스체크 통과 후
echo "NGINX 라우팅 테이블 갱신 (1번 서버 연결)..."
docker exec team4-nginx nginx -s reload
```

- 컨테이너를 교체할 때마다 `nginx -s reload`로 upstream 주소를 다시 읽게 함
- 헬스체크 전에 30초 초기화 대기
- 같은 대기 시간을 account(08-10), recommendation(08-11) 등 다른 서비스에도 적용

`nginx -s reload`는 기존 연결을 끊지 않고 새 설정으로 전환하기 때문에, 배포 중 요청을 받는 2번 서버에는 영향이 없습니다.

## 배운 점
- 컨테이너 이름으로 연결해도, **이름을 주소로 바꾸는 시점**이 언제인지에 따라 재생성 후 동작이 달라진다.
- 헬스체크 통과와 "실제로 트래픽이 새 컨테이너로 가는 것"은 다른 문제다.

## 개선하고 싶은 점
- 배포마다 reload하는 대신, Docker 내부 DNS(`resolver 127.0.0.11`)와 변수 기반 `proxy_pass`로 Nginx가 주소를 주기적으로 다시 찾게 하는 방식도 검토할 수 있다.
- 2026-11-17에 reload 단계를 빼 보는 테스트 커밋을 올렸다가 바로 되돌렸다. reload 없이도 되는 구조로 바꾸려면 위의 resolver 방식을 먼저 적용해야 한다.

## 근거
- `4iren-front-server` 813fc36 (2026-08-10) "fix: 배포 시, nginx 라우팅 테이블 갱신 추가 & 30초 대기 추가"
- `4iren-account-api` 2026-08-10 "무중단 배포 로직 대기시간 추가", `4iren-recommendation-api` 08-11 "무중단 배포 대기시간 추가"
- `4iren-front-server` 2026-11-17 "test: nginx 리로드 삭제" → Revert
