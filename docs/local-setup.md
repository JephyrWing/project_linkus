# LinkUs 로컬 실행

[← README로 돌아가기](../README.md)

## 구성

| 폴더 | 내용 |
|---|---|
| `project_linkus_front/` | React 19 + Vite 화면. Nginx 이미지로 빌드 |
| `project_linkus_back/` | Spring Boot 3.5 (Java 17) API 서버 |
| `infra/` | 로컬·운영 Docker Compose 파일 |
| `.github/workflows/deploy.yml` | `main` 머지 시 이미지 빌드·EC2 배포 |

## Docker Compose로 전체 실행

`infra/docker-compose.local.yml`은 MySQL 8.0, Redis 7.4, 백엔드, 프론트엔드를 함께 띄웁니다.

1. `infra/.env.local.back`에 백엔드 환경변수를 적습니다(아래 표 참고).
2. 셸 환경변수 또는 `infra/.env`에 `MYSQL_ROOT_PASSWORD`와 프론트엔드 빌드용 키를 넣습니다.
3. 아래 명령으로 실행한 뒤 `http://localhost`를 엽니다.

```sh
cd infra
docker compose -f docker-compose.local.yml up -d --build
```

| 포트 | 서비스 |
|---|---|
| `80` | 프론트엔드(Nginx) |
| `8080` | 백엔드 API |
| `3307` | MySQL (컨테이너 내부 3306) |
| `6379` | Redis |

## 환경변수

값은 저장소에 올리지 않습니다. 이름만 정리했습니다.

| 구분 | 변수 |
|---|---|
| DB | `DB_URL`, `DB_USER`, `DB_PW` |
| Redis | `REDIS_ENDPOINT`, `REDIS_PORT`, `REDIS_PW` |
| 인증 | `JWT_SECRET`, `KAKAO_REST_API_KEY`, `KAKAO_CLIENT_SECRET`, `KAKAO_REDIRECT_URI`, `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `GOOGLE_REDIRECT_URI` |
| 파일·기타 | `S3_REGION`, `S3_BUCKET`, S3 접근 키, `CORS_ALLOWED_ORIGINS` |
| 프론트엔드 빌드 | `VITE_KAKAOMAP_KEY`, `VITE_KAKAO_REST_API_KEY`, `VITE_KAKAO_REDIRECT_URI`, `VITE_GOOGLE_CLIENT_ID`, `VITE_GOOGLE_REDIRECT_URI`, `VITE_EMAILJS_SERVICE_ID`, `VITE_EMAILJS_TEMPLATE_ID`, `VITE_EMAILJS_PUBLIC_KEY` |

## 따로 실행

```sh
# 백엔드 (MySQL·Redis가 먼저 떠 있어야 함)
cd project_linkus_back
./gradlew bootRun

# 프론트엔드
cd project_linkus_front
npm install
npm run dev
```

## 브랜치 규칙

`feature/*` 브랜치에서 작업해 `develop`으로 PR을 보내고, 운영 반영은 `develop` → `main` PR로 합니다. `main`에 백엔드·프론트엔드·`infra` 변경이 머지되면 GitHub Actions가 Docker Hub에 이미지를 올리고 EC2에 배포합니다.
