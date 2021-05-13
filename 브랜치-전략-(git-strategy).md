## git 전략

브랜치는 기본적으로 [gitflow](https://datasift.github.io/gitflow/IntroducingGitFlow.html)를 사용합니다. 

### 브랜치 종류 상세

|브랜치 종류| 설명|
|---|---|
|master|배포가 완료된 버전을 버전 태그를 통해 관리합니다.|
|develop| 개발 중인 내용이 합쳐지는 브랜치입니다. (디폴트 브랜치)|
|feat| 기능별로 나누어지는 브랜치입니다.|
|release| 배포를 위한 코드를 관리하는 브랜치입니다. 배포 준비 시 develop 브랜치에서 해당 브랜치로 옮깁니다.|
|hotfix| 배포된 버전의 긴급한 코드를 수정하는 브랜치입니다. 수정 완료 후 master과 develop 브랜치에 머지됩니다.|

### 브랜치명
|브랜치 종류| 설명|
|---|---|
|master|master|
|develop| develop |
|feat| feat/<issue_number> |
|release| release/v.x.x.x|
|hotfix| hotfix/<issue_number>|