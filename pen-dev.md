# pen.dev 시안 작업

pen.dev 작업은 `pencil` MCP 도구만으로 끝난다. 사용자는 주로 시안을 확인하고, 시안은 PNG로 내보내 채팅에 보여 주는 것을 좋아한다.

## 하지 않는 것
- `pen` CLI나 `@pen.dev/cli` 패키지를 찾거나 실행하지 않는다. npm 폴더에서 문서를 뒤지지 않는다.
- `.pen` 파일을 Read, Grep, 셸로 열거나 고치지 않는다. pencil 도구 안내는 암호화돼 있다고 하지만 실제로는 JSON 텍스트다. 그래도 크고 구조가 깨지기 쉬우므로 내용은 pencil 도구로만 다룬다.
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

## 시안 파일을 잃지 않기
시안도 기획 자료다. 브랜치나 임시 폴더에만 남은 시안은 잃은 것으로 본다.
- `.pen` 파일은 저장소 안, 그 프로젝트가 정한 시안 폴더에만 만든다. scratchpad 같은 임시 폴더에는 내보낸 이미지만 둔다. 실험용 사본이 필요하면 같은 폴더에 만들고 끝나면 지운다.
- `.pen`을 만들거나 고친 작업은 같은 작업 브랜치에 커밋한다. 시안만 따로 둔 브랜치를 만들지 않는다.
- 작업을 끝내기 전과 워크트리를 지우기 전에 `git status -- '*.pen'`으로 커밋하지 않은 시안이 없는지 본다.
- 브랜치를 버릴 때는 그 브랜치에만 있는 `.pen`이 없는지 `git diff --name-status origin/develop...<브랜치> -- '*.pen'`으로 먼저 본다. 있으면 사용자에게 알린다.
- 두 브랜치가 같은 `.pen`을 고쳤으면 git의 자동 병합 결과를 믿지 않는다. 먼저 커밋 시각과 할 일 문서로 어느 쪽이 최종본인지 확인하고, 그래도 모르면 두 시안을 PNG로 보여 주며 사용자에게 묻는다.

## 참고
- `execute`가 실패하면 스니펫을 다시 보내지 않고 응답의 `editId`와 `edits`로 고쳐 다시 돌린다.
- 시안에 달린 리뷰 코멘트는 `.pen` 파일 밖에 있으므로 `comments` 도구(`action: "list"`)로 읽는다. 답글과 해결 처리는 사용자가 요청할 때만 한다.
- `uri`는 `file:///X:/경로/파일.pen` 형식이다. `get_app_state`가 준 값을 그대로 쓴다.
