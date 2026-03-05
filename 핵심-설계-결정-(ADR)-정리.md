---

## CI/CD에 대한 ADR들
### 1. 왜 Docker Hub를 썼는가? (AWS ECR 대신)
AWS ECR은 IAM 인증이 필요해 GitHub Actions 설정이 복잡해집니다.
개인 프로젝트 규모에서는 Docker Hub 무료 플랜으로도 충분하며,
CI/CD 파이프라인 구성의 복잡도를 낮추는 것을 우선했습니다.

### 2. 왜 blue-green 배포가 아닌 단순 재시작 방식인가?
blue-green 배포는 무중단 배포를 위해 서버가 2대 이상 필요합니다.
프리티어 환경에서는 현실적이지 않으므로, 단순 컨테이너 교체 방식을 선택했습니다.

---

## Entitiy Design에 대한 ADR들

### 1. 왜 모든 연관관계를 단방향으로 통일했는가?
양방향은 `concert.getSchedules()`처럼 객체 탐색이 편리하지만,
`scheduleRepository.findByConcertId()`로 동일한 결과를 얻을 수 있습니다.
양방향을 쓰면 양쪽 동기화, JSON 직렬화 시 무한루프, 의도치 않은 쿼리 발생 등
관리 포인트가 늘어납니다. 단방향으로 통일하여 연관관계를 단순하게 유지했습니다.

### 2. 왜 `@NoArgsConstructor(access = AccessLevel.PROTECTED)`를 쓰는가?
JPA는 내부적으로 기본 생성자가 필요합니다. 그러나 `PUBLIC`으로 열어두면
`new User()`처럼 빈 객체를 아무데서나 만들 수 있어 실수가 생깁니다.
`PROTECTED`로 막고 `@Builder`로만 객체를 생성하도록 강제합니다.

### 3. 왜 Setter를 쓰지 않는가?
Setter가 있으면 어디서든 Entity 상태를 바꿀 수 있어 추적이 어렵습니다.
`reserve()`, `confirm()`, `cancel()` 같은 의미 있는 메서드로만
상태를 변경하도록 강제하면 버그 추적이 훨씬 쉬워집니다.

### 4. 왜 도메인 로직을 Entity에 넣었는가?
`seat.reserve()`, `reservation.isExpired()` 처럼 Entity 스스로 자신의 상태를
검증하고 변경하는 것을 풍부한 도메인 모델(Rich Domain Model)이라고 합니다.
Service 레이어가 단순 위임자 역할을 하게 되어 코드가 더 읽기 쉬워집니다.

---

## Repository Design에 대한 ADR들

### 1. 왜 JPQL을 직접 쓰고 QueryDSL을 안 썼는가?
이 프로젝트 규모에서는 JPQL로도 충분합니다.
다만 `searchConcerts`처럼 동적 조건이 늘어나면 JPQL이 복잡해지는 한계가 있습니다.
실제 서비스로 확장한다면 QueryDSL로 리팩토링하는 것이 적합합니다.

### 2. 왜 `findExpiredReservations`가 필요한가?
사용자가 예약 후 결제를 하지 않으면 PENDING 상태로 남아 좌석이 영구히 잠깁니다.
스케줄러(@Scheduled)가 주기적으로 이 메서드를 호출해 만료된 예약을 자동 취소하고
좌석을 AVAILABLE 상태로 되돌립니다.

### 3. 왜 N+1 문제를 신경 써야 하는가?
LAZY 로딩은 연관 객체에 접근할 때마다 쿼리가 1번씩 추가로 나갑니다.
예약 목록 100건을 조회할 때 각각 concert, seat을 접근하면
100 + 100 + 100 = 300번의 쿼리가 나갈 수 있습니다.
`JOIN FETCH`로 한 번에 가져오면 쿼리 1번으로 해결됩니다.

---

## Auth Domain Design에 대한 ADR들

### 1. 왜 RefreshToken을 Redis에 저장하는가?
로그아웃 시 RefreshToken을 무효화할 수 있어야 합니다.
JWT는 자체적으로 만료 전에 무효화할 수 없기 때문에,
Redis에 저장해두고 로그아웃 시 삭제하는 방식으로 해결합니다.

### 2. 왜 이메일/비밀번호 불일치를 같은 에러로 처리하는가?
`INVALID_CREDENTIALS` 하나로 통일한 이유는 보안 때문입니다.
"이메일이 없습니다"와 "비밀번호가 틀렸습니다"를 따로 알려주면
공격자가 이메일 존재 여부를 알 수 있습니다.

### 3. 왜 JwtAuthenticationFilter에서 DB 조회를 하지 않는가?
매 요청마다 DB에서 유저를 조회하면 트래픽이 몰릴 때 DB 부하가 급증합니다.
토큰 클레임에 role을 포함시켜 DB 조회 없이 인증을 처리했습니다.

---

## Concert Domain Design에 대한 ADR들

### 1. 왜 공연 수정을 삭제 후 재등록 방식으로 처리했는가?
스케줄과 좌석까지 변경할 경우 부분 업데이트 로직이 매우 복잡해집니다.
프로젝트 규모에서는 단순하게 기존 데이터를 지우고 새로 만드는 방식이 적합합니다.
실제 서비스라면 이미 예약된 좌석이 있을 경우 예외 처리가 필요합니다. (개선 포인트)

### 2. 왜 remainingSeats를 Redis에 캐싱하는가?
공연 목록 조회는 트래픽이 가장 많이 몰리는 API입니다.
매 요청마다 DB에서 `COUNT(*)` 쿼리를 날리면 부하가 급증합니다.
공연 등록 시 Redis에 초기값을 저장하고, 예약/취소 시 Redis 값을 업데이트합니다.