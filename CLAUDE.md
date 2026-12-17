# SCIS Lab 홈페이지 — Claude 작업 노트

경북대 SCIS Lab(서동준 교수) 홈페이지입니다. 집 Mac Studio, 학교 MacBook Pro, 클라우드 세션(claude.ai/code)에서 번갈아 작업하므로, 세션을 시작하면 이 파일을 먼저 읽고 마칠 때 "작업 기록"과 "남은 일"을 갱신합니다.

- 답과 문서는 한국어로 씁니다. 커밋 메시지는 기존처럼 영어로 씁니다.
- 공개 사이트입니다. `main`에 push하면 1~2분 뒤 https://knuscislab.github.io 에 반영됩니다.
- 비밀번호, 토큰, `ANALYTICS_KEY` 값은 어떤 파일에도 적지 않습니다.

## 구조

- 내용: `data/`의 JSON (논문, 소식, 사람 등 한 항목이 한 파일). `node scripts/build.mjs`가 합쳐서 `_site/`를 만듭니다.
- 화면: `*.html` + `assets/js/app.js`, `assets/js/i18n.js` (영어/한국어)
- 배포: `.github/workflows/deploy.yml` (push마다 GitHub Pages로 배포)
- 미리보기: `node scripts/build.mjs && cd _site && python3 -m http.server`
- 관리 화면 두 가지, 같은 데이터를 고칩니다. 입력칸을 바꿀 때는 둘 다 고칩니다.
  - Sveltia CMS: https://knuscislab.github.io/admin/ (`admin/config.yml`, GitHub 토큰으로 로그인)
  - Pages CMS: https://app.pagescms.org (`.pages.yml`, GitHub 로그인)
- 방문 통계: `assets/js/track.js` → Cloudflare Worker(`analytics/`, `.github/workflows/analytics.yml`로 배포) → 대시보드 `stats.html`
- 사람용 안내: `docs/가이드_1_배포하기.md`, `docs/가이드_2_관리하기.md`, `docs/가이드_3_방문통계.md`

## 어디서 무엇을 하나

- 클라우드 세션: 코드와 내용 수정, 커밋, push, PR
- Mac의 Code 탭에서만: Chrome이 필요한 일(GitHub 설정, 시크릿, 토큰, CMS 로그인), Google Drive 파일 작업

## 작업 기록

- 2026-10-18 (집): Mac 재설치로 예전 Claude Code 기록이 사라짐. `ANALYTICS_KEY`를 새로 정해 통계 서버를 다시 배포함. 가이드 3에 "키를 잊어버렸을 때" 추가. gh 로그인(KNUSCISLAB), Sveltia CMS 토큰 재발급.
- 2026-11-13 (클라우드): 저장소 공개(public) 유지로 결정. 무료 GitHub Pages는 public이어야 하고, 저장소와 커밋 기록에 비밀값이 없음을 확인함. 개인 계정 djsuh가 홈페이지 저장소에 Star를 누름(Mac에서 한 커밋이 djsuh 잔디밭에 잡히도록).
- 2026-11-30 (클라우드): 학부생 노종우(Jongwoo Ro) 추가. 사람 구분에 `undergrad`(학부연구생, 영어 Undergraduate students)를 새로 만듦. `app.js`, `i18n.js`, `admin/config.yml`, `.pages.yml` 네 곳에 추가함. 기존 `intern`은 학석사 통합과정이라 학부생과 구분함.
- 2026-11-30 (클라우드): 심사 중(Under review) 논문 정리. 2편 삭제(Enhanced Distillation by Masking…/IEEE T.E., Enhanced SoH Prediction…/RESS), 5편 추가(IEEE Access, Energy, J. Power Sources, EcoMat, ESWA). 교수님이 저자를 "…"로 주신 4편은 저자란에 "..."를 그대로 둠. 지금 심사 중은 8편.
- 2026-12-17 (클라우드): 특허 "전력 데이터 결측값을 보간하기 위한 인공지능시스템 및 그 구동방법"을 출원 중에서 국내 등록특허로 옮김(등록 10-3061493). 2026-12-01 등록결정, 2026-12-09 등록공고(Google Patents 기준). 정확한 등록일(설정등록일)은 아직 공개 자료에 없어 등록공고일을 넣음. KIPRIS는 해외 접속이 막혀 클라우드 세션에서 열리지 않음. 이 세션 환경에 patents.google.com, kpat.kipris.or.kr 허용을 추가함.

## 남은 일

- [ ] 학생들을 각자 GitHub 계정으로 협업자 초대 (아이디 받기). 학생용 안내 문서 수정: Sveltia CMS는 학생 계정의 classic 토큰(`repo` 권한)이 필요
- [ ] 초대 뒤 KNUSCISLAB 비밀번호 변경, 2단계 인증 켜기 (교수님이 직접)
- [ ] 학교 MacBook Pro에서 `gh auth login`
- [ ] 심사 중 논문 4편(Pagri 2편, Kim D., Park G.)의 "..."로 줄인 공저자 이름 채우기
- [ ] 특허 10-3061493의 등록일을 KIPRIS나 특허증으로 확인 (지금은 등록공고일 2026-12-09)
- [ ] djsuh 잔디밭에 10월 홈페이지 커밋이 보이는지 확인. 안 보이면 djsuh를 저장소 협업자로 초대
