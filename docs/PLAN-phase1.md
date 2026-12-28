# Famlog-Web 1단계 계획 (초안, 사용자 승인 전)

- 작성: 2026-12-15 웹 세션 (구현 전 계획). 2026-12-28 Mac 교체 전에 저장
- 근거: `docs/BE-HANDOFF.md`, Famlog-BE의 `CLAUDE.md`·`docs/handoff/HANDOFF.md`·`docs/api/openapi.yaml`·`docs/design/`
- 상태: **아직 코드 없음.** 아래 "질문"에 답을 받으면 W0부터 시작한다

## 범위

인계 문서 9장: 로그인(Google·카카오) → 가입 → 초대 코드 참여 → 채팅(실시간·내역) → 사진 보내기·보기 → PWA → 웹 푸시 → GitHub Pages(`app.famlog.kr`).
캘린더·장소·앨범·AI 후보 카드는 다음 단계. 1단계에서는 채팅에 온 후보 카드를 그리지 않는다.

## 단계 (단계마다 커밋·푸시)

| # | 내용 | 완료 기준 |
|---|---|---|
| W0 | Vite+React+TS 뼈대, 디자인 토큰 → CSS 변수(`design-tokens.json`에서 생성, hex 하드코딩 금지), 라우터, ESLint·Vitest, Actions → Pages 배포, `public/CNAME`, `404.html` SPA 리디렉트 | Pages에 빈 화면 |
| W1 | API 클라이언트: openapi 타입 생성, `ErrorResponse.code` 분기, 401 `AUTH_TOKEN_EXPIRED` → refresh 한 번(동시 호출 묶기), `X-Platform: WEB`·`X-App-Version`, 426 안내, `/app/config` 공지 | 단위 테스트 |
| W2 | 로그인·가입(SCR-01): Google GIS ID 토큰, 카카오 리디렉트 → `/auth/kakao` → `web-token`, 404 `USER_NOT_REGISTERED` → 가입 폼(닉네임·출생연월·약관, 403 `AGE_RESTRICTED`), 403 `ACCOUNT_PENDING_DELETION` → 복구 확인. `deviceId`는 localStorage | 로컬 서버 + 5173에서 두 방식 로그인 |
| W3 | 채팅 탭(SCR-10, `GET /groups/me`), `/join?code=`(로그인 거쳐도 코드 유지, 자동 참여 없이 [참여]) | 초대 링크로 참여 |
| W4 | 채팅방(SCR-11): `@stomp/stompjs`(SockJS 없음), seq 정렬, 빈 seq·재연결 시 `afterSeq`, 위로 스크롤 `beforeSeq`, `clientMessageId` 맞추기, `RATE_LIMITED` 재시도, 읽음, 시스템 메시지, 답장 표시, 토큰 만료 재연결 | 안드로이드와 실시간 주고받기 |
| W5 | 사진: 선택(HEIC, 30장) → `upload-urls` → S3 PUT(응답 headers 그대로) → `complete` → IMAGE 전송, `MEDIA_UNAVAILABLE` 재업로드. 보기는 fetch → blob URL(메모리 캐시), `media.updated` 반영 | 아이폰 사진이 안드로이드에 보임 |
| W6 | PWA: manifest, 아이콘(`/icons/icon-192.png` 필수), iOS 홈 화면 추가 안내, safe-area | 아이폰 홈 화면 standalone |
| W7 | 웹 푸시: 루트 `firebase-messaging-sw.js`(서비스 워커는 이것 하나), 버튼 클릭 안에서 권한 요청 → `getToken` → `PUT /devices/token`(시작마다), `/open?type=…` 이동, 보고 있는 방이면 표시 안 함 | 실기기 알림·탭 이동 |

## 추가 제안 라이브러리 (승인 필요)

- `react-router-dom`, `@stomp/stompjs`, `firebase`(messaging만)
- 개발용: `openapi-typescript`, `vitest`, `@testing-library/react`
- 안 넣음: Tailwind·UI 키트, 상태관리·데이터 캐시 라이브러리, `vite-plugin-pwa`(푸시 서비스 워커와 겹침)

## 문서를 읽으며 찾은 것 (필요하면 백엔드에 알림)

1. 인계 문서는 `GET/PUT /users/me/current-group`이라 했지만 openapi에는 **PUT만** 있고, `GET /users/me`도 없다(DELETE만). → 로그인 응답의 `user`(`lastGroupId` 포함)를 저장해 쓴다 (모바일과 같은 방식)
2. 사진 보기 302 → S3. 로컬 SeaweedFS의 브라우저 CORS와 `S3_PUBLIC_ENDPOINT=http://localhost:8333`을 W5에서 확인
3. 가입의 약관 버전(`terms-version`·`privacy-version`, 서버 `application.yml` 기준 둘 다 "1.0")을 주는 API가 없다 → 웹 설정값으로 고정
4. 발신자 이름은 `GET /groups/{id}`의 members(`familyTitle` 우선, 없으면 `nickname`, 목록에 없으면 "나간 구성원")

## 질문 (사용자 답 대기)

1. 토큰 저장: access는 메모리, refresh·user는 localStorage (추천. iOS 홈 화면 앱은 Safari 7일 저장소 삭제 대상 아님)
2. 새 그룹 만들기를 1단계에 넣을지 (추천: 뺀다, 초대로만 참여)
3. 동영상: 받은 것만 재생 / "앱에서 보세요" 안내만
4. 가입 화면에 연결할 약관·처리방침(WEB-02) 주소가 있는지 (없으면 링크 없이 버전만)
5. 위 라이브러리 승인
6. ~~GitHub 저장소~~ → 이미 있음 (`yunseo-1/Famlog-Web`, 공개)
7. 설정값: 로컬은 `.env.local`(git 제외), 배포는 GitHub 저장소 Variables. 카카오 REST 키(재발급본)는 사용자가 직접 넣는다

## 사용자가 할 설정 (BE-HANDOFF 10장, 2026-12-28 기준 확인 안 됨)

- [x] GitHub `Famlog-Web` 저장소
- [ ] Pages 사용자 지정 도메인 `app.famlog.kr`, 가비아 DNS `app` CNAME → `yunseo-1.github.io`
- [ ] Google 웹 클라이언트 승인된 JavaScript 원본: `https://app.famlog.kr`, `http://localhost:5173`
- [ ] 카카오: Web 플랫폼 도메인, Redirect URI `https://app.famlog.kr/auth/kakao`·`http://localhost:5173/auth/kakao`
- [ ] Firebase: 웹 앱 등록(firebaseConfig), VAPID 공개 키

## 새 Mac에서 시작하기

1. `git clone` Famlog-Web, Famlog-BE (로컬 개발은 로컬 서버 + Vite 5173. 운영 API는 CORS로 막힘)
2. Famlog-BE `infra/.env`는 git에 없다 → 새로 만들고(`.env.example`), Google 웹 클라이언트 ID 등은 다시 넣는다
3. 이 문서와 `BE-HANDOFF.md`를 읽고 위 질문의 답부터 정한다
