커밋 메시지 통일을 위한 컨벤션 입니다.

# 예시
```text
feat: Add eslint formater before commit

커밋 전에 혹시라도 포맷팅이 안된 파일을 업로드 할 수 있어서 추가함.

Resolves: #123
See also: #456, #332
```


# Head (requried)

```
[commit type]: Subject
```

- feat : 새로운 기능 추가 (거의 대부분?)
- fix : 버그 수정
- docs : 문서관련 수정 (.md, wiki등등)
- style : 코드 포맷팅, 세미콜론 누락, 등등 코드의 변경이 없는경우
- refactor : 코드 리팩토링
- test : 테스트 코드, 리팩토링 테스트 코드 추가
- chore : 빌드 업무 수정, 패키지 매니저 수정 등 위에 해당하지 않는 내용들

제목은 50자를 넘기지 않고, 대문자로 시작하며 마침표를 붙이지 않는다.
과거시제는 사용하지 않고 명령어로 작성한다.

# Body (optional)

```text
선택사항으로 제목에대한 부가적인 설명, 혹은 이유 등.
72자를 넘기지 않고 재목과 구분하기 위해 한줄 띄워서 작성한다.
```

제목으로 명확하게 설명이 된다면 굳이 추가할 필요 없다. 선택사항임.

# Footer (optional)

```text
Resolves: #123
See also: #456, #332
```

마찬가지로 선택사항임.
issue tracker id를 작성할 필요가 있는 경우에 추가한다.