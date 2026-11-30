# GDGhost Server

GDGoC SMU 부원 커뮤니티 **GDGhost**의 백엔드입니다. 서비스 소개와 화면은 [조직 페이지](https://github.com/Perfourmance)에 있습니다.

| 항목 | 내용 |
| --- | --- |
| 스택 | Java 21 · Spring Boot 4.1 · Spring Security · JPA · MySQL 8.4 · Flyway |
| 규모 | API 129개 · 테이블 38개 · 마이그레이션 V1–V10 · 통합 테스트 1,021개 |
| 상태 | 기능 전부 구현 · 시연 배포 후 종료 |

## 주요 기능

| 영역 | 내용 |
| --- | --- |
| 인증 | 초대 코드 + 이메일 인증 가입 · 아이디 로그인 · HttpOnly 쿠키 + 서버 저장 토큰(JWT 아님) · CSRF |
| 질문 · 답변 | 답변 트리 · 채택 · 익명 별칭(`익명1` · `익명2`) · 신고 숨김과 복구 |
| AI 라우팅 | 1시간 미답변 → 운영진, 3시간 → 맞는 선배 1–3명. 22–08시 이월 · 1인 하루 3건 · 질문당 5명 |
| 선배 찾기 | Workers AI `bge-m3` 임베딩 코사인 + 규칙 점수(경험 · 분야 · 학과 · 이력). 가중치는 설정 파일 |
| 알림 | 앱 내 알림 · 웹 푸시(VAPID) · 디스코드 웹훅 3채널 · Gmail SMTP |
| 콘텐츠 | 일정 · 모집(정원 잠금 · 자동 마감) · 이벤트 인증 · 공유 · 피드 · 전체 검색(MySQL FULLTEXT) |
| 사진 | Cloudflare R2 비공개 버킷 · presigned 업로드 · 정각 단위 서명 주소 |
| 운영 · 어드민 | 공지 · 필독 확인 · 정지 · 운영진 지정 · 졸업 처리 · 운영 기록 · 에러/배치/AI 로그 · 라우팅 CSV |

## 설계에서 신경 쓴 것

- **부작용은 커밋 뒤에** — 디스코드 · 푸시 · 임베딩은 도메인 이벤트(`AFTER_COMMIT` + `@Async`)로 보내 실패해도 요청은 성공. 앱 내 알림만 같은 트랜잭션에 저장해 유실 없음
- **중복 제출 · 남용 막기** — 만드는 POST는 `Idempotency-Key` 필수, API마다 요청 제한(429 + `Retry-After`)
- **목록은 쿼리 한 번** — 페이지 id를 모아 `IN` 한 번으로 읽어 N+1 없음. 답변 트리는 한 번 읽어 메모리에서 조립
- **권한은 서버에서** — 비회원에게는 같은 주소에서 본문 없는 모양을 돌려주고, 권한은 요청마다 다시 확인
- **에러 형식 통일** — RFC 7807 `application/problem+json` + 에러 코드 54개
- **배치 기록** — 10분 라우팅 · 임베딩 재시도 · 09시 요약 · 새벽 정리 등 배치마다 `batch_log`를 남기고 실패는 개발자 디스코드로

## 패키지

```
com.gdghost
├── auth · invite · member · tag           가입 · 로그인 · 프로필
├── question · routing · embedding          질문 · AI 라우팅 · 임베딩
├── notice · notification · report          공지 · 알림 · 신고
├── schedule · recruit · event · upload     일정 · 모집 · 이벤트 · 사진
├── share · feed · search · coffee · home   공유 · 피드 · 검색 · 커피챗 · 홈
├── ops · admin                             운영 · 어드민
└── common                                  보안 · 에러 · 페이지 · 요청 제한 · 멱등 · 디스코드 · 메일 · 푸시 · 배치
```

엔티티 하나는 JPA Repository, 조인 · 집계는 JDBC Reader로 나눴습니다.

## 실행

Docker가 필요합니다.

```bash
cp .env.example .env          # DB 칸만 채우면 됩니다. 메일 · 디스코드 · 푸시 · AI · R2는 비워 두면 보내지 않고 로그에 찍습니다
docker compose up -d          # 로컬 MySQL (127.0.0.1:3307)
./gradlew bootRun             # http://localhost:8080
open http://localhost:8080/swagger-ui/index.html   # API 문서 (운영 프로필에서는 꺼짐)
```

## 테스트

```bash
./gradlew test                # Testcontainers MySQL로 통합 테스트 (Docker 필요)
```

PR마다 GitHub Actions가 빌드 + 테스트를 돌리고, 통과해야 `main`에 합칠 수 있습니다. 작업 순서는 [CONTRIBUTING.md](CONTRIBUTING.md).

## 운영 환경변수

`SPRING_PROFILES_ACTIVE=prod`에서는 아래가 하나라도 없으면 서버가 뜨지 않습니다.

| 이름 | 용도 |
| --- | --- |
| `DB_URL` · `DB_USERNAME` · `DB_PASSWORD` | MySQL |
| `MAIL_USERNAME` · `MAIL_PASSWORD` | Gmail SMTP (앱 비밀번호) |
| `WEB_URL` | 프론트 주소 (메일 링크 · 푸시) |
| `DISCORD_MEMBER_WEBHOOK_URL` · `DISCORD_STAFF_WEBHOOK_URL` · `DISCORD_DEV_WEBHOOK_URL` | 디스코드 채널 3개 |
| `VAPID_PUBLIC_KEY` · `VAPID_PRIVATE_KEY` | 웹 푸시 |
| `CLOUDFLARE_ACCOUNT_ID` · `WORKERS_AI_API_TOKEN` | 임베딩 |
| `R2_ACCOUNT_ID` · `R2_ACCESS_KEY_ID` · `R2_SECRET_ACCESS_KEY` · `R2_BUCKET` | 사진 |

처음 시작할 때만 `BOOTSTRAP_INVITE_CODE` · `BOOTSTRAP_GENERATION` · `BOOTSTRAP_DEV_LOGIN_IDS`로 첫 개발자와 운영진을 만듭니다.

## 다시 운영하려면

시연 배포(Railway + Cloudflare Workers)는 내렸습니다. 상시 운영에 필요한 일은 열린 이슈로 남겨 두었습니다.

- [M7 서버 배포](../../milestone/8) — 상시 서버 · 도메인 · HTTPS · 운영 DB 백업 · CD · 첫 시작 체크리스트
- [M14 출시 점검](../../milestone/15) — 흐름 전체 점검 · 보안 점검 · 운영 인계 문서
