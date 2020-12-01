# Git branching strategy and release management
주로 Git branching model이라고 불리는 Git 분기 전략과 배포 관리는 중요한 부분 입니다. 하지만, 정답이 있는것이 아니고 상황에 맞추어 적절히 수정가능 하기 때문에 처음 접하면 혼란 스럽기도 합니다. 그래서, 이를 간략히 설명하고자 합니다. 

## Git branches
Git branching model에서 유명한 [A successful Git branching model](https://nvie.com/posts/a-successful-git-branching-model/)에 따르면, 브랜치의 종류를 크게 **주요 브랜치(Main branches)** 와 **보조 브랜치(Supporting branches)** 로 분류 하고 있습니다.

### 주요 브랜치(Main branches)
`master` 브랜치와 `develop` 브랜치는 저장소 존재하는 주요 브랜치 이고, <ins>수명이 무한합니다.</ins>

#### `master`
`master` 브랜치는 항상 배포 가능 상태(*Production-ready* state)인 소스 코드를 저장 및 관리하는 브랜치 입니다.

#### `develop`
`develop` 브랜치는 개발을 진행하는 브랜치로 최신 개발 변경 사항을 적용한 소스코드를 저장 및 관리하는 브랜치 입니다.


### 보조 브랜치(Supporting branches)
`feature` 브랜치, `release` 브랜치, `hotfix` 브랜치는 "팀 구성원 간의 병렬 개발", "기능 분기를 쉽게 추적", "배포 준비", "배포 후 문제 신속 해결"할 수 있도록 지원합니다. 주요 브랜치와 달리 이 브랜치는 <ins>유한한 수명을 갖습니다.</ins>

#### `feature` 
`feature` 브랜치(`topic` 브랜치라고도 함)는  새로운 기능 개발 또는 버그 수정을 위해 `develop` 브랜치에서 분기하는 브랜치 입니다. 개발이 완료 후 `develop` 브랜치로 병합(merge) 합니다.

#### `release`
`release` 브랜치는 배포를 준비하는 브랜치로 모든 기능이 정상적으로 동작하는지 확인합니다.   

**Branch naming convention: 주로 `release-*`을 따르며 `*`에는 버전 정보를 기입함** (버전에 관한 자세한 사항은 [Sementic Versioning](https://semver.org/)을 참고 바랍니다.)

> `release` 브랜치와 별개로 `develop` 브랜치에서 개발을 계속 진행합니다.

#### `hotfix`
`hotfix` 브랜치는 배포한 버전에 문제가 생겨 긴급한 수정이 필요할 떄, `master` 브랜치에서 분기하는 브랜치입니다.   

**Branch naming convention: 주로 `hotfix-`을 따름**

> 배포한 버전에서 매우 큰 문제가 발생하였는데, `develop` 브랜치에서 개발을 진행하고 있습니다. 이런때 `hotfix` 브랜치를 활용하여 빠르게 버그를 수정하고, `master` 브랜치에 병합(merge) 합니다. 이 변경사항은 `develop` 브랜치에도 병합(merge) 합니다.


## Release management
GitHub에서 Release 및 Tag 하는 방법에 대하여 설명합니다.

[To be described]