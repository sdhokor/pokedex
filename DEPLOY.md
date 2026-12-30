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

- 첫 접속 → `나만의 PIN 설정` 화면(4~6자리, 2회 확인) → 설정하면 홈이 열린다.
- 새로고침 → 같은 탭에서는 PIN 을 다시 묻지 않는다. 탭/브라우저를 새로 열면 `PIN 잠금` 화면이 뜬다.
- `⚙ 백업` → `JSON 내보내기` / `JSON 불러오기` (기록 이식). `pk.pin.*` 는 백업 파일에 들어가지 않는다.
- `⚙ 백업` → `저장 · 동기화` 에 `연결 안 됨` 표시(어댑터 연결 전).
- 도감·버전·전당·비전·체크 탭과 상세 모달(생태·기본 정보·공식 도감 설명·나무위키 링크)이 그대로 보이는지.

## 클라우드 동기화 붙이기 (다음 단계)

`sync.js` 의 `PK_SYNC.setAdapter({ name, pull, push })` 에 하나만 끼우면 된다.
예: 비공개 GitHub Gist 에 JSON 스냅샷을 두는 어댑터 — `PK_APP.snapshot()` 을 `push`, Gist 내용을 `pull`.
자세한 규약은 `README.md` 4·5절과 `sync.js` 주석 참고. `PK_CONFIG.sync.enabled = true` 로 표시만 바꿔 준다.
