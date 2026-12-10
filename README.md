# Study Com

**Study Com** 학습 자료와 실습 문서를 모아 두는 저장소입니다. `public/` 에 넣은 문서는 GitHub Pages 로 자동 배포됩니다.

## 사이트 주소

[https://briskfa11.github.io/study-com/](https://briskfa11.github.io/study-com/)

- `public/` 폴더가 사이트 루트입니다. 주소에 `/public/` 을 넣지 않습니다.
- `public/<파일>.html` → `https://briskfa11.github.io/study-com/<파일>.html`
- 목록 화면에서 특정 문서를 바로 열려면 주소 뒤에 `#<경로>` 를 붙입니다.
  예) `https://briskfa11.github.io/study-com/#windows-network-commands.html`

## 화면 사용법

| 화면 | 사용법 |
|---|---|
| PC | 왼쪽은 카테고리별 문서 목록, 오른쪽은 고른 문서입니다. 오른쪽 위에 **새 탭 ↗**, **다운로드**, **White / Black**(화면 색) 버튼이 있습니다. |
| 모바일 (폭 760px 이하) | 목록이 전체 화면으로 나옵니다. 문서를 누르면 그 문서가 전체 화면으로 열리고, 뒤로 가기를 누르면 목록으로 돌아옵니다. White / Black 버튼은 목록 머리줄에 있습니다. |

- 목록은 최근 커밋한 문서가 위에 옵니다. 날짜는 그 파일의 마지막 커밋 날짜입니다.
- 접은 카테고리, 마지막에 본 문서, 화면 색은 그 브라우저에 기억됩니다.

## 문서 올리는 법

1. `public/` 에 HTML 파일을 넣습니다. 하위 폴더를 만들면 폴더 이름이 카테고리가 됩니다.
   `public/` 바로 아래 파일은 「문서」 카테고리에 들어갑니다.
   ```
   public/
   ├── windows-network-commands.html   → 「문서」
   └── 네트워크/
       └── tcp-basics.html             → 「네트워크」
   ```
2. 목록에 보이는 제목은 HTML 의 `<title>` 입니다. 없으면 파일 이름을 씁니다.
3. `main` 에 커밋하고 push 하면 GitHub Actions 가 목록(`index.html`)을 만들어 배포합니다. 반영까지 보통 1~2분 걸립니다.
   ```bash
   git add public/
   git commit -m "Add tcp-basics"
   git push origin main
   ```
4. 안 보이면 저장소 **Actions** 탭에서 「Deploy public/ to GitHub Pages」 실행 결과를 확인하고, 브라우저에서 새로고침(Ctrl+Shift+R)합니다.

목록에 들어가는 파일 형식: `.html` `.htm` `.pdf` `.txt` `.md` `.svg` `.png` `.jpg` `.jpeg` `.gif` `.webp`

### 문서를 만들 때 권장 사항

- 모바일에서도 보이도록 `<meta name="viewport" content="width=device-width, initial-scale=1">` 을 넣습니다.
- 목록의 White / Black 을 따르려면 `:root[data-theme="dark"]` / `:root[data-theme="light"]` 에 색을 정하고, `<head>` 에 아래 한 줄을 넣습니다
  (목록 안에서 볼 때는 목록이 `data-theme` 를 넣어 주고, 문서를 따로 열 때는 이 한 줄이 저장된 색을 읽습니다).
  ```html
  <script>try{const t=localStorage.getItem("theme");if(t==="light"||t==="dark")document.documentElement.dataset.theme=t}catch{}</script>
  ```

## 로컬에서 미리 보기

```bash
python3 scripts/build_index.py public
python3 -m http.server 8000 --directory public
```

브라우저에서 `http://127.0.0.1:8000/` 을 엽니다. 로컬에서 만든 `public/index.html` 은 `.gitignore` 에 들어 있어 커밋되지 않습니다.

## 구성

| 파일 | 역할 |
|---|---|
| `public/` | 사이트에 올라가는 문서 |
| `scripts/build_index.py` | `public/` 을 읽어 목록 화면(`index.html`)을 만듭니다. 목록 화면을 고치려면 이 스크립트를 고칩니다. |
| `.github/workflows/pages.yml` | `public/**`, `scripts/build_index.py`, `pages.yml` 이 `main` 에 push 되면 목록을 만들고 Pages 에 배포합니다. (Actions 탭에서 수동 실행도 가능) |

`SITE_TITLE` 환경 변수로 목록 제목(기본 「학습 자료」)을 바꿀 수 있습니다.
