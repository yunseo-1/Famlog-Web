# Famlog-Web 시작 인계 (백엔드 세션 → 웹 앱 세션, 2026-12-15)

> 이 문서는 백엔드 저장소(`~/IdeaProjects/Famlog-BE`, GitHub `yunseo-1/Famlog-BE` 공개) 기준으로 정리했다.
> 자세한 계약은 아래 "원본 파일"을 직접 읽는다. 값(키·토큰)은 이 문서에 없다.

## 0. 결정된 것 (HANDOFF 결정 로그 11/30, 사용자 결정)

- 목적: 아이폰 가족(Android 앱을 못 쓰는 사람)이 쓰는 **PWA**
- 새 저장소 `Famlog-Web` (아직 없음), **React + TypeScript + Vite**
- 배포: **GitHub Pages**, 주소 **`https://app.famlog.kr`** (가비아 DNS에 `app` CNAME → `yunseo-1.github.io` 추가 필요, 아직 안 함)
- 아이폰 웹 푸시: iOS 16.4+, Safari "홈 화면에 추가" 뒤에만 된다
- 이 Mac은 2026-12 말 반납. 작업은 GitHub에 자주 올린다

## 1. 원본 파일 (Famlog-BE)

| 무엇 | 경로 |
|---|---|
| API 계약 전체 (OpenAPI 3) | `docs/api/openapi.yaml` |
| 앱 연동 규칙 (채팅·미디어·푸시·초대·계정 삭제 등) | `docs/handoff/HANDOFF.md` 6장 아래 "앱 참고" 절들 |
| 통합 사양서 (화면·기능 ID·인수 기준) | `docs/spec/` (`README.md`가 색인, 화면은 `03-screens.md`) |
| 디자인 토큰·Figma 지도 | `docs/design/` (`figma-map.md`, 토큰). 임의 hex 하드코딩 금지 규칙은 앱과 같게 |
| 웹 관련 서버 설정 | `src/main/resources/application-local.yml`(로컬), `infra/prod/docker-compose.yml`(운영 `WEB_APP_URL`) |

## 2. 서버 주소

| 환경 | REST | WebSocket |
|---|---|---|
| 운영 | `https://api.famlog.kr/api/v1/` | `wss://api.famlog.kr/ws` |
| 로컬 | `http://localhost:8080/api/v1/` (Famlog-BE에서 `./gradlew bootRun`, 인프라는 CLAUDE.md 7장) | `ws://localhost:8080/ws` |

- **CORS·`/ws` 허용 출처**: 운영은 `https://app.famlog.kr`만. 로컬 서버는 기본 `http://localhost:5173`(Vite 기본 포트).
  → 개발은 **로컬 서버 + Vite 5173** 으로 한다. 운영 API를 localhost 에서 부르면 CORS로 막힌다.
- 응답 시간은 `+09:00` ISO-8601. 오류는 `ErrorResponse {code, message, ...}`, `code`로 구분한다.

## 3. 로그인

공통: `POST /api/v1/auth/{provider}/login` `{providerToken, device}` → 200 `AuthResponse {tokens, user}`.
가입 전이면 404 `USER_NOT_REGISTERED` → `POST /api/v1/auth/{provider}/signup`(약관·14세 이상 확인 포함, 스키마는 openapi).
`device` = `{deviceId: 설치마다 무작위(브라우저 localStorage), deviceName?: "iPhone Safari" 등, platform: "WEB"}`.
토큰 갱신 `POST /auth/refresh`, 로그아웃 `POST /auth/logout`.

**Google** (provider `google`)
- Google Identity Services(GIS)로 **ID 토큰**을 받아 `providerToken`으로 보낸다.
- 클라이언트 ID: Firebase 프로젝트 `affable-curve-514603-j7`의 **웹 클라이언트** `911685621127-69dd….apps.googleusercontent.com` (서버 `GOOGLE_CLIENT_ID` 첫 번째 값과 같다. 공개 값이라 빌드 설정에 넣어도 된다. 전체 값은 로컬 `Famlog-BE/infra/.env`).
- Google 콘솔 → 그 웹 클라이언트 → **승인된 JavaScript 원본**에 `https://app.famlog.kr`, `http://localhost:5173` 추가 필요 (사용자가 직접).
- 동의 화면이 테스트 모드: 테스트 사용자(부모님 Gmail 2개)만 로그인 가능.

**카카오** (provider `kakao`, 리디렉트 방식)
1. 브라우저를 `https://kauth.kakao.com/oauth/authorize?client_id={카카오 REST API 키}&redirect_uri={웹 앱}/auth/kakao&response_type=code`로 보낸다.
2. `{웹 앱}/auth/kakao?code=...`로 돌아오면 `POST /api/v1/auth/kakao/web-token {code, redirectUri}` → `{providerToken…}` (스키마 `KakaoWebTokenResponse`).
   서버가 카카오와 코드를 교환한다(클라이언트 시크릿은 서버에만). 등록 안 된 redirectUri 400, 만료·재사용 코드 401 `AUTH_INVALID`. IP당 분당 10회 제한.
3. 받은 `providerToken`으로 위 공통 login/signup.
- 서버 허용 Redirect URI: 운영 `https://app.famlog.kr/auth/kakao`, 로컬 `http://localhost:5173/auth/kakao`.
- 카카오 디벨로퍼스: 플랫폼 > Web 사이트 도메인과 카카오 로그인 > Redirect URI에 위 두 주소 등록 필요 (사용자 확인).
- 카카오 REST API 키는 재발급 예정(노출됨). 새 키는 사용자가 넣는다. 피어 메시지·채팅으로 주고받지 않는다.

## 4. 실시간 채팅 (STOMP, SockJS 없음)

- 연결 `/ws`, CONNECT 헤더 `Authorization: Bearer {accessToken}`, 하트비트 10초. 이벤트 형식 `{type, data}`.
- 보내기 `/pub/groups/{groupId}/messages {clientMessageId(UUID), body(≤2000자), replyToId?}`, 읽음 `/pub/groups/{groupId}/read {lastReadSeq}`
- 받기 `/sub/groups/{groupId}` → `message.created`·`message.deleted`·`read.updated`·`reaction.updated`·`media.updated`
- 개인 `/user/queue/events` → `error {code, message, clientMessageId}`, `message.created`(재전송 확인), `session.revoked`
- ERROR 프레임 `message` 헤더 = 에러 코드. `AUTH_TOKEN_EXPIRED`면 재발급 후 재연결.
- **seq 순서로 정렬**, 빈 곳·재연결 때 `GET /groups/{id}/messages?afterSeq={마지막 seq}`. 전송 초당 5개 제한(`RATE_LIMITED` → 같은 clientMessageId로 재시도).
- 전체 규칙: HANDOFF "실시간 채팅 규칙 (S8, 앱 S10 참고)", 사양서 11.4.

## 5. 사진 보내기

1. `POST /api/v1/media/upload-urls {groupId, items:[{mimeType, size}]}` → `items[].{mediaId, uploadUrl, headers, expiresAt}`(10분). 사진 jpeg·png·webp·heic·heif 30MB, 한 번에 30개 (아이폰 사진은 HEIC가 많다)
2. 브라우저에서 S3로 직접 `PUT`, **응답의 headers(Content-Type)를 그대로** 넣고 크기도 신고한 값과 같게 (미디어 버킷 CORS는 `https://app.famlog.kr`만 GET·PUT·HEAD 허용 → `infra/prod/aws/media-bucket-cors.json`. 로컬은 SeaweedFS)
3. `POST /api/v1/media/{id}/complete`
4. STOMP `/pub/groups/{id}/messages {clientMessageId, type:"IMAGE", mediaIds:[...]}` (1~30장)
5. 보기 `GET /api/v1/media/{id}/content?variant=THUMB_S|THUMB_M|THUMB_L|ORIGINAL` (Authorization 헤더 필요 → 302). `<img src>`에 헤더를 못 넣으니 fetch → blob URL로 보여 준다. READY 전에는 404, 썸네일은 `media.updated`로 나중에 온다.

## 6. 초대·참여

- 초대 링크 `https://famlog.kr/invite/{code}`는 서버 안내 페이지. [웹 앱에서 열기]가 **`{웹 앱}/join?code={code}`** 로 보낸다 → 로그인 뒤 코드를 채운 참여 화면.
- 참여 `POST /api/v1/groups/join` (스키마는 openapi). 자동 참여는 하지 않는다(사용자가 확인).
- GitHub Pages는 SPA 라우팅이 없으니 `/join`, `/auth/kakao`, `/open` 직접 접속을 위해 `404.html` 리디렉트 처리 필요.

## 7. 웹 푸시 (FCM)

- 서버는 Firebase Admin(같은 Firebase 프로젝트 `affable-curve-514603-j7`)으로 보낸다. WEB 기기에는 data에 더해 `webpush.notification`(제목·본문·아이콘)을 붙인다.
- 웹 앱: Firebase JS SDK `getToken(messaging, {vapidKey, serviceWorkerRegistration})` → `PUT /api/v1/devices/token {token, appVersion?}` (204). 앱 시작 때마다 PUT.
- 필요한 값 (사용자가 Firebase 콘솔에서): **웹 앱 등록 → firebaseConfig**, **Cloud Messaging → 웹 푸시 인증서(VAPID 공개 키)**. 둘 다 공개 값.
- 알림 아이콘 `{웹 앱}/icons/icon-192.png` (이 경로에 파일 필요), 누르면 `{웹 앱}/open?type=&groupId=&messageId=|scheduleId=|exportId=` → 해당 화면으로.
- data 키 목록·받는 사람 규칙은 HANDOFF "푸시 규칙" 표.
- 서비스 워커는 `firebase-messaging-sw.js`(루트). iOS는 홈 화면 추가 + 사용자 동작(버튼 클릭) 안에서 권한 요청.

## 8. 그 밖에

- `GET /api/v1/app/config` (헤더 `X-Platform: WEB`) → 최소 버전·공지·기능 상태(`features`). 강제 업데이트 426 규칙은 HANDOFF.
- 현재 그룹: `GET/PUT /users/me/current-group`. 채팅 탭만 전체 그룹, 나머지 탭은 현재 그룹만 (CLAUDE.md 절대 규칙).
- 개인정보: 메시지 본문·토큰을 콘솔 로그·분석 도구에 남기지 않는다. 토큰 저장 위치(메모리/IndexedDB 등)는 웹 세션에서 정하고 사용자 확인.
- AI 결과 화면에는 "AI 제안" 표시와 [신고] (사양서 07 §7.2).

## 9. 처음 범위 제안 (웹 세션에서 계획·사용자 승인 후)

로그인(Google·카카오) → 가입 → 초대 코드 참여 → 채팅(실시간·내역) → 사진 보내기·보기 → PWA(manifest·아이콘·홈 화면 추가) → 웹 푸시 → GitHub Pages + `app.famlog.kr`.
캘린더·장소·앨범 등은 다음 단계.

## 10. 사용자가 해야 할 설정 모음

- [ ] GitHub에 `Famlog-Web` 저장소 만들기(공개면 Pages 무료), Pages 사용자 지정 도메인 `app.famlog.kr`
- [ ] 가비아 DNS: `app` CNAME → `yunseo-1.github.io`
- [ ] Google 웹 클라이언트 승인된 JavaScript 원본 2개
- [ ] 카카오: Web 플랫폼 도메인, Redirect URI 2개
- [ ] Firebase: 웹 앱 등록(firebaseConfig), VAPID 키

## 11. 백엔드 세션 연락

웹 세션에서 서버 API가 부족하거나 다르게 동작하면 백엔드 세션(이 문서를 쓴 세션)에 피어 메시지로 알린다. 서버 변경은 Famlog-BE에서 한다.
