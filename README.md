<div align="center">

<img src="docs/images/readme-banner.svg" alt="LinkUs - 지도 위에서 주변 이야기를 찾고, 그 자리에서 대화합니다" width="100%">

현재 위치를 기준으로 <b>지도 위의 게시물</b>과 <b>반경 5km의 최근 대화</b>를 보고,<br>
같은 장소에서 바로 글을 남기고 이야기하는 위치 기반 커뮤니티 웹 서비스

[![시연 영상](https://img.shields.io/badge/시연_영상-Google_Drive-3b7fb6?style=for-the-badge)](https://drive.google.com/file/d/1yFIcC6rq7uP3oXhpf3Zs-E2tLZTvvJkB/view)
[![로컬 실행](https://img.shields.io/badge/로컬_실행-docs-555555?style=for-the-badge)](docs/local-setup.md)

[🏆 핵심 성과](#results) · [🧩 핵심 기능](#features) · [🛠 기술 스택](#stack) · [👥 팀 구성](#team) · [📅 일정](#schedule) · [🚀 CI/CD](#cicd)

</div>

<br>

<a name="results"></a>
<h2 align="center">🏆 핵심 성과</h2>

<p align="center">
  <img src="docs/images/readme-results.png" alt="핵심 성과: 요구사항 59건, WBS 업무 98건, 위치 채팅 반경 5km·유지 60초, REST API 48개" width="100%">
</p>

<details>
<summary><b>측정 조건과 설명 보기</b></summary>

<br>

> 요구사항·WBS 수치는 팀 원본 문서(Google Drive)에서, 기능 수치는 `develop` 커밋 `50dbf91`의 코드에서 가져왔다.

- **요구사항 59건을 우선순위로 나눴다.** P0 34건 · P1 13건 · P2 12건. 이 수치는 정의한 요구사항의 수이며, 구현이나 검증을 마친 기능 수와는 구분한다.
- **4주 동안 WBS 업무 98건을 진행했다.** 2026.06.08 – 07.02에 5인(Front 2 · Back 2 · Lead 1)이 분석·설계 → 핵심 구현 → 운영 기능 → 검증·배포 순으로 진행했다.
- **위치 채팅은 Redis GEO로 조회한다.** 채팅은 MySQL에 저장하고, Redis GEO 셋에서 현재 위치 반경 5km 안의 대화를 찾는다. 최근 대화 키는 60초 동안 유지한다.
- **비회원도 둘러볼 수 있다.** 채팅 전송과 게시물 목록 조회는 로그인 없이 가능하고, 게시물 작성·좋아요처럼 회원 권한이 필요한 행동에서 로그인을 안내한다. 관리자 API는 `ADMIN` 권한만 접근한다.
- **운영 흐름까지 연결했다.** 신고 접수 → 관리자 확인(미처리·처리 구분) → 게시물·채팅 삭제 → 회원 제재로 이어지고, 제재된 회원은 글쓰기와 재가입이 막힌다.
- **한계:** 활성 사용자 수·전환율·재방문율 같은 사용자 지표는 측정하지 않았다. 앱 실행·빌드·E2E 테스트를 통한 추가 검증도 후속 과제다.

</details>

<br>

<a name="features"></a>
<h2 align="center">🧩 핵심 기능</h2>

<p align="center">
  <img src="docs/images/readme-features.png" alt="핵심 기능 6가지: 지도 게시물, 로드뷰 탐색, 위치 채팅, 회원·인증, 신고·제재, 관리자" width="100%">
</p>

<details>
<summary><b>기능별 상세 설명 보기</b></summary>

<br>

> 게시물과 위치 채팅은 모두 위치를 쓰지만 목적이 다르다. 게시물은 남겨 둔 내용을 찾아보는 기능, 위치 채팅은 주변의 최근 대화를 확인하는 기능이라 화면을 나누고, 화면을 옮겨도 보고 있던 장소를 놓치지 않도록 설계했다.

#### 1. 지도 게시물 (`/roadpost`)
- 현재 위치를 중심으로 지도에 게시물 마커를 보여 주고, 장소를 골라 사진과 함께 글을 남긴다. 사진은 Amazon S3에 저장한다.
- 좋아요·수정·삭제와 게시물 마커 꾸미기를 지원하고, 작성 중인 임시 마커는 동그란 링으로 게시물 마커와 구분한다.

#### 2. 로드뷰 탐색
- 카카오 로드뷰로 주변 모습을 살펴보고, 로드뷰 위에서 게시물 카드를 확인한다.
- 지도·로드뷰 모드와 글쓰기 상태가 충돌하지 않도록 모드를 분리하고, 게시물 카드와 작성 데이터를 공통 구조로 정리했다.

#### 3. 위치 채팅 (`/mappost`)
- 지금 있는 위치에서 바로 메시지를 보내고, 반경 5km 안의 최근 대화를 지도에서 확인한다.
- 비회원도 전송할 수 있으며, 채팅 내용은 금칙어 목록으로 검사한다.

#### 4. 회원·인증
- 아이디 중복 확인과 이메일 인증을 거쳐 가입하고, JWT로 로그인한다. 카카오·구글 소셜 로그인을 지원한다.
- 마이페이지에서 활동 기록을 보고 정보를 수정한다. 처음 방문하면 튜토리얼로 주요 기능을 안내한다.

#### 5. 신고·제재
- 게시물과 채팅을 신고할 수 있고, 금칙어 596개 목록으로 채팅을 거른다.
- 제재된 회원은 게시물 작성 시 사유와 함께 경고를 받고, 탈퇴 후에도 제재 기록이 남아 재가입이 막힌다.

#### 6. 관리자
- 회원·게시물·채팅을 조회하고 삭제하며, 신고를 미처리·처리로 나눠 확인하고 처리 상태를 바꾼다.
- 금칙어를 추가·삭제하고 회원 제재를 관리한다.

</details>

<br>

<a name="stack"></a>
<h2 align="center">🛠 기술 스택</h2>

<p align="center">
  <img src="docs/images/readme-stack.png" alt="기술 스택: React 19, Kakao Maps SDK, Spring Boot 3.5, MySQL(RDS), Redis GEO, Amazon S3, Docker, GitHub Actions, AWS EC2 및 요청 흐름" width="100%">
</p>
<br>

<a name="team"></a>
<h2 align="center">👥 팀 구성</h2>

<p align="center">
  <img src="docs/images/readme-team.png" alt="팀 구성: 최진우(Lead), 김수현(Front), 백가연(Front), 김창진(Back), 윤소미(Back)" width="100%">
</p>
<br>

<a name="schedule"></a>
<h2 align="center">📅 일정</h2>

<p align="center">
  <img src="docs/images/readme-schedule.png" alt="WBS 기준 4주 일정: 분석·설계, 핵심 구현, 운영·경험, 검증·배포 (2026-06-08 ~ 07-02)" width="100%">
</p>

<p align="center">요구사항·WBS·스토리보드는 Google Drive에, 구현과 변경 기록은 GitHub에 남겼고, 논의는 Slack으로 했습니다.</p>

<br>

<a name="cicd"></a>
<h2 align="center">🚀 CI/CD 파이프라인</h2>

<p align="center"><code>feature/*</code> → <code>develop</code> → <code>main</code> 순서로 머지하고, <code>main</code>에 머지되면 EC2에 자동 배포됩니다.</p>

<p align="center">
  <img src="docs/images/readme-cicd.png" alt="CI/CD 파이프라인: 이미지 빌드, EC2 배포, 정리 단계와 이벤트별 배포 규칙" width="100%">
</p>

<details>
<summary><b>배포 구성 · 한계 보기</b></summary>

<br>

| 단계 | 내용 |
|---|---|
| 1. 이미지 빌드 | `project_linkus_back` · `project_linkus_front`를 매트릭스로 병렬 빌드해 Docker Hub에 `latest`와 커밋 SHA 태그로 올림 |
| 2. EC2 배포 | SSH로 접속해 두 이미지를 받고 `infra/docker-compose.prod.yml`로 다시 띄움 |
| 3. 정리 | `docker image prune`으로 쓰지 않는 이미지 정리 |

- **운영 구성:** Nginx 컨테이너가 화면을 제공하고 `/api`를 Spring Boot로 넘긴다. DB는 Amazon RDS의 MySQL, 채팅 위치·제재 캐시는 Redis 7.4 컨테이너를 쓴다.
- **비밀값은 GitHub Secrets로 넣는다.** 카카오 지도·로그인, 구글 로그인, EmailJS 키는 프론트엔드 빌드 인자로, DB·Redis 접속 정보는 서버의 `.env.prod`로 관리한다.
- **한계:** 파이프라인에 자동 테스트 단계가 없어, 빌드가 되면 그대로 배포된다. 테스트 자동화는 후속 과제다.

</details>
