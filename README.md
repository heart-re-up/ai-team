# ai-team

Claude가 Grok, Gemini, Codex에게 일을 나눠 맡길 때 쓰는 공통 규칙이다. 규칙은 [CLAUDE.md](CLAUDE.md)에 있다.

이 저장소에는 규칙만 둔다. 지시서와 답은 각 프로젝트의 `.ai-team/`에 커밋한다.

## 프로젝트에 연결하기

프로젝트 루트에서 실행한다.

```bash
git submodule add https://github.com/heart-re-up/ai-team.git .ai-team/rules
printf 'sandbox/\nlimits.md\n' > .ai-team/.gitignore
```

그다음 프로젝트의 `AGENTS.md`나 `CLAUDE.md`에 `.ai-team/rules/CLAUDE.md` 링크를 넣는다.

다른 PC에서는 프로젝트를 받은 뒤 `git submodule update --init`을 실행한다.

## 규칙 고치기

규칙을 고쳐 이 저장소에 push한 뒤, 각 프로젝트에서 다음을 실행하고 바뀐 서브모듈 버전을 커밋한다.

```bash
git submodule update --remote .ai-team/rules
```
