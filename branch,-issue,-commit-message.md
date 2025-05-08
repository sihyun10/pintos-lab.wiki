### branch 관리 규칙  

- 각자의 브랜치를 따로 만든다.    
  각자 작업한 부분을 각자의 브랜치에 push ➔ pull request하고 남은 2명의 승인 후에 merge  

#### 🔗 branch naming convention  
- 형식 : `week{주차}-{이니셜}-{작업번호}`  
- 예시 : `week09-sha-01`

---

### Workflow  

1) Issue Creation  
  주차별 요구사항에 따라 개별 이슈를 생성한다.   
  commit을 할때, issue 번호도 함께 작성해준다.   

2) Branch Creation  
  네이밍 규칙(`week{주차}-{이니셜}-{작업번호}`)에 따라 브랜치를 생성하고 구현을 시작한다.  

3) Pull Request  
  작업이 완료되면 `main` 브랜치를 대상으로 PR을 연다.  

4) Code Review  
  모든 팀원이 PR을 검토하고, 피드백이나 개선 요청을 댓글로 남긴다.  

5) Approval  
  최소 2명 이상의 팀원이 PR을 승인한다.  

6) Merge  
  승인이 완료되면 팀이 모여 최종적으로 PR을 대상 브랜치에 merge 시킨다.
  
---

### Commit 메시지 컨벤션  

- feat : 새로운 기능 추가
- fix : 버그 수정
- docs : 문서 수정
- style : 코드 포맷팅, 세미콜론 누락, 코드 변경이 없는 경우
- refactor : 코드 리팩토링
- test : 테스트 코드, 리팩토링 테스트 코드 추가
- chore : 빌드 업무 수정, 패키지 매니저 수정