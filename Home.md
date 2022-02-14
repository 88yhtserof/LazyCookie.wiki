## Git Branch
Git-flow를 사용하여 브랜치를 관리한다.

|브랜치|설명|
|------|---|
|main|배포 이력 기록(태그) 브랜치|
|develop|개발 브랜치|
|feature|기능 브랜치|
|release|배포 준비 브랜치|
|hotfix|유지보수 브랜치|

***

## 브랜치 이름 규칙
예)
feature-login/이슈번호_loging_layout   


## Commit 규칙
어떻게 보다는, 무엇과 왜를 설명한다.

예)
#이슈번호 login layout : 하단 바 생성

## merge 규칙
기능 브랜치로 merge할 경우 해당 기능 명으로 txt 파일을 만들고 Issue를 닫는 커밋을 생성한다.   
예)   
<1_main_layout>   
git checkout feature-main 
git merge 1_main_layout   
vi feature-main.txt   
git add feature-main.txt   
git commit -m '#1 main layout : close #1'   
   
feature-main.txt 내용   
#1 main layout merge   
