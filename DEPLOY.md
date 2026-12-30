# GitHub Pages 배포 (sdhokor/pokedex)

- 저장소: **https://github.com/sdhokor/pokedex** (public)
- 주소: **https://sdhokor.github.io/pokedex/**
- 배포 루트 = 이 폴더. 모든 경로가 상대경로라 그대로 올리면 된다. `.nojekyll` 이 있어 Jekyll 처리를 건너뛴다.
- Pages 설정: `main` 브랜치 / `/` (Deploy from a branch).

## 다시 배포하기

```bash
git add -A
git commit -m "변경 내용"
git push origin main
```

1~2분 뒤 Pages 빌드가 끝나면 https://sdhokor.github.io/pokedex/ 에 반영된다.
현재 상태 확인:

```bash
gh api repos/sdhokor/pokedex/pages --jq '{status, url, branch: .source.branch, path: .source.path}'
gh api repos/sdhokor/pokedex/pages/builds/latest --jq '{status, error}'
```

## 배포 후 확인

- 첫 접속 → **`전용 도감 · Google 로그인`** 게이트(`sdhokor@gmail.com` 계정만 허용) → Google 로그인 버튼이 뜬다.
- 다른 구글 계정으로 로그인 → `허용되지 않은 계정입니다 (전용 도감)` 로 차단되고 `다른 계정으로 로그인` 버튼이 뜬다.
- `sdhokor@gmail.com` 으로 로그인 → 게이트가 닫히고 홈이 열린다. 같은 탭 새로고침에서는 유지, 탭/브라우저를 새로 열거나 토큰이 만료되면 다시 로그인.
- `⚙ 백업` → **`로그인 · 보호`** 에 로그인된 이메일(`sdhokor@gmail.com`)·이름·만료 시각과 `로그아웃` 버튼. 구 `잠금 · PIN` 섹션은 없다.
- `⚙ 백업` → `JSON 내보내기` / `JSON 불러오기` (기록 이식). `pk.pin.*` 잔여 키는 백업 파일에 들어가지 않는다.
- `⚙ 백업` → `저장 · 동기화` 에 `연결 안 됨` 표시(어댑터 연결 전).
- 도감(이로치만 필터 없음)·버전·전당·비전·체크 탭과 상세 모달(생태·기본 정보·공식 도감 설명·나무위키 링크)이 그대로 보이는지, 포획 체크 시 축하 애니메이션(파티클·글로우)이 도는지.
- Pages 설정이 꺼져 있으면 GitHub 저장소 `Settings → Pages → Build and deployment → Deploy from a branch → main / (root)` 로 켠다(`.nojekyll` 있음). 켜진 뒤 1~2분 후 `https://sdhokor.github.io/pokedex/` 확인.

## 클라우드 동기화 붙이기 (다음 단계)

`sync.js` 의 `PK_SYNC.setAdapter({ name, pull, push })` 에 하나만 끼우면 된다.
예: 비공개 GitHub Gist 에 JSON 스냅샷을 두는 어댑터 — `PK_APP.snapshot()` 을 `push`, Gist 내용을 `pull`.
자세한 규약은 `README.md` 4·5절과 `sync.js` 주석 참고. `PK_CONFIG.sync.enabled = true` 로 표시만 바꿔 준다.
