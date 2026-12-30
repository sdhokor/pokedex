# 포켓몬 도감 · 명예의 전당

포켓몬 도감작 기록장. 정적 웹앱(HTML + JS + CSS, 백엔드 없음)으로 GitHub Pages에서 그대로 열립니다.

- 배포: **https://sdhokor.github.io/pokedex/** — 저장소 **`sdhokor/pokedex`** (GitHub Pages, `main` / 루트)
- 이 폴더가 곧 배포 루트입니다. 모든 경로는 상대경로.
- 웹 버전(`sdhokor.github.io/pokedex`)을 열면 **Google 로그인 게이트**가 먼저 뜹니다 — `sdhokor@gmail.com` 계정만 통과(아래 4절). 피클 미니앱·로컬에서는 게이트 없이 바로 열립니다.

## 1. 파일 구성

```
index.html              화면 뼈대 · 스크립트 로드
app.js                  앱 본체 (렌더 · 상태 · 이벤트 · Google 로그인 게이트 · 포획 축하 애니메이션)
app.css                 블랙 에디토리얼 스타일
sync.js                 배포 설정(PK_CONFIG) · 클라우드 동기화 어댑터 훅(PK_SYNC) — 앱 코드와 분리
manifest.webmanifest    PWA 매니페스트 (상대경로)
.nojekyll               GitHub Pages Jekyll 비활성화
data/dex.js             전국도감 1,025종 (이름·타입·진화)
data/dex_lore.js        도감 상세 — 1,025종 생태·기본 정보·공식 도감 설명 (약 712KB)
data/games.js           버전별 도감 시트
data/hof.js             명예의 전당 초기 시드 (HOF_INIT)
data/parties.js         추천 파티 39버전 × (불도저/컨셉/낭만·약체)
data/versions.js        세대 · 묶음 · 39버전 + 10세대 미출시(윈드·웨이브)
data/wiki_meta.js       작품 정보 — 발매일(일·한) · 기종 · 지방 · 버전 특징 · 스타팅/팁
data/regional_forms.js  리전폼 데이터
data/hm.js, checks.js, events.js   비전 기술 · 체크리스트 · 배포 이벤트
assets/logos/*.webp     버전 로고 40종 (한국어 로고 / 일부 일본판 — 아래 7절 참고)
assets/icon-192.png, icon-512.png   PWA 아이콘
sprites/atlas_*.webp    스프라이트 아틀라스 18장
```

## 2. 플레이 멤버 · 오늘 추천 멤버

- **플레이 멤버** = 사용자가 지금 플레이 중이라고 *직접 정한* 6마리. 홈 카드에서 버전 칩으로 버전을 바꿔 보며
  빈 `+` 슬롯을 눌러 고르거나, 아래 **오늘 추천 멤버**에서 `+ 담기` / `이 N마리로 플레이 멤버 채우기`로 담는다.
  홈 카드에서 버전을 고르면 앱의 '현재 버전'(버전 탭·전당 탭·비전 탭 기준)도 함께 바뀐다.
- **오늘 추천 멤버** = (1) 처음에 잡혀 있던 시드 멤버(`data/hof.js`, 탭 `기존 멤버`) (2) `data/parties.js`의
  추천 구성(`불도저 / 컨셉 파티 / 낭만·약체`). 버튼 한 번으로 내 플레이 멤버에 담을 수 있다.
- 구분 규칙: `pk.hof.<버전코드>.puser` 가 `true` 면 `party` 는 사용자가 정한 플레이 멤버,
  `false`/없음이면 초기 시드(추천)다. 사용자가 처음 파티를 건드리는 순간 `puser=true` 로 저장되며,
  그 전까지 화면의 플레이 멤버는 빈 6칸이다. **기존 시드 데이터(`data/hof.js`)는 지워지지 않는다.**
- 명예의 전당 탭의 `엑셀 초기값으로 되돌리기` = `pk.hof.<버전코드>` 삭제 → 시드 복원 + 다시 추천 상태.
- 비전(필드기술) 커버리지의 기준 파티 = 현재 버전의 내 플레이 멤버.

## 3. 저장 키 구조 (localStorage)

앱의 모든 기록은 `localStorage` 의 **`pk.`** 키에 문자열로 저장한다. 화면 상태(탭·선택 버전 등)만
`sessionStorage` 의 `pk.ui` (기기별 임시값, 동기화 대상 아님). 코드의 `STORAGE_KEYS` / `Storage` 객체가 정본이다.

| 키 | 값 | 설명 |
|---|---|---|
| `pk.d.<전국도감번호>` | `"1"` 포획 · `"2"` 이로치 · `"3"` 둘 다 | 전국도감 수동 등록 비트마스크 |
| `pk.g.<버전코드>.<블록번호>` | `"0"`~`"3"` 문자 64개 | 64종씩 묶은 버전 도감 포획(1)/이로치(2) 비트. 블록 = `floor(행번호/64)` |
| `pk.hof.<버전코드>` | JSON `{tid, date, clear, memo, party:[{id,nick,shiny}×6], puser}` | 명예의 전당 + 플레이 멤버. `puser` 참이면 `party`가 직접 정한 플레이 멤버 |
| `pk.ms.<항목id>` | `"1"` | 미스어블 체크 |
| `pk.bk.<항목id>` | `"1"` | 포켓몬 뱅크 체크리스트 |
| `pk.ev.<항목id>` | `"1"` | 배포 HOME 대피 체크 |
| (sessionStorage) `pk.ui` | JSON | 탭·현재 버전(`game`)·홈 추천 탭 등 화면 상태 |
| (sessionStorage) `pk.google.sess` | JSON `{email, name, picture, exp, at}` | Google 로그인 게이트 통과 세션 — `exp`(ID 토큰 만료) 전까지만, 탭을 닫으면 사라져 다시 잠금 |

- 모든 쓰기는 `Storage.set/del` 을 거치고, 값이 바뀔 때마다 `PK_SYNC.notify(key, snapshot)` 를 호출한다
  (어댑터가 없으면 아무 일도 하지 않음). Google 로그인 세션은 localStorage 가 아니라 sessionStorage 에만 둔다.
- 백업 모달(⚙)의 `JSON 내보내기` 는 `{app:'pokemon-dex', appId, repo:'sdhokor/pokedex', schemaVersion:2, exportedAt, keys:{pk.*:값}}`
  꼴이다. `JSON 불러오기` 는 `keys` 의 `pk.(d|g|hof|ms|bk|ev).*` 만 받아 덮어쓴다(검증은 `Storage.validKey`).
  v9 이전 PIN 잠금의 잔여 키 `pk.pin.*` 는 v10부터 쓰지 않으며, 예전에 남아 있어도 내보내기·불러오기·클라우드 동기화에서 모두 제외된다.

## 4. Google 로그인 게이트 (v10 — 구 PIN 잠금 대체)

- **웹 버전(`https://sdhokor.github.io/pokedex/`)에서만** 켜진다. `location.hostname === 'sdhokor.github.io'` 가 아니면(피클 미니앱·`file://`·localhost) 게이트 없이 바로 열리고, `⚙ 백업` → `로그인 · 보호` 에 안내만 보여 준다.
- Google Identity Services(`https://accounts.google.com/gsi/client` — e클래스와 같은 `CLIENT_ID` 재사용) 버튼을 띄우고, 돌아온 **ID 토큰(JWT payload)** 을 클라이언트에서 검증한다.
  - `aud === CLIENT_ID` · `email_verified === true` · `email.toLowerCase() === 'sdhokor@gmail.com'` · `exp * 1000 > Date.now()`
  - 다른 구글 계정 → `허용되지 않은 계정입니다 (전용 도감)` + `다른 계정으로 로그인` 버튼, 만료 토큰 → `로그인이 만료됐어요`, `aud`/`email_verified` 불일치 → 거부.
  - 통과하면 `sessionStorage pk.google.sess` 에 `{email, name, picture, exp, at}` 을 만료 전까지만 저장하고 게이트를 닫는다. 탭을 닫으면 사라지고, 만료되면(15초 주기 점검 + 새로고침) 다시 잠근다.
- `⚙ 백업` → **`로그인 · 보호`**: 로그인된 이메일·이름·만료 시각 + `로그아웃` 버튼(세션 삭제 후 게이트 다시 표시). 구 PIN 설정 UI(`잠금 · PIN`)는 제거됐다.
- GIS 스크립트는 이 호스트에서만 동적으로 넣는다 — 오프라인인 피클 미니앱이 외부 스크립트를 요청하지 않게. 로드 실패 시 `Google 로그인을 불러오지 못했어요` + `다시 시도` 버튼.
- **정직한 한계**: 정적 GitHub Pages라 게이트는 **화면(UI) 차단**이다. 소스(`app.js`) 자체를 숨기는 서버 측 차단이 아니므로, 페이지를 우회해 데이터를 읽으려 하면 막을 수 없고 기록은 어차피 그 기기의 `localStorage` 에 있다. 진짜 차단이 필요하면 Cloudflare Access(Zero Trust)나 GAS 웹앱 프록시 뒤로 옮기면 된다.

## 5. 클라우드 동기화 어댑터 (sync.js)

GitHub Pages 도메인의 `localStorage` 는 브라우저·기기마다 따로다.
기기 변경·쿠키/캐시 삭제에도 기록이 남게 하려면 `sync.js` 의 `PK_SYNC` 에 어댑터 하나만 끼우면 된다.

```js
// 페이지보다 먼저, 또는 PK_CONFIG.sync.adapter 에 넣기
window.PK_SYNC.setAdapter({
  name: 'gist',                                   // 표시용 이름
  pull: async () => ({ 'pk.hof.SUN': '...' }),    // 서버에 저장된 전체 pk.* 스냅샷 (없으면 null)
  push: async (snapshot, changedKeys) => { /* 전체 스냅샷 저장 */ }
});
```

- `PK_SYNC.notify` → debounce(기본 0.9초) 후 `push(snapshot, changedKeys)` 한 번. 스냅샷에는 `pk.pin.*` 가 들어가지 않는다.
- `PK_SYNC.pull()` → `PK_SYNC.onRemote(map)` → `PK_APP.importSnapshot(map)` (검증 후 합치고 다시 렌더).
- 상태·수동 조작: `PK_APP.sync.status() / flush() / pull()`, `PK_APP.snapshot()`, `PK_APP.importSnapshot(map)`,
  `PK_APP.exportJson()`, `PK_APP.storageKeys`, `PK_APP.google` (`boot/isOpen/gateEnabled/loggedIn/session/signOut/handleCredential/decode/validate`).
- 설정값: `PK_CONFIG.sync = { enabled, endpoint, adapter, debounceMs }` — 지금은 `enabled:false`, 어댑터 없음.
  (백업 모달의 `저장 · 동기화` 칸에 현재 상태가 표시된다.)

## 6. 테스트

Playwright(390×844, 모바일)로 Google 로그인 게이트(잠금·타 계정 차단·만료 토큰 거부·통과·새로고침 유지·로그아웃), 이로치만 필터 제거, 도감/버전 필터·정렬·뷰·모달 · 플레이 멤버·타입 분석,
포획 축하 애니메이션(파티클·글로우·콘페티 샤워·reduced-motion·연타 상한), 6개 탭 가로 넘침 0 · JS 콘솔 에러 0건을 확인한다.
(`v9_check.py` = v9 UX 21항목, `v10_check.py` = v10 46항목 — Google 게이트 15 · 앱 회귀/이로치 제거/축하 애니메이션 23 · reduced-motion 3 · 세대/버전 100% 마일스톤 5, 모두 콘솔 에러 0건 통과. `pin_check.py` 는 구 PIN 잠금용으로 v10에서 폐기)

## 7. 데이터 출처

- 버전 로고: 4세대~10세대는 한국어 공식 로고. **1세대(레드·그린·블루·피카츄)·크리스탈·3세대(루비·사파이어·에메랄드·
  파이어레드·리프그린)·금·은은 한국어 공식 타이틀 로고가 공개돼 있지 않아 일본판 공식 로고**를 쓴다(배지 `JP`).
  한국어 포켓몬 위키(`pokemon.fandom.com/ko`) 파일 목록·이미지를 직접 대조해 확인 — 해당 위키에도 일본판 로고만 있음.
- 작품 정보(`data/wiki_meta.js`): 한국어 포켓몬 위키 게임정보상자(발매일·기종)와 문서 요약(버전 차이점),
  나무위키/공략 관례(스타팅·팁).
- 추천 파티(`data/parties.js`): 39버전 × 3종 × 6마리. 같은 묶음 버전끼리 같던 약체 파티를 버전 전용 포켓몬으로 구분.
- 도감 상세 설명(`data/dex_lore.js`): 한국어 포켓몬 위키 `pokemon.fandom.com/ko` MediaWiki API에서
  `{{포켓몬정보상자}}`(분류·특성·키·무게·포획률·성비·알그룹·일칭 등), `== 생태 ==` 문단, `== 포켓몬 도감 설명 ==`의
  `{{도감/설명N}}`을 추출. 비어 있는 기본 정보·도감 설명은 `pokeapi.co/api/v2/pokemon-species/{id}`로 보충.
  커버리지(1~1025): 기본 정보 1,025 / 공식 도감 설명 1,025 / 생태 본문 283.
  모달은 진화 아래에 `생태/설명 → 기본 정보 → 공식 도감 설명 → 나무위키에서 더 보기 ↗`
  (`https://namu.wiki/w/<한국어 이름>`) 순서로 표시한다.
- 스프라이트: PokeAPI/sprites 1,025 × 2장(96×96)을 세대별 WebP 아틀라스 18장으로 묶음. 리전폼은 별도 아틀라스 2장.

## 8. v9 UX·디자인 업그레이드 (2026-12-31)

- **도감 그리드 ↔ 리스트 뷰**: 요약 배지 오른쪽 전환 버튼. 리스트는 한 줄에 번호·스프라이트·이름·타입 배지·몬스터볼(+돋보기).
  선택은 `sessionStorage pk.ui` 의 `dex.view` 에 남는다.
- **정렬**: 타입 선택 옆 드롭다운 — 번호순 · 이름순(가나다) · 미포획 우선(`dex.sort`).
- **요약 배지(sticky)**: 현재 필터 기준 `포획 N / 전체 M (남은 K종)` + 이로치 수 + 진행 바. 상단바 바로 아래에 고정된다.
- **상세 모달 연속 탐색**: 상단·하단에 `← 이전 #xxxx 이름` / `다음 #xxxx 이름 →` 버튼, 키보드 ←→, 터치 좌우 스와이프.
  모달 강조색은 그 포켓몬 첫 타입 색(`--tc`), 섹션 제목은 가는 괴리선으로 위계 정리.
- **실행 취소 토스트**: 도감 카드/행·모달 포획, 이로치, 버전 도감 포획·이로치·진화, 리전폼 토글 뒤 `… 포획됨 · 실행 취소` 토스트를 탭하면 직전 상태로 되돌린다(4.5초).
- **플레이 멤버 타입 분석 카드**(홈): 18타입 상성표 내장(외부 요청 없음)으로 팀 약점(2×·4×) · 내성(0.5×·0.25×) · 무효(0×)를 타입별 멤버 수 칩으로 정리.
  `멤버별 약점·내성`을 펼치면 멤버마다 정확한 배율(4×·0.25×·0× 포함)을 보여 준다.
- **시각 정돈**: 타입 배지 색 대비 4.5:1 이상으로 조정, 44px 터치 영역 통일, 오른쪽 아래 `맨 위로` 버튼(스크롤 520px 이후, 토스트가 뜨면 잠시 숨김).

## 9. v10 업그레이드 (2026-12-31)

- **Google 로그인 게이트**(4절): 구 PIN 잠금(설정·키패드·`pk.pin.*` UI) 완전 제거 → `sdhokor@gmail.com` 전용 Google 로그인. 웹 버전만 잠금, 피클 미니앱·로컬은 바로 열림.
- **`이로치만` 필터 제거**: 도감 필터 칩에서 뺐다(버전 도감의 이로치만은 유지). `ui.dex.shiny` 상태 제거, 이로치로 등록한 종은 이제 필터 없이도 이로치 스프라이트로 보인다. 기존 저장값(`pk.*`)은 그대로.
- **포획 축하 애니메이션**(순수 CSS/Canvas, 외부 라이브러리 없음):
  - 포획 체크(도감 카드·리스트 행, 도감 상세 모달, 버전 도감 행·진화, 리전폼) → 클릭 지점에서 **미니 콘페티/별빛 파티클 버스트 12~18개**(타입 색 + 골드·화이트) + 몬스터볼 `pop/shake` + 테두리 글로우 펄스.
  - 이로치 체크 → **골드 별(✦) 18개** 버스트 + 골드 글로우(`fx-shiny`).
  - 세대 전국도감 100% · 버전 도감 100% · 묶음 클리어 → **화면 위에서 떨어지는 콘페티 샤워**(캔버스 1장 재사용, 약 1.7초) + `🎉 …` 토스트.
  - `prefers-reduced-motion: reduce` 면 전부 생략(토스트만), 동시 파티클 상한 120개 · 레이어 `pointer-events:none` · 파티클 DOM 자동 정리.
- **모바일 폭 수정**: 비전 탭의 최소 콤보 카드(`.combo-item`)가 390px 화면을 넘겨 556px 로 확대(shrink-to-fit)되던 문제 수정 — 6개 탭 모두 레이아웃 폭 390 고정·가로 넘침 0.
- `PK_APP.version = 2.4.0`, `PK_APP.google` 공개 API.
