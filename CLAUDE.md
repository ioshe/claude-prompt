# Prompt Archive

Claude가 이 프로젝트에서 작업할 때 따라야 하는 규칙입니다.

## Commit Rules

- 모든 변경은 즉시 커밋
- Conventional Commits 스타일 사용
- 형식: `접두사: 설명`

### 접두사 목록

| 접두사 | 용도 |
|--------|------|
| `feat` | 새 프롬프트 추가 |
| `fix` | 기존 프롬프트 오류 수정 |
| `update` | 프롬프트 내용 개선 |
| `rename` | 파일/폴더 이름 변경 |
| `delete` | 프롬프트 삭제 |
| `docs` | CLAUDE.md 등 문서 수정 |
| `chore` | 기타 유지보수 |

### 예시

```
feat: add code-review prompt
feat: 코드-리뷰 프롬프트 추가
fix: correct typo in bug-fix-helper
update: improve analysis prompt clarity
docs: update commit rules
```

## File Rules

- 형식: `.md` (Markdown)
- 이름: **`YYYYMMDD-이름.md`** (날짜 접두사 + kebab-case)
  - 날짜: 생성일 기준 8자리 (예: `20260115`)
  - 이름: 한글/영어 모두 가능, kebab-case
  - 예: `20260115-코드-리뷰.md`, `20260115-trouble-shooting.md`
- 띄어쓰기 불가 (하이픈 `-` 사용)
- 위치: 해당 카테고리 폴더에 저장

## Categories

| 폴더 | 용도 |
|------|------|
| `coding/` | 코딩 관련 프롬프트 |
| `writing/` | 글쓰기 관련 프롬프트 |
| `analysis/` | 분석 관련 프롬프트 |
| `philosophy/` | 철학 관련 프롬프트 |
| `diary/` | 일기 관련 프롬프트 |

## Duplicate Management

다른 프롬프트를 기반으로 하는 경우, 파일 상단에 참조 표기:

```markdown
> Based on: [원본파일.md](../category/원본파일.md)

추가/수정된 내용...
```
