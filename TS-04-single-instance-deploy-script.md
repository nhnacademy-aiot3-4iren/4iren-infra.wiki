# TS-04. 1대짜리 서비스의 배포 스크립트 하드코딩

## 증상
2026-08-27, processing 배포가 다음 오류로 실패했습니다.

```
no such service: team4-processing-2
```

## 원인
다른 서비스는 모두 2대(`-1`, `-2`)라서, 배포 스크립트도 두 컨테이너 이름을 그대로 적어 두었습니다.

```bash
docker compose pull team4-processing-1 team4-processing-2
docker compose up -d team4-processing-1 team4-processing-2
```

그런데 processing은 compose에 1대(`team4-processing-1`)만 정의되어 있어, 없는 서비스를 찾다가 실패했습니다.

## 해결 과정
1. 먼저 올라온 자동 수정안(Copilot)은 서비스 이름을 빼고 `docker compose pull` / `docker compose up -d`를 실행하는 방식이었습니다. 이 방식은 오류는 사라지지만, **app compose에 있는 모든 서비스의 이미지를 받고, 바뀐 컨테이너를 전부 다시 만들 수 있어** processing 하나를 배포하다 다른 서비스까지 재시작될 위험이 있었습니다.
2. 같은 날 배포 대상을 processing 1대로 좁혀 다시 고쳤습니다.

```bash
docker compose pull team4-processing-1
docker compose up -d team4-processing-1
```

## 배운 점
- 오류를 없애는 수정과 **영향 범위를 지키는** 수정은 다르다. 배포 명령은 항상 대상 컨테이너를 명시해야 한다.
- 대수가 다른 서비스가 섞이면 "모든 서비스 2대"라는 템플릿 전제가 깨진다. 대수 · 이름은 서비스별 `env`로 빼야 한다.

## 남은 점
- processing은 1대라 배포하는 동안 잠시 중단된다. 무중단이 필요하면 2대 + 롤링으로 바꿔야 한다.

## 근거
- `4iren-processing` f430cdd (2026-08-27) Copilot 자동 수정 "deploy workflow handles compose service mismatch"
- `4iren-processing` 3d7093a (2026-08-27) "fix: deploy 수정" (대상을 processing-1로 한정)
