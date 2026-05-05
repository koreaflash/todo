# Todo

의존성 없는 단일 HTML 파일 Todo 앱. 브라우저에서 바로 실행됩니다.

## 실행

`index.html` 파일을 브라우저로 열면 끝입니다. 빌드 단계나 서버가 필요 없습니다.

```sh
# Windows
start index.html

# macOS
open index.html

# Linux
xdg-open index.html
```

## 기능

- 할 일 추가 / 삭제 / 완료 토글
- 필터: 전체 / 진행중 / 완료
- 남은 항목 개수 표시 및 완료 항목 일괄 삭제
- LocalStorage 저장 — 새로고침 후에도 데이터 유지

## 기술 스택

- HTML / CSS / Vanilla JavaScript
- 외부 라이브러리, 빌드 도구, 백엔드 없음
- 데이터는 브라우저 LocalStorage에 보관 (`todos.v1` 키)
