# TS-01. 헬스체크가 Gateway 인증 필터에 막혀 배포 실패

## 증상
2026-08-24, gateway에 무중단 배포 스크립트를 적용한 뒤 배포가 **연속 2회 실패**했습니다.
로그는 매번 같았습니다.

```
1번 서버 헬스체크 시작...
대기 중... (1/20)
...
대기 중... (20/20)
1번 서버 구동 실패! 배포를 중단합니다.
```

컨테이너 자체는 정상적으로 떠 있었고, 스크립트가 1번에서 멈췄기 때문에 2번 gateway는 기존 버전으로 요청을 계속 처리하고 있었습니다(서비스 장애는 없음).

## 원인
배포 스크립트는 컨테이너 안에서 `wget http://localhost:8080/actuator/health`로 상태를 확인합니다.
그런데 gateway는 모든 요청에 **JWT 인증**을 적용하고 있었습니다.

- `SecurityConfig`: 로그인 · 토큰 갱신 · 회원가입 외 경로는 인증 필요
- `JwtAuthenticationFilter`: 토큰이 없는 요청은 통과시키지 않음

토큰이 없는 헬스체크 요청은 `"status":"UP"` 응답을 받지 못했고, 스크립트는 앱이 뜨지 않았다고 판단했습니다.
다른 서비스에서는 문제가 없었던 이유는, 인증을 gateway에서만 처리하기 때문입니다.

## 해결
헬스체크 경로를 인증 예외로 두었습니다 (hotfix 2건).

```java
// SecurityConfig
.pathMatchers("/actuator/**").permitAll()

// JwtAuthenticationFilter
if (path.startsWith("/actuator") || path.equals("/api/auth/login") || ...) {
    return chain.filter(exchange);
}
```

이후 gateway 배포는 헬스체크를 정상 통과했습니다.

## 배운 점
- 헬스체크는 "앱이 떴는지"만이 아니라 **애플리케이션의 보안 설정과도 맞아야** 동작한다. 인증이 있는 서비스에 배포 스크립트를 붙일 때는 헬스체크 경로부터 확인해야 한다.
- 안전장치(헬스체크 실패 시 중단)가 있었기 때문에, 설정 실수가 장애로 번지지 않았다.

## 개선하고 싶은 점
- 지금은 `/actuator/**` 전체를 열어 두었다. 일반 사용자 요청은 Nginx → front를 거치지만, `swagger.4iren.site`는 gateway-1로 바로 연결된다. 이 주소는 Cloudflare Access로 팀원만 들어올 수 있어 밖에 그대로 노출되지는 않지만([DL-09](./DL-09-cloudflare-access-ops-tools)), 열어 둘 경로를 `/actuator/health`와 `/actuator/prometheus`로 좁히거나 관리용 포트를 따로 두는 편이 더 안전하다.

## 근거
- [`4iren-gateway` 9ad26c9](https://github.com/nhnacademy-aiot3-4iren/4iren-gateway/commit/9ad26c9abeabe1c1cf352a6187dacf624dc9a8d9) "hotfix: jwt 토큰 인터셉터에서 헬스체크 제외하도록 설정"
- `4iren-gateway` 1f24b65 "hotfix: 헬스체크 접근 허용" (`SecurityConfig`)
