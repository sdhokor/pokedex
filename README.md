# 포켓몬 도감 · 명예의 전당

포켓몬 도감작 기록장. 정적 웹앱(HTML + JS + CSS, 백엔드 없음)으로 GitHub Pages에서 그대로 열립니다.

- 배포: **https://sdhokor.github.io/pokedex/** — 저장소 **`sdhokor/pokedex`** (GitHub Pages, `main` / 루트)
- 이 폴더가 곧 배포 루트입니다. 모든 경로는 상대경로.
- 앱을 열면 PIN 잠금 화면이 먼저 뜹니다 (아래 4절).

## 1. 파일 구성

```
index.html              화면 뼈대 · 스크립트 로드
app.js                  앱 본체 (렌더 · 상태 · 이벤트 · PIN 잠금)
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
| `pk.pin.hash` · `pk.pin.salt` · `pk.pin.len` | hex 64 · hex 32 · `"4"`~`"6"` | PIN 잠금 — 랜덤 salt + SHA-256 해시(평문 없음), 자리수 |
| `pk.pin.off` | `"1"` | 사용자가 PIN 잠금을 해제한 상태 (다음에 설정 화면을 띄우지 않음) |
| (sessionStorage) `pk.ui` | JSON | 탭·현재 버전(`game`)·홈 추천 탭 등 화면 상태 |
| (sessionStorage) `pk.pin.unlocked` | `"1"` | 이 탭에서 PIN 잠금을 푼 상태 — 탭을 닫으면 사라져 다시 잠금 |

- 모든 쓰기는 `Storage.set/del` 을 거치고, 값이 바뀔 때마다 `PK_SYNC.notify(key, snapshot)` 를 호출한다
  (어댑터가 없으면 아무 일도 하지 않음). PIN 키는 이 경로를 쓰지 않는다.
- 백업 모달(⚙)의 `JSON 내보내기` 는 `{app:'pokemon-dex', appId, repo:'sdhokor/pokedex', schemaVersion:2, exportedAt, keys:{pk.*:값}}`
  꼴이다. `JSON 불러오기` 는 `keys` 의 `pk.(d|g|hof|ms|bk|ev).*` 만 받아 덮어쓴다(검증은 `Storage.validKey`).
  **`pk.pin.*` 키는 내보내기·불러오기·클라우드 동기화 어댑터에서 모두 제외된다.**

## 4. PIN 잠금

- 첫 접속: `localStorage` 에 PIN 해시가 없으면 **"나만의 PIN 설정"** 오버레이가 뜬다. 4~6자리 숫자를 두 번 입력해 정한다.
- 저장: `crypto.getRandomValues` 로 만든 16바이트 salt + PIN 문자열을 **SHA-256** 으로 해시해 `pk.pin.hash` 에 저장한다.
  평문 PIN 은 어디에도 저장하지 않는다. `crypto.subtle` 을 쓸 수 없는 환경(HTTP 등)에서는 같은 알고리즘의 순수 JS 구현으로 떨어진다.
- 앱 진입: PIN 이 설정돼 있으면 숫자 키패드 잠금 화면이 **본체 전체를 덮는다**. 자리수를 다 채우면 자동으로 확인한다.
  - 오답: 흔들림 + `PIN이 맞지 않아요. 남은 시도 N회`. **5회 연속 실패 → 30초 쿨다운**(키패드 비활성).
  - 정답: `sessionStorage pk.pin.unlocked = "1"` → 같은 탭 새로고침에서는 다시 묻지 않고, 브라우저/탭을 새로 열면 다시 잠긴다.
- 설정(`⚙ 백업`) → **`잠금 · PIN`** 섹션: `지금 잠그기` · `PIN 변경`(기존 PIN 확인 → 새 PIN 2회) · `PIN 잠금 해제`(기존 PIN 확인).
  해제하면 `pk.pin.hash/salt/len` 를 지우고 `pk.pin.off="1"` 로 표시해 앱을 그대로 연다. 다시 켜려면 `PIN 설정`.
- 정직한 한계: 이 잠금은 **브라우저별 클라이언트 잠금**이다. 화면 가림과 평문 미저장은 보장하지만,
  기기의 저장소를 직접 열거나 브라우저 사이트 데이터를 지우면 우회·초기화된다. PIN 을 잊으면 사이트 데이터를 지워야 한다.
  기기 간 클라우드 동기화는 아직 연결 전(5절).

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
  `PK_APP.exportJson()`, `PK_APP.storageKeys`, `PK_APP.pin`.
- 설정값: `PK_CONFIG.sync = { enabled, endpoint, adapter, debounceMs }` — 지금은 `enabled:false`, 어댑터 없음.
  (백업 모달의 `저장 · 동기화` 칸에 현재 상태가 표시된다.)

## 6. 테스트

Playwright(390×844, 모바일)로 PIN 설정·잠금·오답·정답·쿨다운·변경·해제, 홈 버전 전환 · 플레이 멤버 담기/채우기/새로고침 유지 ·
전당/버전 탭 · 작품 정보 펼침 · 도감 상세 모달 · JS 콘솔 에러 0건을 확인한다.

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
