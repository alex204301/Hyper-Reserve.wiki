<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Hyper-Reserve API 명세서</h1>
<blockquote>
<p><strong>버전</strong>: v1.0<br>
<strong>Base URL</strong>: <code>/api/v1</code><br>
<strong>인증 방식</strong>: JWT Bearer Token<br>
<strong>최종 수정일</strong>: 2026-03-03</p>
</blockquote>
<hr>
<h2>목차</h2>
<ol>
<li><a href="https://claude.ai/chat/004d6f19-779c-4f6c-99c1-700469c95871#1-%EA%B3%B5%ED%86%B5-%EA%B7%9C%EC%B9%99">공통 규칙</a></li>
<li><a href="https://claude.ai/chat/004d6f19-779c-4f6c-99c1-700469c95871#2-auth---%EC%9D%B8%EC%A6%9D">Auth - 인증</a></li>
<li><a href="https://claude.ai/chat/004d6f19-779c-4f6c-99c1-700469c95871#3-concert---%EA%B3%B5%EC%97%B0">Concert - 공연</a></li>
<li><a href="https://claude.ai/chat/004d6f19-779c-4f6c-99c1-700469c95871#4-seat---%EC%A2%8C%EC%84%9D">Seat - 좌석</a></li>
<li><a href="https://claude.ai/chat/004d6f19-779c-4f6c-99c1-700469c95871#5-reservation---%EC%98%88%EC%95%BD">Reservation - 예약</a></li>
<li><a href="https://claude.ai/chat/004d6f19-779c-4f6c-99c1-700469c95871#6-payment---%EA%B2%B0%EC%A0%9C">Payment - 결제</a></li>
<li><a href="https://claude.ai/chat/004d6f19-779c-4f6c-99c1-700469c95871#7-admin---%EC%96%B4%EB%93%9C%EB%AF%BC">Admin - 어드민</a></li>
<li><a href="https://claude.ai/chat/004d6f19-779c-4f6c-99c1-700469c95871#8-%EC%98%88%EC%95%BD-%EC%83%81%ED%83%9C-%ED%9D%90%EB%A6%84">예약 상태 흐름</a></li>
<li><a href="https://claude.ai/chat/004d6f19-779c-4f6c-99c1-700469c95871#9-%EC%97%90%EB%9F%AC-%EC%BD%94%EB%93%9C-%EC%A0%95%EC%9D%98">에러 코드 정의</a></li>
</ol>
<hr>
<h2>1. 공통 규칙</h2>
<h3>인증 헤더</h3>
<p>JWT 토큰이 필요한 API는 요청 헤더에 아래를 포함해야 합니다.</p>
<pre><code>Authorization: Bearer {access_token}
</code></pre>
<h3>공통 응답 포맷</h3>
<pre><code class="language-json">{
  "success": true,
  "data": { },
  "message": "요청이 성공했습니다.",
  "timestamp": "2026-03-03T12:00:00Z"
}
</code></pre>
<h3>에러 응답 포맷</h3>
<pre><code class="language-json">{
  "success": false,
  "code": "SEAT_ALREADY_TAKEN",
  "message": "이미 선택된 좌석입니다.",
  "timestamp": "2026-03-03T12:00:00Z"
}
</code></pre>
<hr>
<h2>2. Auth - 인증</h2>
<h3>2-1. 회원가입</h3>
<pre><code>POST /api/v1/auth/signup
</code></pre>
<p><strong>Request Body</strong></p>
<pre><code class="language-json">{
  "email": "user@example.com",
  "password": "password123!",
  "name": "홍길동"
}
</code></pre>
<p><strong>Response</strong> <code>201 Created</code></p>
<pre><code class="language-json">{
  "success": true,
  "data": {
    "userId": 1,
    "email": "user@example.com",
    "name": "홍길동"
  }
}
</code></pre>
<p><strong>에러 케이스</strong></p>

상태 코드 | 에러 코드 | 설명
-- | -- | --
409 | EMAIL_ALREADY_EXISTS | 이미 사용 중인 이메일
400 | INVALID_PASSWORD_FORMAT | 비밀번호 형식 불일치

</body></html><!--EndFragment-->
</body>
</html># Hyper-Reserve API 명세서

> **버전**: v1.0  
> **Base URL**: `/api/v1`  
> **인증 방식**: JWT Bearer Token  
> **최종 수정일**: 2026-03-03

---

## 목차

1. [[공통 규칙](https://claude.ai/chat/004d6f19-779c-4f6c-99c1-700469c95871#1-%EA%B3%B5%ED%86%B5-%EA%B7%9C%EC%B9%99)](#1-공통-규칙)
2. [[Auth - 인증](https://claude.ai/chat/004d6f19-779c-4f6c-99c1-700469c95871#2-auth---%EC%9D%B8%EC%A6%9D)](#2-auth---인증)
3. [[Concert - 공연](https://claude.ai/chat/004d6f19-779c-4f6c-99c1-700469c95871#3-concert---%EA%B3%B5%EC%97%B0)](#3-concert---공연)
4. [[Seat - 좌석](https://claude.ai/chat/004d6f19-779c-4f6c-99c1-700469c95871#4-seat---%EC%A2%8C%EC%84%9D)](#4-seat---좌석)
5. [[Reservation - 예약](https://claude.ai/chat/004d6f19-779c-4f6c-99c1-700469c95871#5-reservation---%EC%98%88%EC%95%BD)](#5-reservation---예약)
6. [[Payment - 결제](https://claude.ai/chat/004d6f19-779c-4f6c-99c1-700469c95871#6-payment---%EA%B2%B0%EC%A0%9C)](#6-payment---결제)
7. [[Admin - 어드민](https://claude.ai/chat/004d6f19-779c-4f6c-99c1-700469c95871#7-admin---%EC%96%B4%EB%93%9C%EB%AF%BC)](#7-admin---어드민)
8. [[예약 상태 흐름](https://claude.ai/chat/004d6f19-779c-4f6c-99c1-700469c95871#8-%EC%98%88%EC%95%BD-%EC%83%81%ED%83%9C-%ED%9D%90%EB%A6%84)](#8-예약-상태-흐름)
9. [[에러 코드 정의](https://claude.ai/chat/004d6f19-779c-4f6c-99c1-700469c95871#9-%EC%97%90%EB%9F%AC-%EC%BD%94%EB%93%9C-%EC%A0%95%EC%9D%98)](#9-에러-코드-정의)

---

## 1. 공통 규칙

### 인증 헤더
JWT 토큰이 필요한 API는 요청 헤더에 아래를 포함해야 합니다.
```
Authorization: Bearer {access_token}
```

### 공통 응답 포맷
```json
{
  "success": true,
  "data": { },
  "message": "요청이 성공했습니다.",
  "timestamp": "2026-03-03T12:00:00Z"
}
```

### 에러 응답 포맷
```json
{
  "success": false,
  "code": "SEAT_ALREADY_TAKEN",
  "message": "이미 선택된 좌석입니다.",
  "timestamp": "2026-03-03T12:00:00Z"
}
```

---

## 2. Auth - 인증

### 2-1. 회원가입
```
POST /api/v1/auth/signup
```

**Request Body**
```json
{
  "email": "user@example.com",
  "password": "password123!",
  "name": "홍길동"
}
```

**Response** `201 Created`
```json
{
  "success": true,
  "data": {
    "userId": 1,
    "email": "user@example.com",
    "name": "홍길동"
  }
}
```

**에러 케이스**
| 상태 코드 | 에러 코드 | 설명 |
|-----------|-----------|------|
| 409 | `EMAIL_ALREADY_EXISTS` | 이미 사용 중인 이메일 |
| 400 | `INVALID_PASSWORD_FORMAT` | 비밀번호 형식 불일치 |

---

### 2-2. 로그인
```
POST /api/v1/auth/login
```

**Request Body**
```json
{
  "email": "user@example.com",
  "password": "password123!"
}
```

**Response** `200 OK`
```json
{
  "success": true,
  "data": {
    "accessToken": "eyJhbGciOiJIUzI1NiIs...",
    "refreshToken": "eyJhbGciOiJIUzI1NiIs...",
    "expiresIn": 3600
  }
}
```

**에러 케이스**
| 상태 코드 | 에러 코드 | 설명 |
|-----------|-----------|------|
| 401 | `INVALID_CREDENTIALS` | 이메일 또는 비밀번호 불일치 |

---

### 2-3. 토큰 재발급
```
POST /api/v1/auth/refresh
```

**Request Body**
```json
{
  "refreshToken": "eyJhbGciOiJIUzI1NiIs..."
}
```

**Response** `200 OK`
```json
{
  "success": true,
  "data": {
    "accessToken": "eyJhbGciOiJIUzI1NiIs...",
    "expiresIn": 3600
  }
}
```

---

### 2-4. 로그아웃
```
POST /api/v1/auth/logout
```
> 🔒 인증 필요

**Response** `200 OK`

---

## 3. Concert - 공연

### 3-1. 공연 목록 조회
```
GET /api/v1/concerts
```

**Query Parameters**
| 파라미터 | 타입 | 필수 | 설명 |
|----------|------|------|------|
| `keyword` | String | N | 공연명 검색 |
| `category` | String | N | 카테고리 (CONCERT, MUSICAL, EXHIBITION) |
| `startDate` | String | N | 시작일 필터 (yyyy-MM-dd) |
| `endDate` | String | N | 종료일 필터 (yyyy-MM-dd) |
| `page` | Integer | N | 페이지 번호 (default: 0) |
| `size` | Integer | N | 페이지 크기 (default: 20) |

**Response** `200 OK`
```json
{
  "success": true,
  "data": {
    "content": [
      {
        "concertId": 1,
        "title": "2026 봄 콘서트",
        "category": "CONCERT",
        "venue": "올림픽 체조경기장",
        "startDate": "2026-04-01",
        "endDate": "2026-04-03",
        "posterUrl": "https://...",
        "minPrice": 50000,
        "remainingSeats": 120
      }
    ],
    "totalElements": 100,
    "totalPages": 5,
    "currentPage": 0
  }
}
```

---

### 3-2. 공연 상세 조회
```
GET /api/v1/concerts/{concertId}
```

**Path Variables**
| 파라미터 | 타입 | 설명 |
|----------|------|------|
| `concertId` | Long | 공연 ID |

**Response** `200 OK`
```json
{
  "success": true,
  "data": {
    "concertId": 1,
    "title": "2026 봄 콘서트",
    "category": "CONCERT",
    "description": "공연 상세 설명...",
    "venue": "올림픽 체조경기장",
    "startDate": "2026-04-01",
    "endDate": "2026-04-03",
    "posterUrl": "https://...",
    "schedules": [
      {
        "scheduleId": 10,
        "performDate": "2026-04-01",
        "performTime": "19:00",
        "remainingSeats": 120
      }
    ]
  }
}
```

**에러 케이스**
| 상태 코드 | 에러 코드 | 설명 |
|-----------|-----------|------|
| 404 | `CONCERT_NOT_FOUND` | 존재하지 않는 공연 |

---

## 4. Seat - 좌석

### 4-1. 좌석 현황 조회
```
GET /api/v1/concerts/{concertId}/schedules/{scheduleId}/seats
```

**Response** `200 OK`
```json
{
  "success": true,
  "data": {
    "scheduleId": 10,
    "seats": [
      {
        "seatId": 101,
        "row": "A",
        "number": 3,
        "grade": "VIP",
        "price": 150000,
        "status": "AVAILABLE"
      },
      {
        "seatId": 102,
        "row": "A",
        "number": 4,
        "grade": "VIP",
        "price": 150000,
        "status": "TAKEN"
      }
    ]
  }
}
```

**좌석 상태(status) 값**
| 값 | 설명 |
|----|------|
| `AVAILABLE` | 예약 가능 |
| `TAKEN` | 이미 예약됨 |
| `RESERVED` | 결제 대기 중 (임시 선점) |

---

## 5. Reservation - 예약

> ⭐ **핵심 API** — Redis Distributed Lock으로 동시성 제어

### 5-1. 예약 요청
```
POST /api/v1/reservations
```
> 🔒 인증 필요

**Request Body**
```json
{
  "scheduleId": 10,
  "seatId": 101
}
```

**Response** `201 Created`
```json
{
  "success": true,
  "data": {
    "reservationId": 500,
    "status": "PENDING",
    "seat": {
      "seatId": 101,
      "row": "A",
      "number": 3,
      "grade": "VIP"
    },
    "price": 150000,
    "expiredAt": "2026-03-03T12:10:00Z"
  }
}
```

> ⚠️ `expiredAt` 시간 내에 결제가 완료되지 않으면 예약이 자동 취소됩니다. (default: 10분)

**에러 케이스**
| 상태 코드 | 에러 코드 | 설명 |
|-----------|-----------|------|
| 409 | `SEAT_ALREADY_TAKEN` | 이미 선점된 좌석 |
| 404 | `SEAT_NOT_FOUND` | 존재하지 않는 좌석 |
| 400 | `SCHEDULE_NOT_FOUND` | 존재하지 않는 공연 일정 |

---

### 5-2. 내 예약 목록 조회
```
GET /api/v1/reservations/me
```
> 🔒 인증 필요

**Response** `200 OK`
```json
{
  "success": true,
  "data": [
    {
      "reservationId": 500,
      "concertTitle": "2026 봄 콘서트",
      "performDate": "2026-04-01",
      "performTime": "19:00",
      "seat": "A열 3번 (VIP)",
      "price": 150000,
      "status": "CONFIRMED",
      "createdAt": "2026-03-03T12:00:00Z"
    }
  ]
}
```

---

### 5-3. 예약 상세 조회
```
GET /api/v1/reservations/{reservationId}
```
> 🔒 인증 필요

**Response** `200 OK`
```json
{
  "success": true,
  "data": {
    "reservationId": 500,
    "status": "CONFIRMED",
    "concert": {
      "concertId": 1,
      "title": "2026 봄 콘서트",
      "venue": "올림픽 체조경기장"
    },
    "schedule": {
      "performDate": "2026-04-01",
      "performTime": "19:00"
    },
    "seat": {
      "row": "A",
      "number": 3,
      "grade": "VIP"
    },
    "payment": {
      "paymentId": 300,
      "amount": 150000,
      "paidAt": "2026-03-03T12:05:00Z"
    }
  }
}
```

---

### 5-4. 예약 취소
```
DELETE /api/v1/reservations/{reservationId}
```
> 🔒 인증 필요

**Response** `200 OK`
```json
{
  "success": true,
  "data": {
    "reservationId": 500,
    "status": "CANCELLED"
  }
}
```

**에러 케이스**
| 상태 코드 | 에러 코드 | 설명 |
|-----------|-----------|------|
| 404 | `RESERVATION_NOT_FOUND` | 존재하지 않는 예약 |
| 403 | `RESERVATION_ACCESS_DENIED` | 본인 예약이 아님 |
| 400 | `ALREADY_CANCELLED` | 이미 취소된 예약 |

---

## 6. Payment - 결제

> ⭐ **핵심 API** — Mock 결제 처리 (실제 PG 연동 없음)

### 6-1. 결제 요청
```
POST /api/v1/payments
```
> 🔒 인증 필요

**Request Body**
```json
{
  "reservationId": 500,
  "paymentMethod": "CARD",
  "amount": 150000
}
```

**Response** `200 OK`
```json
{
  "success": true,
  "data": {
    "paymentId": 300,
    "reservationId": 500,
    "status": "PAID",
    "amount": 150000,
    "paidAt": "2026-03-03T12:05:00Z"
  }
}
```

> ℹ️ 결제 성공 시 예약 상태가 `PENDING → CONFIRMED`로 자동 변경됩니다.

**에러 케이스**
| 상태 코드 | 에러 코드 | 설명 |
|-----------|-----------|------|
| 404 | `RESERVATION_NOT_FOUND` | 존재하지 않는 예약 |
| 400 | `RESERVATION_EXPIRED` | 예약 유효 시간 초과 |
| 400 | `AMOUNT_MISMATCH` | 결제 금액 불일치 |
| 409 | `ALREADY_PAID` | 이미 결제된 예약 |

---

### 6-2. 결제 내역 조회
```
GET /api/v1/payments/{paymentId}
```
> 🔒 인증 필요

**Response** `200 OK`
```json
{
  "success": true,
  "data": {
    "paymentId": 300,
    "reservationId": 500,
    "paymentMethod": "CARD",
    "amount": 150000,
    "status": "PAID",
    "paidAt": "2026-03-03T12:05:00Z"
  }
}
```

---

## 7. Admin - 어드민

> 🔒 ADMIN 권한 필요 (일반 JWT로는 403 반환)

### 7-1. 공연 등록
```
POST /api/v1/admin/concerts
```

**Request Body**
```json
{
  "title": "2026 봄 콘서트",
  "category": "CONCERT",
  "description": "공연 상세 설명...",
  "venue": "올림픽 체조경기장",
  "posterUrl": "https://...",
  "schedules": [
    {
      "performDate": "2026-04-01",
      "performTime": "19:00",
      "totalSeats": 500
    }
  ],
  "seatGrades": [
    { "grade": "VIP", "price": 150000, "count": 100 },
    { "grade": "R", "price": 100000, "count": 200 },
    { "grade": "S", "price": 70000, "count": 200 }
  ]
}
```

**Response** `201 Created`
```json
{
  "success": true,
  "data": {
    "concertId": 1,
    "title": "2026 봄 콘서트"
  }
}
```

---

### 7-2. 공연 수정
```
PUT /api/v1/admin/concerts/{concertId}
```

**Request Body**: 공연 등록과 동일 (수정할 필드만 포함)

**Response** `200 OK`

---

### 7-3. 공연 삭제
```
DELETE /api/v1/admin/concerts/{concertId}
```

**Response** `200 OK`

---

## 8. 예약 상태 흐름

```
[좌석 선택]
     │
     ▼
  PENDING ──────────────────────────────► CANCELLED
(예약 임시 선점)    (10분 초과 or 사용자 취소)
     │
     │ POST /api/v1/payments
     ▼
   PAID
(결제 완료)
     │
     │ (자동 처리)
     ▼
 CONFIRMED ──────────────────────────────► CANCELLED
(예약 확정)              (환불/취소 요청)
```

---

## 9. 에러 코드 정의

| 에러 코드 | HTTP 상태 | 설명 |
|-----------|-----------|------|
| `EMAIL_ALREADY_EXISTS` | 409 | 중복 이메일 |
| `INVALID_CREDENTIALS` | 401 | 로그인 실패 |
| `UNAUTHORIZED` | 401 | 토큰 없음 또는 만료 |
| `FORBIDDEN` | 403 | 권한 없음 |
| `CONCERT_NOT_FOUND` | 404 | 공연 없음 |
| `SEAT_NOT_FOUND` | 404 | 좌석 없음 |
| `SEAT_ALREADY_TAKEN` | 409 | 좌석 선점 충돌 ⭐ |
| `RESERVATION_NOT_FOUND` | 404 | 예약 없음 |
| `RESERVATION_EXPIRED` | 400 | 예약 시간 초과 |
| `RESERVATION_ACCESS_DENIED` | 403 | 타인 예약 접근 |
| `ALREADY_PAID` | 409 | 중복 결제 시도 |
| `AMOUNT_MISMATCH` | 400 | 금액 불일치 |
| `INTERNAL_SERVER_ERROR` | 500 | 서버 내부 오류 |