# Seungbin Yang — Personal Homepage

단일 `index.html` 개인 홈페이지 (빌드 도구 불필요). 논문 썸네일과 마우스 오버 데모 영상, 다크 모드(OS 설정 자동 + 토글 버튼)를 지원한다.

## 배포 방법 (GitHub Pages)

1. GitHub에서 **`<내아이디>.github.io`** 라는 이름의 public 저장소를 새로 만든다.
2. 이 폴더의 내용물(`index.html`, `assets/`)을 저장소 루트에 push 한다:

   ```bash
   cd homepage
   git init
   git add index.html assets README.md
   git commit -m "Initial homepage"
   git remote add origin git@github.com:<내아이디>/<내아이디>.github.io.git
   git push -u origin main
   ```

3. 몇 분 뒤 `https://<내아이디>.github.io` 에서 접속 확인.
   (Settings → Pages 에서 Source가 `main` 브랜치인지 확인)

## 배포 전 직접 채워야 하는 것

- [x] **프로필 사진**: `assets/profile.jpg` 적용 완료 (증명사진 정사각 크롭, 400px)
- [x] **GitHub 링크**: https://github.com/sbY99 적용 완료
- [x] **News 날짜 확인 완료**: ICLR 2026 억셉 통보 2026-01-25(공식 발표),
      ACL 2026 억셉 통보 2026-04-04(공식 사이트 important dates) — 페이지에 Jan/Apr 2026으로 반영됨

## CV

- CV PDF는 저장소가 아니라 Google Drive에 있다: `내 드라이브/Homepage CV (public)/Seungbin_Yang_CV.pdf` (링크가 있는 모든 사용자 보기 가능)
- 홈페이지의 CV 링크 3곳(상단 바, 소개 버튼, 푸터)이 이 파일을 가리킨다.
- CV를 고칠 때는 Drive에서 파일 우클릭 → 파일 정보 → 버전 관리 → 새 버전 업로드. 이렇게 하면 링크가 바뀌지 않아 `index.html`을 고칠 필요가 없다.

## 내용 수정

모든 내용은 `index.html` 하나에 있고 섹션 순서대로 배치되어 있다:
상단 바 → 소개(버튼) → News → Publications → Experience / Education → Academic Service / Teaching & Mentoring.

- 소개: 첫 문장이 전체 정체성(real environment에서의 개인화 에이전트), 그다음이 지금까지 연구의 흐름(항목별 bullet, 논문 링크), 그리고 "Currently, I am working on ..." 한 문장(현재 진행 중인 연구)이다. 짧게 유지한다.

- 논문 번호: 학회 `C`, 저널 `J`, 프리프린트 `P`. 각 분류 안에서 오래된 논문부터 1번을 붙이고, 화면에는 최신 논문이 위로 오게 둔다. 새 논문은 다음 번호(예: `C5`)로 해당 그룹 맨 위에 넣는다.
- 논문 추가: `Publications` 섹션의 `<article class="paper">` 블록 하나를 복사해서 수정
  - 썸네일은 프로젝트 폴더의 `static/videos/demo_poster.jpg`, 마우스를 올리면 `static/videos/demo.mp4`가 재생된다.
  - 학회 배지는 `venue c`, 저널은 `venue j`, 프리프린트는 `venue p`
- 본인 이름 강조는 `<span class="me">Seungbin Yang</span>`, 동등기여는 `*`
- 그룹 제목 옆 숫자(`<span class="count">`)도 함께 고친다.

## 논문 프로젝트 페이지

- 논문별 프로젝트 페이지는 루트의 각 폴더에 있다: `LiveWeb-IE/`, `PersonaTrail/`, `ExpGuard/`, `Membrane/`, `ATR/`, `IncompleteConditions/` → `https://sby99.github.io/<폴더명>/`
- 각 폴더는 독립적으로 동작한다: `index.html` + `static/` (`css/page.css`, `images/`, `videos/demo.mp4` 데모 영상)
- 홈페이지 Publications의 제목과 `Project page` 링크가 각 페이지로 연결된다.
- `IncompleteConditions/`는 arXiv 버전(2024) 페이지이고, 저널 버전은 IEEE TASLP 2026 [J1]로 홈페이지에 올라가 있다.
