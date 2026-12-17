# CLAUDE.md

문서 통합 편집기 — 여러 문서를 불러와 하나로 합치고 편집·내보내기 하는 웹앱.

## 구조

- 앱 전체가 `index.html` 한 파일이다(CSS·HTML·JS 포함). 빌드 단계, 패키지 매니저, 서버가 없다.
- 화면 문구와 커밋 메시지는 한국어로 쓴다.
- 외부 라이브러리(mammoth, pdf.js, JSZip, marked, turndown)는 `CDN` 객체에 주소를 두고 `loadScript()`로 필요할 때만 불러온다. 새 라이브러리도 같은 방식으로 추가하고, 기본 편집 기능은 오프라인에서 동작해야 한다.

## 코드 흐름

- 상태: `state = { docs: [{ id, name, html, checked }], activeId }`. 문서 내용은 HTML 문자열로 보관한다.
- `render()`가 편집기·목록·통계를 다시 그리고, `syncFromEditor()`가 편집기 내용을 `state`로 되돌려 쓴다. 활성 문서를 바꾸거나 `state.docs`를 건드리기 전에 `syncFromEditor()`를 먼저 호출한다.
- 저장: `persist()`가 IndexedDB(`doc-merge-editor` / `kv` / 키 `state`)에 디바운스로 저장한다.
- 불러오기: `convertFile()`이 확장자별로 HTML로 변환한다. 새 형식은 여기에 case를 추가한다.
- 내보내기: `exportDoc(kind)`. 페이지 나누기는 편집기 안에서 `<hr class="page-break">`이고, 내보낼 때 형식에 맞게 바꾼다.
- 서식 명령은 `exec()`를 거친다(`document.execCommand` + 선택 영역 복원).

## 지켜야 할 것

- 밖에서 들어온 HTML(파일, 붙여넣기)은 반드시 `sanitize()`를 거친 뒤 편집기에 넣는다. 일반 텍스트는 `esc()`로 이스케이프한다.
- `<script>` 안의 JS 문자열에 `</script>`나 `<!--`를 그대로 쓰지 않는다(쪼개서 이어 붙인다).
- `index.html`의 JS 템플릿 문자열 안에도 `</body>`가 들어 있다. 스크립트로 파일을 가공할 때 첫 번째 `</body>`를 문서 끝으로 착각하지 말 것.

## 실행과 검증

- 실행: `open index.html` (file://로 바로 열린다).
- 이 Mac에는 Node가 없다. 검증은 헤드리스 Chrome으로 한다: `index.html` 복사본의 마지막 `</body>` 앞에 테스트 스크립트를 넣고, 결과를 DOM에 적은 뒤 아래처럼 읽는다. 최상위 함수와 `state`는 뒤따르는 스크립트에서 그대로 접근할 수 있다.

  ```sh
  "/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless=new --disable-gpu \
    --user-data-dir=<임시 폴더> --virtual-time-budget=30000 --dump-dom file://<테스트 파일>
  ```

## 배포

- 저장소: https://github.com/YOONSE12/doc-merge-editor (공개)
- 사이트: https://yoonse12.github.io/doc-merge-editor/ — GitHub Pages가 `main` 브랜치 루트를 그대로 서비스하므로, `main`에 푸시하면 1분쯤 뒤 실제 사이트에 반영된다.
