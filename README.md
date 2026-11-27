# korean-writing

Claude가 사용자에게 보이는 한국어 문구를 쓸 때, 업계가 쓰는 말과 프로젝트 용어집에 맞춰 쓰게 하는 스킬 플러그인.

AI가 쓴 한국어 화면 문구에는 반복되는 어색함이 있다. 쉬운 말을 쓰려다 기술 행위를 고유어로 풀어 버리고("다시 재기", "그만 받기"), 동사 명사형을 이름표로 쓰고("못 보냄"), 화면마다 같은 개념을 다른 이름으로 부른다. 이 스킬은 쓰기 전에 저장소에서 이미 쓰는 말과 용어집을 찾게 하고, 마치기 전에 동사와 명사를 하나씩 점검하게 한다.

## 설치

Claude Code 안에서:

```
/plugin marketplace add calvinsnax/korean-writing
/plugin install korean-writing@korean-writing
```

또는 터미널에서:

```
claude plugin marketplace add calvinsnax/korean-writing
claude plugin install korean-writing@korean-writing
```

새 세션부터 적용된다. 화면 문구, 메일·알림, 가이드, 업데이트 내역, 블로그처럼 사용자가 읽는 한국어를 쓰거나 고칠 때 자동으로 불린다. 직접 부르려면 `/korean-writing`.

## 다루는 것

| 항목 | 내용 |
|---|---|
| 문체 | 매체별 기본 문체(화면은 해요체, 버튼은 명사형, 메일은 합쇼체, 문서는 합니다체), 고칠 때는 원본 문체 상속 |
| 용어 | 저장소에서 이미 쓰는 말 먼저 찾기, 프로젝트 용어집 우선, 한 단어에 한 뜻 |
| 동사 | 기술 행위는 업계가 쓰는 말로(재기 → 측정, 정하기 → 설정) |
| 제목 | 기능 이름으로, "~하기"는 따라 하는 절차에만 |
| 그 밖 | 직역투, 동사 명사형 이름표, 시스템 의인화, 단위, 묻지 않은 안심 문구, 만드는 쪽 편의로 쓴 장점 |

## 프로젝트 용어집

스킬은 저장소에서 용어집(`docs/glossary.md`, 프로젝트 스킬의 `references/glossary.md` 등)을 먼저 찾고, 있으면 그 용어집을 기준으로 삼는다. 없는데 같은 개념이 여러 곳에 나오면 용어집을 만들자고 제안한다. 형식은 [`skills/korean-writing/references/glossary-guide.md`](skills/korean-writing/references/glossary-guide.md)에 있다.

## 개발

```
claude --plugin-dir .   # 설치본 대신 소스로 실행
```

## 라이선스

MIT
