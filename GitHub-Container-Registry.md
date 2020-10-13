# GitHub Container Registry
GitHub Container Registry (for short GHCR)에 대하여 설명합니다. GHCR 이전에 GitHub Package Registry도 공개 되었고, 저는 처음에 이둘이 혼란스러웠기에 다른점도 함께 설명하고자 합니다.

GitHub Blog에 따르면 아래와 같이 두가지 모두 존재하는 것을 보실 수 있습니다.
- [Introducing GitHub Container Registry](https://github.blog/2020-09-01-introducing-github-container-registry/) - published in September 1st, 2020
- [Introducing GitHub Package Registry](https://github.blog/2019-05-10-introducing-github-package-registry/) - published in May 10th, 2019

## Overview of GitHub Container Registry
Kayla Ngan에 따르면, 2019년 5월 10일부터 배포된 GitHub Packages를 통해 수억개의 패키지가 GitHub에서 다운로드 되었고, Docker 패키지가 두번째로 큰 생태계를 구성하였습니다(가장 큰 생태계는 npm). 한편 GitHub은 GitHub Packages가 이미 소프트웨어 개발 및 배포에 대한 우수한 추적성을 보여주고 있음에도 **GitHub Container Registry를 사용하여 개발자에게 제공하는 경험과 성능을 개선하기 위해 새로운 기능을 추가하고 있습니다.**

### Introducing GitHub Container Registry
GHCR은 공개 베타를 진행중에 있고, **GHCR은 공개 이미지에 대해 무료** 입니다(베타 기간동안 비공개 이미지도 무료). GHCR은 GitHub Packages 내에서 컨테이너를 처리하는 방법을 개선하고 있으며, GitHub Actions와 함께 활용하면 보다 높은 시너지 효과를 나타낼 것으로 보입니다.

### The difference between GHCR and GitHub Packages Docker registry
GHCR 공개 1년 4개월 전에 GitHub Packages에서는 이미 Docker registry를 지원하고 있었습니다. 현재 GitHub 내에서 보이는 둘의 관계는 GHCR이 GitHub Packages에 포함된 형태 입니다. 하지만 둘에는 차이가 있습니다.

#### Domain of registry
| Registry                        | Host                  | Example URL                                       |
|:-------------------------------:|:--------------------: |:-------------------------------------------------:|
| GitHub Packages Docker registry | docker.pkg.github.com | docker.pkg.github.com/OWNER/REPOSITORY/IMAGE_NAME |
| GitHub Container Registry       | ghcr.io               | ghcr.io/OWNER/IMAGE_NAME                          |

According to [Domain changes](https://docs.github.com/en/free-pro-team@latest/packages/getting-started-with-github-container-registry/migrating-to-github-container-registry-for-docker-images#domain-changes)


#### Potision of registry
- Packages registry: 패키지 레지스트리는 깃허브 저장소에 속함
- Container registry: 컨테이너 레지스트리는 개인 계정이나 조직(Organization)에 속함

따라서, GHCR은 Docker Hub를 이용할 때와 유사하게 저장소와 무관한 이미지 푸시가 가능합니다. 기능만 조금 추가 된다면 GHCR이 Docker Hub를 대체하는 서비스로서 자리매김 할지도 모릅니다.


## Getting started with GitHub Container Registry
To be updated with the following sections
## Creating a personal access token

## How to use it
### GitHub Actions

### Command Line Interface

## Where to find container images
- Organization > Packages
- Private account > Packages
