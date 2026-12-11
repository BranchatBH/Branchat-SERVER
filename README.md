# Branchat Server

Branchat은 긴 AI 대화의 특정 지점에서 새 대화를 시작하고, 여러 갈래를 폴더에 정리할 수 있는 Chrome 확장입니다. 이 저장소는 확장이 사용하는 대화 트리, 맥락 요약, 회원 및 인증 API를 제공합니다.

## 대화 분기 방식

1. 채팅과 폴더를 부모·자식 관계가 있는 노드로 저장합니다.
2. 새 분기를 만들 때 원본 채팅과 분기 위치를 기록합니다.
3. 부모 대화의 요약은 필요한 시점에 생성해 캐시합니다. 이후 분기에서는 이 요약을 재사용할 수 있습니다.

Google OAuth로 로그인하고 JWT로 API를 인증합니다. Redis는 리프레시 토큰과 로그아웃한 토큰을 관리합니다.

## 로컬 실행

Java 17, PostgreSQL, Redis가 필요합니다. `local` 프로필은 Redis의 `localhost:6379`에 연결합니다. 환경 변수 또는 저장소 루트의 로컬 `.env` 파일에 아래 설정을 지정합니다.

| 용도 | 변수 |
| --- | --- |
| PostgreSQL | `LOCAL_SPRING_DATASOURCE_URL`, `LOCAL_SPRING_DATASOURCE_USERNAME`, `LOCAL_SPRING_DATASOURCE_PASSWORD` |
| Redis | `REDIS_PASSWORD` |
| Google OAuth | `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `GOOGLE_REDIRECT_URI` |
| JWT 서명 | `JWT_SECRET_KEY` |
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

[Chrome 확장 저장소](https://github.com/BranchatBH/Branchat)
