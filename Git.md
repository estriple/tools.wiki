## 유용한 명령어

특정 로컬경로 로그 통계 확인

`git log --stat --로컬경로`

로그 리스트형 포맷 적용

`git log --pretty=format:"%h - %an, %ar : %s"`

브랜치와 머지 히스토리 그래프

`git log --pretty=format:"%h %s" --graph`

최근 2주간의 변경 이력

`git log --since=2.weeks`