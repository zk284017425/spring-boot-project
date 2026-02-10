# Spring Boot 4.0.2 Project

Spring Boot 4.0.2를 사용한 마이크로서비스 프로젝트입니다.

## 기술 스택

- **Spring Boot**: 4.0.2
- **Java**: 21
- **Build Tool**: Gradle (Groovy)
- **Dependencies**:
  - Spring Web
  - Spring Boot Actuator
  - Spring Cloud Consul Discovery
  - Spring Cloud Config Client
  - Lombok

## 프로젝트 구조

```
spring-boot-project/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/example/demo/
│   │   │       ├── DemoApplication.java
│   │   │       └── controller/
│   │   │           └── HelloController.java
│   │   └── resources/
│   │       └── application.yml
│   └── test/
│       └── java/
│           └── com/example/demo/
│               └── DemoApplicationTests.java
├── build.gradle
├── settings.gradle
└── .gitignore
```

## 실행 방법

### 1. Gradle을 사용한 실행
```bash
./gradlew bootRun
```

### 2. JAR 파일 빌드 및 실행
```bash
./gradlew build
java -jar build/libs/spring-boot-project-0.0.1-SNAPSHOT.jar
```

## 엔드포인트

### API 엔드포인트
- `GET /api/hello` - 간단한 Hello 메시지 반환

### Actuator 엔드포인트
- `GET /actuator/health` - 애플리케이션 헬스 체크
- `GET /actuator/info` - 애플리케이션 정보
- `GET /actuator/metrics` - 메트릭 정보

## 설정

### Consul 설정
기본적으로 `localhost:8500`에서 실행되는 Consul에 연결됩니다.

### Config Server 설정
기본적으로 `localhost:8888`에서 실행되는 Config Server에 연결됩니다.

### 포트
애플리케이션은 기본적으로 `8080` 포트에서 실행됩니다.

## 주의사항

Consul과 Config Server를 사용하려면 해당 서버들이 먼저 실행되어야 합니다. 
개발 환경에서 이들 없이 실행하려면 `application.yml`에서 다음과 같이 설정을 비활성화할 수 있습니다:

```yaml
spring:
  cloud:
    consul:
      discovery:
        enabled: false
    config:
      enabled: false
```
