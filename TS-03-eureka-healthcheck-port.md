# TS-03. Eureka 헬스체크 포트 불일치

## 증상
2026-08-12, Eureka에 무중단 배포를 적용하자 새 컨테이너가 정상적으로 떠 있는데도 헬스체크가 20회 모두 실패해 배포가 중단됐습니다.

## 원인
배포 스크립트는 다른 서비스 템플릿을 그대로 가져와 `localhost:8080/actuator/health`를 확인하고 있었습니다.
그런데 Eureka는 두 대가 서로를 바라보며 레지스트리를 복제하도록 **포트를 다르게** 띄우고 있었습니다.

| 컨테이너 | 포트 |
|---|---|
| team4-eureka-1 | 8761 |
| team4-eureka-2 | 8762 |

8080에는 아무것도 떠 있지 않으니 헬스체크가 성공할 수 없었습니다.

## 해결
인스턴스마다 실제 포트로 헬스체크하도록 고쳤습니다.

```diff
- wget -qO- http://localhost:8080/actuator/health   # 1번
+ wget -qO- http://localhost:8761/actuator/health
- wget -qO- http://localhost:8080/actuator/health   # 2번
+ wget -qO- http://localhost:8762/actuator/health
```

같은 날 관리 엔드포인트(actuator) 노출 설정도 함께 추가했습니다.

## 배운 점
- 템플릿으로 복사한 배포 스크립트는 **서비스마다 다른 값(포트 · 대수 · 경로)** 에서 가장 먼저 깨진다. 지금은 포트가 스크립트 본문에 직접 적혀 있어, 워크플로 맨 위 `env`로 빼는 것이 개선 과제다.
- 이 경우에도 1번에서 멈춰 기존 Eureka가 계속 응답했기 때문에, 서비스 등록 · 조회에는 문제가 없었다.

## 근거
- `4iren-eureka` e5a6bbc (2026-08-12) "fix: 헬스체크 포트 수정"
- `4iren-eureka` 2026-08-12 "feat: 무중단 배포 설정 & 관리 엔드포인트 설정"
- 포트 설정: [`app/docker-compose.yml`](https://github.com/nhnacademy-aiot3-4iren/4iren-infra/blob/main/app/docker-compose.yml) (`SERVER_PORT: 8761 / 8762`)
