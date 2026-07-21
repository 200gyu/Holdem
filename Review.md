# Menti Hold'em — 코드 리뷰

## 프로젝트 개요

Mentimeter 방식의 실시간 멀티플레이 텍사스 홀덤 웹앱. 호스트가 PC로 방을 열면 참가자들이 폰 QR/코드로 접속해 함께 플레이한다. 백엔드 과제 프로젝트.

---

## 1. 아키텍처 & 전체 구조

### 장점

- **서버 주도 아키텍처**: 모든 게임 상태가 서버 `Table` 객체에서 관리되고, 클라이언트는 `view()`를 통해 필터링된 상태만 수신. 치팅 방지에 적합한 구조.
- **모듈 분리가 깔끔**: `poker.js`(게임 엔진), `auth.js`(인증), `server.js`(통신), 프론트엔드 분리. 관심사 분리가 잘 되어 있음.
- **Vanilla JS로 프레임워크 없이 구현**: 의존성 최소화, 빌드 과정 없이 바로 실행 가능. 과제 규모에 적합한 선택.
- **Socket.IO 활용이 적절**: 실시간 상태 동기화에 WebSocket + HTTP 폴백 조합은 멀티플레이에 최적.

### 아쉬운 점

- **모든 상태가 인메모리**: 서버 재시작 시 모든 방과 세션이 사라짐. 프로덕션 수준이라면 Redis 같은 외부 저장소 필요.
- **`server.js`에 라우팅, Socket.IO, 방 관리가 모두 혼재**: 175줄이면 허용 범위지만, 확장 시 `rooms.js`, `routes.js`로 분리 권장.

---

## 2. `poker.js` — 홀덤 엔진 리뷰

### 잘된 점

- **Fisher-Yates 셔플 + 주입 가능한 RNG**: 테스트에서 결정적 시드를 사용할 수 있어 `test.js`의 self-check가 가능.
- **`view(forId)`로 클라이언트별 정보 격리**: 자신의 홀카드만 공개, 호스트에게는 홀카드 비노출, 쇼다운 시에만 공개. 정보 누출 방지가 잘 되어 있음.
- **`minRaise` 로직**: 레이즈 시 최소 레이즈 금액이 이전 레이즈 크기만큼 증가하는 규칙 구현 (NLHE 표준).
- **`hostAct()` 래퍼**: 호스트 조작 모드의 깔끔한 추상화.

### 개선 제안

1. **사이드팟 미구현** (`poker.js:2-4` 주석 언급): 멀티웨이 올인 시 승자가 전체 팟을 독식하면 숏스택이 가진 것보다 많이 가져감. 현재는 "연습용"이라 허용되지만, 정확한 칩 관리를 위해서는 사이드팟 계산이 필요.

2. **`startHand()`에서 `nextOccupied()` 로직** (`poker.js:276-284`): `this.button < 0`일 때 `seated[0]`의 `this.players` 인덱스를 반환하는데, players 배열에서 칩이 0인 플레이어가 중간에 있으면 버튼이 건너뛰어질 수 있음. 현재 테스트에서는 통과하지만, edge case 확인 필요.

3. **`advance()`의 재귀** (`poker.js:224`): `canAct.length <= 1`일 때 `this.nextStreet(h)`를 재귀 호출. 일반적으로 깊이가 깊지 않지만, 올인으로 인해 preflop부터 showdown까지 한 번에 진행될 때 재귀 깊이 5회까지 발생. 반복문으로 바꾸면 더 안전.

4. **`bettingClosed()` 조건** (`poker.js:205`): `contenders.some((s) => !s.acted || s.bet !== h.currentBet)` — 현재 벳에 도달한 플레이어 중 한 명이라도 아직 행동하지 않았으면 베팅이 닫히지 않음. 이 로직은 정확하지만, `allIn` 플레이어가 raise 후 남은 플레이어가 call만 하는 케이스에서 `s.bet !== h.currentBet` 조건이 제대로 동작하는지 추가 테스트 권장.

5. **`view()`의 `toActId` 필드** (`poker.js:343`): `h.street !== 'showdown'`일 때만 toActId를 설정. showdown에서 `toActId`가 null인 것은 좋지만, fold 승 시에도 `street === 'showdown'`이 되므로 `h.winners`와 `h.street`를 동시에 체크하는 프론트엔드 로직이 정확한지 확인.

---

## 3. `auth.js` — 인증 리뷰

### 잘된 점

- **scrypt 해시 + timingSafeEqual**: brute-force 및 timing attack 방어가 잘 되어 있음.
- **IP당 1계정 제한**: 교육/과제 환경에서 편법 계정 생성 방지에 효과적.
- **로그인 5회 실패 시 10분 잠금**: 기본적인 brute-force 보호.

### 개선 제안

1. **세션 메모리 저장**: 서버 재시작 시 모든 로그인이 풀림. JWT 또는 DB 기반 세션으로 전환 검토.

2. **`users.json` 파일 기반 저장** (`auth.js:10`): 동기 `writeFileSync` 사용. 동시 로그인 요청이 많을 때 파일 잠금 문제 발생 가능. `writeFile` 비동기 버전 사용 권장.

3. **IP 제한 우회 가능성**: `trust proxy` 설정이 되어 있으면 `req.ip`가 `X-Forwarded-For` 헤더를 신뢰. 같은 프록시 뒤에 있는 모든 사용자가 같은 IP로 인식될 수 있음 (Render 무료 플랜의 경우).

4. **회원가입 시 `username` 검증** (`auth.js:25`): 영문/숫자/언더스코어만 허용하는 정규식 검사가 없음. 특수문자가 포함된 사용자명도 허용됨.

---

## 4. `server.js` — 서버 통신 리뷰

### 잘된 점

- **Socket.IO 이벤트 구조가 체계적**: `host:create`, `host:resume`, `player:join`, `control:join`, `host:setMode`, `host:setBlinds`, `host:start`, `player:action`, `control:act`, `disconnect` — 역할별로 깔끔하게 분리.
- **QR 코드 생성**: `qrcode` 라이브러리로 data-URI PNG 생성. 클라이언트가 바로 `<img>`에 바인딩 가능.
- **`broadcast()` 함수**: 호스트, 각 플레이어, 컨트롤러에게 각각 적합한 `view()`를 전달.

### 개선 제안

1. **방 정리(GC) 미구현**: 플레이어가 모두 나가도 방이 `rooms` 맵에 남아있음. 장기적으로 메모리 누수. `disconnect` 핸들러에서 방 인원이 0이 되면 방 삭제 로직 추가 권장.

2. **`disconnect`에서 `broadcast` 호출 불일치** (`server.js:170`): 플레이어 disconnect 시 `broadcast`를 호출하지만, 호스트 disconnect(`room.hostSocket = null`) 시 broadcast가 없음. 호스트가 재접속하지 않으면 게임이 멈춤.

3. **`host:start` 콜백 누락** (`server.js:141`): `cb` 콜백이 정의되어 있지만 `try` 블록에서는 `cb`를 호출하지 않고, `catch`에서만 `cb` 호출. 성공 시에도 `cb({ ok: true })` 호출 권장.

4. **입력 검증 부족**: `player:join`에서 `name` 매개변수에 대한 길이/특수문자 검증이 없음. 프론트엔드에서 `maxlength="16"` 제한이 있지만, 소켓 직접 연결 시 우회 가능.

5. **`makeCode()`의 무한 루프 위험** (`server.js:54-57`): `rooms` 맵이 가득 차면 `while` 루프가 무한. 현재 사용량에서는 발생 불가능하지만,防御的 코딩으로 `rooms.size` 체크 추가 권장.

---

## 5. 프론트엔드 리뷰

### `host.html`

**장점:**
- 설정 → 로비 → 게임 3단계 UI 흐름이 자연스러움.
- 블라인드 설정 다이얼로그의 프리셋 버튼 직관적.
- Socket.IO 상태 동기화로 실시간 반영.

**개선:**
- `innerHTML` 직접 할당이 많음 (`host.html:264, 271`): XSS 위험은 낮지만(서버가 텍스트만 전달), React/Vue 같은 템플릿 엔진 사용 시 더 안전.
- `renderPlayers()`가 매 상태 업데이트마다 DOM 전체를 다시 생성: 6명 이상 플레이어에서 성능 저하 가능. Virtual DOM 또는 diffing 고려.

### `player.html`

**장점:**
- **카드 피크(squeeze) 인터랙션**: 포인터 드래그로 카드를 뒤집는 UX가 인상적. `touch-action: none`, `setPointerCapture` 등 모바일 대응이 잘 되어 있음.
- **룰 팝업**: 초보자를 위한 한국어 규칙 설명이 친절.
- **`controlMode` 적응**: 호스트 조작 모드일 때 적절한 안내 메시지 표시.

**개선:**
- **`playerId`가 `localStorage`에 `Math.random()` 기반** (`player.html:141`): 같은 브라우저에서 새 방에 접속하면 이전 ID가 재사용됨. UUID 사용 권장.
- **`joinBtn`의 `onclick`과 `join()` 함수 분리** (`player.html:149-150`): `$('joinBtn').onclick = join`으로 설정后, `if ($('code').value && $('name').value) join()`에서 자동 참가 시도. URL 파라미터가 있으면 자동 참가되는 것은 좋은 UX이지만, `name`이 비어있으면 '익명'으로 들어가는 점이 의도한 것인지 확인.

### `cards.js`

**장점:**
- 17줄로 최소한의 카드 렌더링 유틸리티. `cardEl`, `renderCards` 두 함수로 호스트/플레이어 공용.

---

## 6. 테스트 리뷰 (`test.js`)

### 잘된 점

- **Chip conservation 검증**: 매 핸드 후 전체 칩 합계가 변하지 않는지 확인. 가장 중요한 무결성 검증.
- **결정적 시드 RNG**: `seeded(42)`로 매번 같은 결과 보장 → 재현 가능한 테스트.
- **5가지 시나리오**: 쇼다운, 폴드승, 레이즈 재개, 호스트 모드, 블라인드 설정까지 커버.
- **인증 테스트**: 해시 저장, 오답 거부, 중복 차단, IP 제한, brute-force 잠금까지 포함.

### 개선 제안

1. **테스트 격리 미흡**: `auth.js` 테스트가 실제 `users.json` 파일을 수정하고 다시 정리(purge). 다른 테스트와 병렬 실행 시 충돌 가능. 메모리 기반 테스트 모드 추가 권장.

2. **엣지 케이스 부족**:
   - 2명 올인 후 쇼다운
   - 3명 이상 올인 시 팟 분배
   - 블라인드가 startingChips보다 큰 경우
   - 플레이어 탈주(disconnect) 후 게임 계속

3. **프론트엔드 테스트 없음**: Socket.IO 이벤트 핸들링, DOM 렌더링 테스트 미구현. E2E 테스트 프레임워크(Puppeteer, Playwright) 도입 검토.

---

## 7. 보안 리뷰

| 항목 | 상태 | 비고 |
|------|------|------|
| 비밀번호 해시 | ✅ | scrypt + salt |
| Timing-safe 비교 | ✅ | `timingSafeEqual` |
| Brute-force 보호 | ✅ | IP당 5회 제한 |
| XSS | ⚠️ | `innerHTML` 사용 but 서버가 텍스트만 전송 |
| CSRF | ⚠️ | Socket.IO는 쿠키 기반 인증 미사용으로 CSRF 낮음 |
| Room code 무작위성 | ✅ | 32가지 문자 * 4자리 = 약 100만 조합 |
| 입력 검증 | ⚠️ | 서버側 길이/형식 검증 부족 |
| 세션 보안 | ⚠️ | 메모리 기반, 서버 재시작 시 해제 |

---

## 8. 배포 & 운영

- **Render 무료 플랜**: 15분 비활성 후 슬립, 첫 깨어남 ~50초. `render.yaml` Blueprint로 자동 배포.
- **Render URL 하드코딩 안 함**: `PUBLIC_URL` 환경변수 또는 `RENDER_EXTERNAL_URL`로 동적 결정.
- **`trust proxy` 설정**: Render 뒤에서 클라이언트 IP 획득에 필요.

---

## 9. 종합 평가

### 점수: 8/10

### 강점
- 교육용 프로젝트로서 아키텍처가 깔끔하고 모듈 분리가 잘 됨
- 홀덤 엔진이 정확하게 구현 (기본 규칙)
- 모바일 UX (카드 피크 등)가 인상적
- 보안 기본기 (해시, brute-force 보호)가 갖춰져 있음
- README 문서화가 한국어로 잘 되어 있음

### 개선 필요 사항
- 사이드팟 구현 (멀티웨이 올인 정확성)
- 방 정리(GC) 로직 추가
- 프론트엔드 테스트 추가
- `innerHTML` → 템플릿 엔진 또는 컴포넌트화
- 인메모리 상태의 영속성 (DB 도입)

### 결론

과제 수준의 백엔드 프로젝트로는 매우 우수한 완성도. 핵심 기능(실시간 통신, 게임 엔진, 인증)이 모두 동작하고, 모바일 UX도 고려되어 있음. 프로덕션화를 위해서는 사이드팟, 세션 영속성, 병렬 테스트 격리, 프론트엔드 컴포넌트화가 필요.
