<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Hyper-Reserve 기술 스택 버전 정리</h1>
<blockquote>
<p><strong>최종 수정일</strong>: 2026-03-03<br>
<strong>선정 기준</strong>: 2026년 기준 LTS 또는 안정 버전 우선</p>
</blockquote>
<hr>
<h2>핵심 런타임</h2>

기술 | 버전 | 선정 이유
-- | -- | --
Java | 21 (LTS) | 현재 LTS 버전. 가상 스레드(Virtual Threads) 정식 지원 (JEP 444). 다음 LTS는 25 (2025년 예정)
Spring Boot | 3.4.x | Java 21 + Spring 6.2 기반. 현시점 최신 안정 버전
Spring Framework | 6.2.x | Spring Boot 3.4에 내장
Gradle | 8.x | Spring Boot 3.4 공식 권장 빌드 도구 버전


<hr>
<h2>버전 호환성 체크포인트</h2>
<pre><code>Java 21
  └─ Spring Boot 3.4.x
       ├─ Spring Framework 6.2.x
       ├─ Spring Security 6.2.x
       ├─ Spring Data JPA (Hibernate 6.x)
       └─ Spring Data Redis

MySQL 8.4  ←→  mysql-connector-j (Spring Boot 3.4 내장)
Redis 7.2  ←→  Redisson 3.27.x
</code></pre>
<blockquote>
<p>⚠️ <strong>주의</strong>: Spring Boot 3.x는 <strong>Java 17 이상</strong>이 필수입니다.<br>
Java 11 이하에서는 동작하지 않습니다.</p>
</blockquote>
<hr>
<h2>build.gradle 버전 명시 예시</h2>
<pre><code class="language-groovy">plugins {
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
</code></pre>
<blockquote>
<p>💡 Spring Boot BOM(Bill of Materials)이 내부 라이브러리 버전을 자동으로 맞춰줍니다.<br>
버전을 직접 명시해야 하는 건 <strong>jjwt</strong>, <strong>Redisson</strong> 같은 서드파티 라이브러리뿐입니다.</p>
</blockquote></body></html><!--EndFragment-->
</body>
</html><html>
<body>
<!--StartFragment--><html><head></head><body><h1>Hyper-Reserve 기술 스택 버전 정리</h1>
<blockquote>
<p><strong>최종 수정일</strong>: 2026-03-03<br>
<strong>선정 기준</strong>: 2026년 기준 LTS 또는 안정 버전 우선</p>
</blockquote>
<hr>
<h2>핵심 런타임</h2>

기술 | 버전 | 선정 이유
-- | -- | --
Java | 21 (LTS) | 현재 LTS 버전. 가상 스레드(Virtual Threads) 정식 지원 (JEP 444). 다음 LTS는 25 (2025년 예정)
Spring Boot | 3.4.x | Java 21 + Spring 6.2 기반. 현시점 최신 안정 버전
Spring Framework | 6.2.x | Spring Boot 3.4에 내장
Gradle | 8.x | Spring Boot 3.4 공식 권장 빌드 도구 버전


<hr>
<h2>버전 호환성 체크포인트</h2>
<pre><code>Java 21
  └─ Spring Boot 3.4.x
       ├─ Spring Framework 6.2.x
       ├─ Spring Security 6.2.x
       ├─ Spring Data JPA (Hibernate 6.x)
       └─ Spring Data Redis

MySQL 8.4  ←→  mysql-connector-j (Spring Boot 3.4 내장)
Redis 7.2  ←→  Redisson 3.27.x
</code></pre>
<blockquote>
<p>⚠️ <strong>주의</strong>: Spring Boot 3.x는 <strong>Java 17 이상</strong>이 필수입니다.<br>
Java 11 이하에서는 동작하지 않습니다.</p>
</blockquote>
<hr>
<h2>build.gradle 버전 명시 예시</h2>
<pre><code class="language-groovy">plugins {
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
</code></pre>
<blockquote>
<p>💡 Spring Boot BOM(Bill of Materials)이 내부 라이브러리 버전을 자동으로 맞춰줍니다.<br>
버전을 직접 명시해야 하는 건 <strong>jjwt</strong>, <strong>Redisson</strong> 같은 서드파티 라이브러리뿐입니다.</p>
</blockquote></body></html><!--EndFragment-->
</body>
</html>