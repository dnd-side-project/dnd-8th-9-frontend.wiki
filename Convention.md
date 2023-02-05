# PR
- 한명이 반드시 approve를 해야지만 merge가 가능하다.
- pr에서 자동 close하기 → 브랜치 삭제
- gif / 컴포넌트 관계성 첨부 파일 (중간 필수) - view
- 제목 : `feat: 이슈 제목`

# 브랜치 전략

- 네이밍: `feat/이슈번호`
- `main`(release) <- `develop`(개발) <- `feature`
  - feature -> develop: merge
  - develop -> main: squash merge

# 커밋 규칙 
- prefix : 소문자 + `:` + 공백

|타입|설명| 
|---|---| 
|내용 1|내용 2|
|내용 1|내용 2|
|내용 1|내용 2|
|내용 1|내용 2|
|내용 1|내용 2|

    - feat: 기능 구현
    - refactor: 코드 리팩토링
    - docs: 문서 수정
    - style: css 수정
    - fix: 버그 수정,  파일/폴더명 변경, typo
    - chore: 라이브러리 설치 및 config 수정