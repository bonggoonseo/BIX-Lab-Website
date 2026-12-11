# BIX Lab 홈페이지 — 작업 안내 (Claude용)

이 폴더는 한남대학교 경영정보학과 서봉군 교수 연구실 **BIX Lab (지능형 사용자경험 연구실)** 홈페이지입니다.
사용자는 코딩을 하지 않는 교수님입니다. 설명은 **한국어**로, 코딩 없이 따라 할 수 있게 합니다.
학교 PC와 집 PC 두 곳에서 작업합니다.

## 주소
- 공개 주소: https://bixlab.hnu.kr (GitHub Pages, 저장소 `bonggoonseo/BIX-Lab-Website`, branch `main`, root)
- 학교 DNS: `bixlab.hnu.kr` → CNAME → `bonggoonseo.github.io` (2026-11-30 연결)
- **`CNAME` 파일은 절대 지우지 않는다.** 지우면 학교 주소 연결이 풀린다.

## 올리는 방법 (사용자가 직접)
- PC에 git 명령어가 없을 수 있다. 사용자가 **GitHub Desktop**으로 직접 올린다.
- 작업 시작 전: **Fetch origin → Pull origin** (다른 PC에서 바꾼 내용 받기)
- 작업 후: Summary 입력 → **Commit to main** → **Push origin**. 고친 뒤에는 이 절차와 Summary 문구를 안내한다.
- Push 후 1~2분이면 반영된다.

## 구조
- 페이지: `index.html`, `research.html`, `members.html`, `publications.html`, `news.html`, `contact.html`
  - `daily.html`(Daily Paper)은 잠시 닫아 둠: 메뉴에서 빠져 있고 접속하면 홈으로 이동. 다시 열려면 `assets/site.js`의 NAV 주석과 `daily.html`의 refresh 메타 한 줄을 지운다.
- `assets/data.js`: 뉴스(NEWS)·논문(PUBS_INTL, PUBS_KR, CONF_INTL, CONF_KR, BOOKS). **최신이 맨 위.** 국내 학술지는 자동으로 (KCI) 표시.
- `assets/site.js`: 공통 헤더·푸터(로고, 메뉴), 논문·뉴스 목록 그리기. 논문 번호는 국내 [1]부터 국제까지 이어서 매김.
- `assets/style.css`: 디자인. 색: 남색 `#15182e`/`#232863`, 코랄 `#ff7a59`. 글꼴 Pretendard.
- `assets/logo.svg`: Woven X 로고. 워드마크의 X도 엮인 모양(site.js의 XGLYPH).
- `assets/og-image.png`: 카카오톡·SNS 공유 그림(1200×630). 각 HTML에 og 태그 있음(주소는 bixlab.hnu.kr 기준).
- `assets/professor.jpg`: 교수 사진(640×800). 원본 사진(KakaoTalk_*)은 .gitignore로 제외.

## 규칙
- **assets 파일을 고치면 모든 HTML의 `?v=` 버전 숫자를 올린다** (예: `v=20261123b` → `v=날짜`). GitHub Pages 캐시 때문.
- 뉴스 날짜는 `YYYY.MM` 형식으로 통일.
- 논문 링크는 가능하면 doi.org 주소(자동으로 "DOI" 표시). DOI가 없는 JECR·PACIS는 LINK.
- 저자 목록에서 교수님 이름(Seo, B. G. / 서봉군)은 자동으로 굵게 표시. 교신저자 표시는 쓰지 않는다.
- 공유 미리보기를 바꾸면 Push 후 카카오 공유 디버거(developers.kakao.com/tool/debugger/sharing)에서 캐시 초기화를 안내한다.
- 토큰이 많이 드는 반복 AI 작업(매일 자동 요약 등)은 피하고 무료 방식을 우선한다.

## 미리보기
- `.claude/launch.json`의 `bix-lab-site` 설정(PowerShell 정적 서버, http://localhost:8765)으로 확인한다.

## 내용의 원본 (바뀌면 사이트도 맞춤)
- 한남대 교수 소개: https://my.hnu.kr/html/profDetail.html?param=4803516 — 작업 시작 때 확인해 사이트와 다르면 알려준다.
- Google Scholar: https://scholar.google.com/citations?user=8DEgQB0AAAAJ&hl=en (로봇 확인이 뜨면 직접 풀지 말고 사용자에게 부탁)
- 이력서: https://sites.google.com/view/bgseo
- ORCID: https://orcid.org/0000-0002-8636-1530
- 날짜가 서로 다르면 어느 쪽이 맞는지 사용자에게 묻는다.
