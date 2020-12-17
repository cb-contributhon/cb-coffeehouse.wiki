# A structure of gRPC-applied microservices
***<ins>현재 내용 작성중</ins>***

구글은 마이크로서비스 아키텍처(Microservice Architecture (MSA))에서 서비스를 운영하면서 겪는 문제를 해결하고자, Stubby라는 내부 프레임워크를 만들어 사용하다가 이를 오픈소스화 하면서 gRPC가 탄생하였습니다.

위 gRPC 탄생배경 때문인지 스터디를 시작하고 "마이크로서비스에 적합하다", "마이크로서비스를 위한 프레임워크다", "마이크로서비스 스타일 아키텍처에 적용하기 좋다" 라는 말을 심심치않게 접하였습니다. 

**하지만, "gRPC를 가지고 마이크로서비스를 구현하면 어떤 형상이 되는가?"에 대한 궁금증을 시원하게 해결해주는 글을 접하지 못하였습니다.** 

그래서, 스터디를 진행하였고 이를 토대로 **<ins>"gRPC를 적용한 마이크로서비스의 구조"에 대해 이해한 바를 설명하고자 합니다.</ins>**

## gRPC 개요
TBD
(추가 개념 설명은 다른글 링크)
(다른 관점의 RESTful API와 비교 부분은 추가)

## gRPC 적용 포인트
TBD
(외부(유저와 통신) GraphQL / REST)
(내부(마이크로서비스간 통신) gRPC)

## gRPC와 마이크로서비스 아키텍처
우리가 많이 접하는 "클라이언트-서버 구조"에서 시작하여 한 단계식 설명을 진행해 보겠습니다. 아래의 그림은 스터디의 결과물로 실제 환경에 적용 및 테스트 한것이 아니기 때문에 현재는 예시 정도로 생각해 주시길 바랍니다. 이후 실제 환경에 적용시 환경, 소스코드와 함께 업데이트 하겠습니다.

### 기본적인 클라이언트-서버 구조
가장 많이 접하는 클라이언트-서버 구조 입니다. 클라이언트가 Service A를 요청하면 서버가 응답 합니다.
<p align="center">
  <img src="https://user-images.githubusercontent.com/7975459/102491888-31479d80-40b4-11eb-9e6b-3a606e39405f.png" width="40%" height="40%">
</p>

### 클라이언트-gRPC 서버 구조
위 구조에 gRPC적용하였습니다. 클라이언트가 stub을 통해 Service A를 요청하면, gRPC 서버가 응답 합니다.
<p align="center">
  <img src="https://user-images.githubusercontent.com/7975459/102491989-5b995b00-40b4-11eb-8724-ba8d72a3d3a3.png" width="40%" height="40%">
</p>

### Service A를 Microservice a와 b로 분리한 구조
위 구조에서 Service A가 Microservice a와 b로 분리된다면 어떻게 될까요? 아래와 같은 구조로 변화할 것이고, 다음과 같은 순서로 작업을 진행할 것 입니다.
1. 클라이언트는 stub을 통해 Service A를 요청
2. (실제로 Backend에서는) Microservice a 제공을 위한 작업을 시작
3. 작업 도중 stub을 통해 Microservice b를 요청
4. Microservice b 제공을 위한 작업을 시작
5. Microservice b 응답
6. Microservice a 나머지 작업 수행
7. Microservice a 응답 (Service A 응답으로 봐도 무방)
8. 클라이언트는 Service A 결과 수신

<p align="center">
  <img src="https://user-images.githubusercontent.com/7975459/102492026-65bb5980-40b4-11eb-8702-c3b36290ae99.png" width="70%" height="70%">
</p>

### gRPC를 적용한 마이크로서비스 구조
하지만, 마이크로서비스는 이렇게 정적인 구조가 아닙니다. 기본적으로 사용자 요청 부하에 따라 매우 동적으로 서비스 확장 및 축소(Autoscaling)를 수행하겠지요. 따라서, Microservice a와 b는 아래 구조와 같이 Endpoint 밑에 위치하여 동적 확장 및 축소(Autoscaling)을 반복할 것입니다. (아래 그림을 보실때 Endpoint를 LoadBalancer라고 생각하고 보셔도 괜찮습니다.)

1. 클라이언트는 stub을 통해 Endpoint로 Service A를 요청
2. Endpoint에서 적절한 gRPC 서버로 요청 전달
3. 요청을 전달 받은 gRPC 서버에서 Microservice a 제공을 위한 작업을 시작
4. 작업 도중 stub을 통해 Endpoint로 Microservice b를 요청
5. Enpoint에서 적절한 gRPC 서버로 요청 전달
4. 요청을 전달 받은 gRPC 서버에서 Microservice b 제공을 위한 작업을 시작
5. Microservice b 응답
6. Microservice a 나머지 작업 수행
7. Microservice a 응답 (Service A 응답으로 봐도 무방)
8. 클라이언트는 Service A 결과 수신

(요청 응답을 위한 경로는 IP transparency, Proxy 등의 적용 유무에 따라 달라질 수 있기 때문에 표기하지 않았습니다.)

<p align="center">
  <img src="https://user-images.githubusercontent.com/7975459/102492032-67851d00-40b4-11eb-9492-3f213bb4196c.png" width="100%" height="100%">
</p>


