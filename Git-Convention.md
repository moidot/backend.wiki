## Git commit convention

- FEAT : 새로운 기능에 대한 커밋
- FIX : 버그를 고친 경우 커밋
- BUILD : 빌드 관련 파일 수정에 대한 커밋
- CHORE : 그 외 자잘한 수정에 대한 커밋
- CI : CI 관련 설정 수정에 대한 커밋
- DOCS : 문서 수정에 대한 커밋
- STYLE : 코드 스타일 혹은 포맷 등에 관한 커밋
- REFACTOR : 코드 리팩토링에 대한 커밋
- TEST : 테스트 코드 수정에 대한 커밋

## Git branch convention

- [main] : 메인 브랜치
- [prefix/..] : 작업 내용에 따라 생성한 이슈별 브랜치 

1. 구현/수정해야 하는 기능 혹은 작업에 대해 Issue 템플릿에 따라 Issue 생성
2. main 브랜치로부터 `prefix/...` 의 형태로 브랜치 생성 후 해당 브랜치에서 작업    
3. 작업 완료 후 main 브랜치로 Pull Request 생성
4. 작업 내용 리뷰 후 main 브랜치로 Merge