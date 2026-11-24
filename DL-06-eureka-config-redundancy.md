# DL-06. Eureka · Config 이중화와 설정 중앙 관리

## 배경 / 문제
- **설정이 흩어져 있었음**: DB, Eureka 주소처럼 여러 서비스가 함께 쓰는 값이 바뀌면, 모든 저장소의 설정 파일을 열어 고치고 다시 배포해야 했습니다. 고칠 곳이 많은 만큼 사람 실수도 생겼습니다.
- **주소를 IP로 알 수 없음**: 컨테이너를 다시 만들 때마다 내부 IP가 바뀌어, 서비스끼리 IP로 호출할 수 없었습니다.
- **두 서버가 단일 장애점이 됨**: 모든 서비스가 기동할 때 Config에서 설정을 받고 Eureka에 등록하기 때문에, 이 둘이 1대씩이면 그 1대가 내려가거나 배포되는 순간 전체가 영향을 받습니다.

## 결정
- **Config 서버**: 서비스 설정을 Git 저장소 하나에서 관리하고, 서비스는 기동할 때 받아감. 로그 패턴 · 추적(Zipkin) · Swagger 경로 같은 공통 설정도 여기로 모음. 민감한 값은 `{cipher}`로 암호화해 저장하고 Config 서버가 복호화(`encrypt.key`)
- **Eureka**: 서비스는 기동 시 자기 이름과 위치를 등록하고, 호출하는 쪽은 이름으로 찾음
- **둘 다 2대씩**: `config-1/2`, `eureka-1/2`. Eureka는 서로를 `defaultZone`으로 바라보게 해 레지스트리를 복제 (eureka-1 ↔ eureka-2)
- **기동 순서**: 앱 서비스는 `depends_on`으로 config 1·2, eureka 1·2가 먼저 뜬 뒤 시작
- **배포도 롤링**: Eureka · Config도 다른 서비스와 같은 롤링 배포를 적용해, 배포 중에도 1대는 남아 있게 함

## 결과
- 공통 값이 바뀌어도 Config 저장소 한 곳만 고치면 됨
- 컨테이너 IP가 바뀌어도 서비스 이름으로 호출되어 설정 수정이 필요 없음
- Eureka · Config 중 1대를 배포하거나 1대가 내려가도 나머지 1대가 응답

## 트레이드오프
- (단점) `depends_on`은 **시작 순서**만 보장하고 "준비 완료"까지는 기다리지 않음. Config가 아직 응답하지 못할 때 서비스가 먼저 뜨면 기동에 실패할 수 있음 → 앱의 재시작 정책(`restart: unless-stopped`)에 기대는 구조
- (단점) Eureka 포트가 1번 8761, 2번 8762로 달라 배포 스크립트에서 따로 처리해야 했음 → [TS-03](./TS-03-eureka-healthcheck-port)
- (단점) 설정을 받아야 뜨는 구조라, 설정 저장소 접근에 문제가 생기면 새로 뜨는 서비스 전체가 영향을 받음
- (장점) 설정 · 주소 관리를 사람이 아니라 구조가 맡음

## 근거
- Eureka · Config 2대 구성과 `depends_on`: [`app/docker-compose.yml`](https://github.com/nhnacademy-aiot3-4iren/4iren-infra/blob/main/app/docker-compose.yml) (`x-depends-template`)
- Eureka 상호 복제: `EUREKA_CLIENT_SERVICEURL_DEFAULTZONE` (eureka-1 → eureka-2:8762, eureka-2 → eureka-1:8761)
- `{cipher}` 복호화 키 설정: `4iren-config-server` (`encrypt.key`)
