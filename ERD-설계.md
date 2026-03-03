# Hyper-Reserve ERD 설계

> **최종 수정일**: 2026-03-03  
> **DB**: MySQL 8.4

---

## 테이블 목록

| 테이블명 | 설명 |
|----------|------|
| `users` | 회원 정보 |
| `concerts` | 공연/전시 정보 |
| `concert_schedules` | 공연 회차(일정) |
| `seats` | 좌석 (스케줄별 고정 배치) |
| `reservations` | 예약 정보 |
| `payments` | 결제 정보 |

---

## 테이블 상세 정의

### users
| 컬럼명 | 타입 | 제약 | 설명 |
|--------|------|------|------|
| `id` | BIGINT | PK, AUTO_INCREMENT | 유저 ID |
| `email` | VARCHAR(100) | UNIQUE, NOT NULL | 이메일 (로그인 ID) |
| `password` | VARCHAR(255) | NOT NULL | 암호화된 비밀번호 |
| `name` | VARCHAR(50) | NOT NULL | 이름 |
| `role` | ENUM('USER','ADMIN','SUPER_ADMIN') | NOT NULL, DEFAULT 'USER' | 권한 |
| `created_at` | DATETIME | NOT NULL | 생성일시 |
| `updated_at` | DATETIME | NOT NULL | 수정일시 |

---

### concerts
| 컬럼명 | 타입 | 제약 | 설명 |
|--------|------|------|------|
| `id` | BIGINT | PK, AUTO_INCREMENT | 공연 ID |
| `title` | VARCHAR(200) | NOT NULL | 공연명 |
| `category` | ENUM('CONCERT','MUSICAL','EXHIBITION') | NOT NULL | 카테고리 |
| `description` | TEXT | | 상세 설명 |
| `venue` | VARCHAR(200) | NOT NULL | 공연장 |
| `poster_url` | VARCHAR(500) | | 포스터 이미지 URL |
| `start_date` | DATE | NOT NULL | 공연 시작일 |
| `end_date` | DATE | NOT NULL | 공연 종료일 |
| `created_at` | DATETIME | NOT NULL | 생성일시 |
| `updated_at` | DATETIME | NOT NULL | 수정일시 |

> 🔍 **인덱스 전략**: `(category, start_date)` 복합 인덱스 — 카테고리 필터 + 날짜 범위 검색 최적화

---

### concert_schedules
| 컬럼명 | 타입 | 제약 | 설명 |
|--------|------|------|------|
| `id` | BIGINT | PK, AUTO_INCREMENT | 스케줄 ID |
| `concert_id` | BIGINT | FK(concerts.id), NOT NULL | 공연 ID |
| `perform_date` | DATE | NOT NULL | 공연 날짜 |
| `perform_time` | TIME | NOT NULL | 공연 시간 |
| `total_seats` | INT | NOT NULL | 총 좌석 수 |
| `remaining_seats` | INT | NOT NULL | 잔여 좌석 수 |
| `created_at` | DATETIME | NOT NULL | 생성일시 |

> ⭐ **핵심**: `remaining_seats`는 Redis 캐싱 대상 — 예약 시 Redis에서 먼저 차감 후 DB 반영

---

### seats
| 컬럼명 | 타입 | 제약 | 설명 |
|--------|------|------|------|
| `id` | BIGINT | PK, AUTO_INCREMENT | 좌석 ID |
| `schedule_id` | BIGINT | FK(concert_schedules.id), NOT NULL | 스케줄 ID |
| `row` | VARCHAR(5) | NOT NULL | 열 (A, B, C ...) |
| `number` | INT | NOT NULL | 번호 (1, 2, 3 ...) |
| `grade` | ENUM('VIP','R','S') | NOT NULL | 등급 |
| `price` | INT | NOT NULL | 가격 |
| `status` | ENUM('AVAILABLE','RESERVED','TAKEN') | NOT NULL, DEFAULT 'AVAILABLE' | 좌석 상태 |

> 🔍 **인덱스 전략**: `(schedule_id, status)` 복합 인덱스 — 특정 스케줄의 예약 가능 좌석 조회 최적화  
> ⭐ **핵심**: `status` 변경이 동시성 충돌 지점 → Redis Redlock으로 제어

---

### reservations
| 컬럼명 | 타입 | 제약 | 설명 |
|--------|------|------|------|
| `id` | BIGINT | PK, AUTO_INCREMENT | 예약 ID |
| `user_id` | BIGINT | FK(users.id), NOT NULL | 유저 ID |
| `schedule_id` | BIGINT | FK(concert_schedules.id), NOT NULL | 스케줄 ID |
| `seat_id` | BIGINT | FK(seats.id), NOT NULL, UNIQUE | 좌석 ID |
| `status` | ENUM('PENDING','CONFIRMED','CANCELLED') | NOT NULL, DEFAULT 'PENDING' | 예약 상태 |
| `price` | INT | NOT NULL | 예약 당시 가격 (스냅샷) |
| `expired_at` | DATETIME | NOT NULL | 결제 만료 시각 |
| `created_at` | DATETIME | NOT NULL | 생성일시 |
| `updated_at` | DATETIME | NOT NULL | 수정일시 |

> 🔍 **인덱스 전략**: `(user_id, status)` 복합 인덱스 — 내 예약 목록 조회 최적화  
> ⚠️ `seat_id`에 UNIQUE 제약 — DB 레벨에서 중복 예약 최종 방어선

---

### payments
| 컬럼명 | 타입 | 제약 | 설명 |
|--------|------|------|------|
| `id` | BIGINT | PK, AUTO_INCREMENT | 결제 ID |
| `reservation_id` | BIGINT | FK(reservations.id), NOT NULL, UNIQUE | 예약 ID |
| `payment_method` | ENUM('CARD','KAKAO_PAY','NAVER_PAY') | NOT NULL | 결제 수단 |
| `amount` | INT | NOT NULL | 결제 금액 |
| `status` | ENUM('PAID','CANCELLED') | NOT NULL | 결제 상태 |
| `paid_at` | DATETIME | | 결제 완료 시각 |
| `created_at` | DATETIME | NOT NULL | 생성일시 |

> ⚠️ `reservation_id`에 UNIQUE 제약 — 하나의 예약에 결제는 반드시 1건

---

## 테이블 관계도 (텍스트 ERD)

```
users (1) ─────────────────── (N) reservations
                                        │
concerts (1) ── (N) concert_schedules   │
                         │              │
                    (1)  │         (N)  │
                         └──── seats ──┘
                                  │
                             reservations (1) ── (1) payments
```

---

## 핵심 설계 결정 (ADR)

### 1. `price`를 reservations에 스냅샷으로 저장하는 이유
공연 가격이 나중에 변경되더라도 예약 당시 가격을 보존해야 합니다.
`seats.price`를 참조하면 가격 변경 시 과거 예약 내역도 달라지는 문제가 생깁니다.

### 2. `seat_id`에 UNIQUE 제약을 거는 이유
Redis Redlock이 1차 방어선이라면, DB의 UNIQUE 제약은 2차 방어선입니다.
네트워크 장애 등으로 분산 락이 실패하더라도 DB 레벨에서 중복 예약을 막습니다.

### 3. `remaining_seats`를 별도 컬럼으로 관리하는 이유
매 조회마다 `SELECT COUNT(*) FROM seats WHERE status = 'AVAILABLE'`을 날리면
트래픽이 몰릴 때 DB 부하가 급증합니다. 미리 계산된 값을 Redis에 캐싱하여 조회 성능을 확보합니다.
```