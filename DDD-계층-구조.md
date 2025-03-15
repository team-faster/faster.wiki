```
faster
 ├── gateway (API Gateway - 인증/인가 담당)
 │   ├── filter (JWT 필터, 인증 필터)
 │   ├── config (Spring Cloud Gateway 설정)
 │   ├── GatewayApplication (게이트웨이 메인 애플리케이션)
 │
 ├── auth (Auth 서비스 - 로그인, JWT 발급/갱신 담당)
 │   ├── app (Application Layer)
 │   │   ├── application
 │   │   │   ├── dto
 │   │   │   ├── usecase (로그인, 토큰 발급 등)
 │   ├── domain (Domain Layer)
 │   │   ├── entity (UserCredential, RefreshToken 등)
 │   │   ├── repository (토큰 저장소, 사용자 인증 정보)
 │   │   ├── service (JWT 발급, OAuth2 인증 등)
 │   ├── infrastructure (Infrastructure Layer)
 │   │   ├── persistence (DB, Redis 등)
 │   │   ├── external (OAuth2, OpenID, 외부 인증 연동)
 │   ├── presentation (Presentation Layer)
 │   │   ├── controller (로그인, 회원가입, 토큰 갱신 API)
 │   │   ├── dto (Request/Response DTO)
 │   │   ├── handler (예외 처리)
 │   ├── config (Spring Security 설정)
 │   ├── AuthApplication
 │
 ├── user (User 서비스 - 유저 정보 관리)
 │   ├── app (Application Layer)
 │   │   ├── application
 │   │   │   ├── dto
 │   │   │   ├── usecase (회원 정보 조회, 변경 등)
 │   ├── domain (Domain Layer)
 │   │   ├── entity (User)
 │   │   ├── repository (UserRepository)
 │   │   ├── service (유저 비즈니스 로직)
 │   ├── infrastructure (Infrastructure Layer)
 │   │   ├── persistence (DB 관련)
 │   ├── presentation (Presentation Layer)
 │   │   ├── controller (유저 정보 API)
 │   │   ├── dto (Request/Response DTO)
 │   ├── config (설정)
 │   ├── UserApplication
```