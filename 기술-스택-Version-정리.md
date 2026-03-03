# Hyper-Reserve 기술 스택 버전 정리

> **최종 수정일**: 2026-03-03  
> **선정 기준**: 2026년 기준 LTS 또는 안정 버전 우선

---

## 핵심 런타임

| 기술 | 버전 | 선정 이유 |
|------|------|-----------|
| **Java** | 21 (LTS) | 현재 LTS 버전. 가상 스레드(Virtual Threads) 정식 지원 (JEP 444). 다음 LTS는 25 (2025년 예정) |
| **Spring Boot** | 3.4.x | Java 21 + Spring 6.2 기반. 현시점 최신 안정 버전 |
| **Spring Framework** | 6.2.x | Spring Boot 3.4에 내장 |
| **Gradle** | 8.x | Spring Boot 3.4 공식 권장 빌드 도구 버전 |

---

## 데이터베이스 & 캐시

| 기술 | 버전 | 선정 이유 |
|------|------|-----------|
| **MySQL** | 8.4 (LTS) | 현재 MySQL LTS 버전. 8.0 대비 성능 개선. AWS RDS 지원 |
| **Redis** | 7.2 | 현시점 안정 버전. AWS ElastiCache 지원 버전 |
| **Redisson** | 3.27.x | Redis 분산 락(Redlock) 구현체. Spring Boot 3.x 호환 최신 버전 |

---

## 보안 & 인증

| 기술 | 버전 | 선정 이유 |
|------|------|-----------|
| **Spring Security** | 6.2.x | Spring Boot 3.4에 내장 |
| **jjwt (JWT)** | 0.12.x | JWT 라이브러리 최신 안정 버전. 0.11 이하는 deprecated |

---

## 인프라 & 배포

| 기술 | 버전 | 선정 이유 |
|------|------|-----------|
| **Docker** | 26.x | 현시점 최신 안정 버전 |
| **Docker Compose** | 2.x | V2 문법 사용 (`docker compose` 명령어) |
| **eclipse-temurin** | 21-jre-alpine | Dockerfile 베이스 이미지. Alpine 기반으로 경량화 |
| **AWS EC2** | t2.micro | 프리티어. Ubuntu 24.04 LTS |
| **AWS RDS** | MySQL 8.4 | 프리티어 (db.t3.micro) |
| **AWS ElastiCache** | Redis 7.2 | 프리티어 (cache.t3.micro) |

---

## 테스트

| 기술 | 버전 | 선정 이유 |
|------|------|-----------|
| **JUnit** | 5.x | Spring Boot 3.x 기본 내장 |
| **Mockito** | 5.x | Spring Boot 3.x 기본 내장 |
| **k6** | 0.50.x | 부하 테스트 도구. JavaScript 기반으로 시나리오 작성 용이 |

---

## 버전 호환성 체크포인트

```
Java 21
  └─ Spring Boot 3.4.x
       ├─ Spring Framework 6.2.x
       ├─ Spring Security 6.2.x
       ├─ Spring Data JPA (Hibernate 6.x)
       └─ Spring Data Redis

MySQL 8.4  ←→  mysql-connector-j (Spring Boot 3.4 내장)
Redis 7.2  ←→  Redisson 3.27.x
```

> ⚠️ **주의**: Spring Boot 3.x는 **Java 17 이상**이 필수입니다.  
> Java 11 이하에서는 동작하지 않습니다.

---

## build.gradle 버전 명시 예시

```groovy
plugins {
    id 'java'
    id 'org.springframework.boot' version '3.4.3'
    id 'io.spring.dependency-management' version '1.1.7'
}

java {
    sourceCompatibility = JavaVersion.VERSION_21
}

dependencies {
    // JWT
    implementation 'io.jsonwebtoken:jjwt-api:0.12.6'
    runtimeOnly    'io.jsonwebtoken:jjwt-impl:0.12.6'
    runtimeOnly    'io.jsonwebtoken:jjwt-jackson:0.12.6'

    // Redisson (분산 락)
    implementation 'org.redisson:redisson-spring-boot-starter:3.27.2'

    // 나머지는 Spring Boot BOM이 버전 자동 관리
    implementation 'org.springframework.boot:spring-boot-starter-web'
    implementation 'org.springframework.boot:spring-boot-starter-data-jpa'
    implementation 'org.springframework.boot:spring-boot-starter-data-redis'
    implementation 'org.springframework.boot:spring-boot-starter-security'
    implementation 'org.springframework.boot:spring-boot-starter-validation'
    runtimeOnly    'com.mysql:mysql-connector-j'

    testImplementation 'org.springframework.boot:spring-boot-starter-test'
    testImplementation 'org.springframework.security:spring-security-test'
}
```

> 💡 Spring Boot BOM(Bill of Materials)이 내부 라이브러리 버전을 자동으로 맞춰줍니다.  
> 버전을 직접 명시해야 하는 건 **jjwt**, **Redisson** 같은 서드파티 라이브러리뿐입니다.