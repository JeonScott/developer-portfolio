# 개발자 포트폴리오

채용 담당자를 위한 한국어 포트폴리오입니다. 소개, 대표 프로젝트 3개, 사용 기술, 연락처를 한 페이지에 담았습니다. 현재 이름과 프로젝트는 교체용 샘플입니다.

## 로컬에서 확인

Python 3이 설치되어 있으면 이 폴더에서 아래 명령을 실행하고 브라우저에서 [로컬 미리보기](http://localhost:8000)를 엽니다. `Ctrl+C`로 서버를 종료할 수 있습니다. `index.html`을 브라우저에서 직접 열어도 화면을 확인할 수 있습니다.

```sh
python -m http.server 8000 --bind 127.0.0.1
```

## 공개 전 콘텐츠 교체

| 교체할 내용 | 위치 |
| --- | --- |
| 이름, 지원 직무, 소개 | `index.html`의 페이지 제목, 설명 메타데이터, 상단 이름, 소개, 하단 이름 |
| 대표 프로젝트 | `id="projects"` 아래 각 `article`의 제목, 요약, 문제, 기여, 결과, 사용 기술 |
| 사용 기술 | `id="skills"` 아래의 기술 목록 |
| GitHub와 이메일 | `id="contact"` 아래에서 준비 중 문구를 실제 프로필 링크와 `mailto:` 링크로 교체 |

프로젝트의 저장소나 데모를 공개할 수 있다면 해당 카드의 기술 목록 뒤에 `<p class="project-links">`를 추가하고 실제 주소에 연결하세요. 카드의 샘플 화면을 스크린샷으로 교체하려면 `project-visual` 블록을 실제 화면 이미지로 바꾸고 적절한 대체 텍스트를 제공하세요. 로컬 이미지 경로는 `./assets/`처럼 상대 경로로 연결합니다. 실제 정보로 교체한 뒤 상단의 `샘플` 표시와 하단의 `샘플` 문구를 제거하세요.

## GitHub Pages 배포

1. 사이트를 게시할 GitHub 저장소의 `main` 브랜치 루트에 `index.html`, `styles.css`, `.nojekyll` 및 추가한 이미지가 있도록 푸시합니다.
2. GitHub 저장소에서 **Settings → Pages**로 이동합니다.
3. **Build and deployment**의 **Source**에서 **Deploy from a branch**를 선택합니다. **Branch**를 `main`, 폴더를 `/(root)`로 지정하고 **Save**를 누릅니다.
4. 게시가 완료되면 Pages에 표시된 사이트 주소를 열고 스타일, 이미지, 메뉴 링크를 확인합니다. 일반 프로젝트 저장소의 주소에는 저장소 이름이 붙습니다. 저장소 이름을 `<사용자명>.github.io`로 지정한 사용자 사이트는 도메인 루트에서 열립니다.

[GitHub Pages 게시 소스 설정](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
