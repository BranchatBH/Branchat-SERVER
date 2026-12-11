# Branchat Server

Branchat은 긴 AI 대화의 특정 지점에서 새 대화를 시작하고, 여러 갈래를 폴더에 정리할 수 있는 Chrome 확장입니다. 이 저장소는 확장이 사용하는 대화 트리, 맥락 요약, 회원 및 인증 API를 제공합니다.

## 대화 분기 방식

1. 채팅과 폴더를 부모·자식 관계가 있는 노드로 저장합니다.
2. 새 분기를 만들 때 원본 채팅과 분기 위치를 기록합니다.
3. 부모 대화의 요약은 필요한 시점에 생성해 캐시합니다. 이후 분기에서는 이 요약을 재사용할 수 있습니다.

Google OAuth로 로그인하고 JWT로 API를 인증합니다. Redis는 리프레시 토큰과 로그아웃한 토큰을 관리합니다.

```mermaid
flowchart LR
    A["Chrome 확장"] --> B["Spring Boot API"]
    B --> C["PostgreSQL · 채팅과 폴더"]
    B --> D["Redis · 토큰"]
    B --> E["Groq · 대화 요약"]
```

| API | 동작 |
| --- | --- |
| `POST /api/v1/nodes/chat` | 채팅을 생성합니다. 분기 요청에는 원본 채팅 ID와 분기 위치를 전달합니다. |
| `POST /api/v1/nodes/folder` | 대화 목록을 정리할 폴더를 생성합니다. |
| `POST /api/v1/auth/login/google` | Google OAuth 인증 후 서비스 토큰을 발급합니다. |
| `POST /api/v1/auth/refresh` · `POST /api/v1/auth/logout` | 세션을 갱신하거나 종료합니다. |

## 로컬 실행

Java 17, PostgreSQL, Redis가 필요합니다. `local` 프로필은 Redis의 `localhost:6379`에 연결합니다. 환경 변수 또는 저장소 루트의 로컬 `.env` 파일에 아래 설정을 지정합니다.

| 용도 | 변수 |
| --- | --- |
| PostgreSQL | `LOCAL_SPRING_DATASOURCE_URL`, `LOCAL_SPRING_DATASOURCE_USERNAME`, `LOCAL_SPRING_DATASOURCE_PASSWORD` |
| Redis | `REDIS_PASSWORD` |
| Google OAuth | `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `GOOGLE_REDIRECT_URI` |
| JWT 서명 | `JWT_SECRET_KEY` (32바이트 이상을 Base64로 인코딩한 값) |
| 맥락 요약 | `GROQ_API_KEY` |

```sh
SPRING_PROFILES_ACTIVE=local bash gradlew bootRun
```

서버의 상태는 [`/actuator/health`](http://localhost:8080/actuator/health)에서 확인할 수 있습니다. 프로필별 설정은 [`src/main/resources`](src/main/resources)에 있습니다.

## 코드 구성

| 경로 | 역할 |
| --- | --- |
| [`domain/node`](src/main/java/com/b/h/Branchat/domain/node) | 채팅·폴더 트리와 분기 |
| [`domain/summarize`](src/main/java/com/b/h/Branchat/domain/summarize) | 분기 맥락 요약 |
| [`domain/auth`](src/main/java/com/b/h/Branchat/domain/auth) | 로그인, 토큰 갱신, 로그아웃 |
| [`infra/client`](src/main/java/com/b/h/Branchat/infra/client) | Google OAuth 및 Groq 연동 |

## 빌드와 배포 구성

```sh
bash gradlew test
bash gradlew bootJar
```

[Dockerfile](Dockerfile)은 실행 이미지를 만들고 [GitHub Actions](.github/workflows/ci-cd.yml)는 이미지를 빌드합니다. 운영 배포는 `main`에 푸시될 때 CodeDeploy로 실행됩니다.

[Chrome 확장 저장소](https://github.com/BranchatBH/Branchat) · [OAuth 콜백 웹](https://github.com/BranchatBH/Branchat-web)
