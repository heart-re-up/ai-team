# pen.dev 시안 작업

pen.dev 작업은 `pencil` MCP 도구만으로 끝난다. 사용자는 주로 시안을 확인하고, 시안은 PNG로 내보내 채팅에 보여 주는 것을 좋아한다.

## 하지 않는 것
- `pen` CLI나 `@pen.dev/cli` 패키지를 찾거나 실행하지 않는다. npm 폴더에서 문서를 뒤지지 않는다.
- `.pen` 파일은 암호화돼 있다. Read, Grep, 셸로 열지 않는다.
- 브라우저나 화면 캡처로 시안을 찍지 않는다.

## 순서
1. `get_app_state`로 열린 문서와 `uri`를 확인한다. 열린 문서가 없으면 사용자에게 pen.dev에서 해당 `.pen` 파일을 열어 달라고 한다. `read_skill`도 문서가 열려 있어야 동작한다.
2. `read_skill()`로 SKILL.md를, `read_skill({ path: "execute.md" })`로 `execute` API를 읽는다. 대화마다 한 번이면 된다.
3. `execute`로 최상위 화면의 id와 이름을 뽑는다.

   ```js
   Get('page', { depth: 1 }).children.forEach(n => Print(n.id, n.name, n.width, n.height))
   ```

4. Claude가 직접 볼 때는 `TakeScreenshot([id])`를 쓴다. 이미지가 응답으로 바로 온다.
5. 사용자에게 보여 줄 때는 `Export`로 PNG를 만들고 `SendUserFile`(`display: "render"`)로 보낸다.

   ```js
   Export(["<id1>", "<id2>"], "png", "C:/Users/.../scratchpad/shots", { scale: 1 })
   ```

   - 출력 경로는 폴더다. 파일은 `<nodeId>.png`로 생기고 응답에 절대 경로가 찍힌다.
   - 경로는 세션 scratchpad의 절대 경로를 쓰고, Windows에서도 `/`로 쓴다.
   - 기본 배율은 2다. 채팅용은 `scale: 1`이면 충분하다.
   - 여러 화면을 한 문서로 넘길 때는 `"pdf"`를 쓴다. 한 개의 `export.pdf`로 묶인다.
6. 고쳤으면 `save(uri)`로 저장하고, 고친 화면을 다시 내보내 전후를 함께 보여 준다.

## 참고
- `execute`가 실패하면 스니펫을 다시 보내지 않고 응답의 `editId`와 `edits`로 고쳐 다시 돌린다.
- 시안에 달린 리뷰 코멘트는 `.pen` 파일 밖에 있으므로 `comments` 도구(`action: "list"`)로 읽는다. 답글과 해결 처리는 사용자가 요청할 때만 한다.
- `uri`는 `file:///X:/경로/파일.pen` 형식이다. `get_app_state`가 준 값을 그대로 쓴다.
