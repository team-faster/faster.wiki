```
faster
 ├── user
 │   ├── app (Application Layer)
 │   │   ├── auth
 │   │   ├── exception
 │   │   ├── global
 │   │   ├── user
 │   │   │   ├── application
 │   │   │   │   ├── dto
 │   │   │   │   ├── usecase (애플리케이션 서비스, 유즈케이스)
 │   ├── domain (Domain Layer)
 │   │   ├── entity (도메인 모델, JPA 엔티티)
 │   │   ├── repository (도메인 모델 저장소 인터페이스)
 │   │   ├── service (핵심 비즈니스 로직, 도메인 서비스)
 │   ├── infrastructure (Infrastructure Layer)
 │   │   ├── persistence (JPA, Redis, DB 관련 코드)
 │   │   ├── external (외부 API 연동, API 클라이언트)
 │   │   ├── security (보안 관련, 인증/인가 처리)
 │   ├── presentation (Presentation Layer)
 │   │   ├── controller (API 컨트롤러)
 │   │   ├── dto (Request/Response DTO)
 │   │   ├── handler (예외 및 이벤트 핸들러)
 │   ├── config (프로젝트 설정, Spring Config 등)
 │   ├── UserApplication (메인 애플리케이션)
```