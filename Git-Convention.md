## Git commit convention
### convention
```
prefix: 작업 내용
```
### Prefix
- feat : 새로운 기능에 대한 커밋
- fix : 버그를 고친 경우 커밋
- build : 빌드 관련 파일 수정에 대한 커밋
- chore : 그 외 자잘한 수정에 대한 커밋
- ci : CI 관련 설정 수정에 대한 커밋
- docs : 문서 수정에 대한 커밋
- style : 코드 스타일 혹은 포맷 등에 관한 커밋
- refactor : 코드 리팩토링에 대한 커밋
- test : 테스트 코드 생성 및 수정에 대한 커밋

## Git branch convention
- [main] : 메인 브랜치
- [prefix/..] : 작업 내용에 따라 생성한 이슈별 브랜치 

1. 구현/수정해야 하는 기능 혹은 작업에 대해 Issue 템플릿에 따라 Issue 생성
2. main 브랜치로부터 `prefix/...` 의 형태로 브랜치 생성 후 해당 브랜치에서 작업    
3. 작업 완료 후 main 브랜치로 Pull Request 생성
4. 작업 내용 리뷰 후 main 브랜치로 Merge

## Pull Request
* 제목: 작업한 기능 내용
* 리뷰 받고 병합하기
* 리뷰 요청 받은 사람이 고쳐야될 것이나 질문 있으면 리뷰 달기, 아니면 병합하기
