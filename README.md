# songyi

송이의 작업 저장소입니다.

## 구조

- `.claude/skills/` — 이 프로젝트에서 Claude Code가 사용하는 스킬
- `skills/` — claude.ai 업로드용 스킬 ZIP과 출처, 라이선스 ([skills/README.md](skills/README.md))

## 메모

- 다른 저장소에서 가져온 코드는 출처와 라이선스를 함께 적어 둡니다.

## 설치한 Claude 스킬

전역 스킬 폴더(`~/.claude/skills/`)에 설치했습니다. 모든 프로젝트에서 쓸 수 있습니다.

| 스킬 | 하는 일 | 출처 |
| --- | --- | --- |
| `frontend-design` | 템플릿 같지 않은 UI 디자인 가이드 | [anthropics/skills](https://github.com/anthropics/skills) |
| `find-skills` | 필요한 스킬을 찾아 설치 도와줌 | [vercel-labs/skills](https://github.com/vercel-labs/skills) |
| `anydoc` | Word·PPT·Excel·PDF 등을 마크다운으로 변환 | [magnus919/agent-skills](https://github.com/magnus919/agent-skills) |
| `ui-ux-pro-max` | UI/UX 스타일·색상·폰트 데이터 검색 | [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) |
| `67` | 6개 에이전트가 각자 풀고 7번째가 심사 | [jakeschincariol/claude-illegal-codes](https://github.com/jakeschincariol/claude-illegal-codes) |
| `crash-out` | 답을 스스로 반박하며 검증 (환각 방지) | 〃 |
| `aura-farming` | AI 티 나는 디자인 금지 + 디자인 점검 | 〃 |
| `natural-report` | 보고서를 개조식 단답형·맑은 고딕·AI 티 없이 정리 | 직접 만듦 (`.claude/skills/natural-report/`) |
| `archify` | 아이디어·계획·코드를 인터랙티브 다이어그램(HTML)으로 | [tt-a1i/archify](https://github.com/tt-a1i/archify) (Apache-2.0) |
