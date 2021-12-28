## 프로젝트 개요 및 필요성
    1. 개요: 세 가지 질문에 대한 답변을 바탕으로 사용자가 좋아할 만한 음식을 골라 추천하는 식사 메뉴 추천 앱
    2. 필요성
        - 기존 음식 추천 앱의 종류
            1. 무작위로 메뉴를 선정하여 추천 
            2. 건강/다이어트를 고려하여 추천
        - 기존 음식 추천 앱의 한계
            1. 상황이나 취향에 맞지 않는 메뉴를 추천함
            2. 현실적으로 챙겨먹기 어려운 식단을 추천함
        
        → 현실성 있는 메뉴 추천 앱이 필요
        
## 개발 방법 및 과제 수행 과정
    1. 개발 방법
        - 프론트엔드: 리액트 네이티브로 Expo Cli를 이용해 하이브리드앱 개발
        - 백엔드:
            - spring api server: 인텔리제이를 이용해 중간 다리 역할을 하는 스프링부트 api 서버 개발
            - django api server :
        - 협업: github, slack, gathertown
    2. 결과
    - 아래와 같은 기능을 수행하는 하이브리드앱을 개발함
        - 추천 알고리즘에 의한 메뉴 추천
        - 랜덤 메뉴 추천
        - 음식 먹은 기록 조회 및 수정
        - 좋아하는/싫어하는 음식 리스트 관리
        - 로그인 및 회원가입
        - 회원 정보 관리
        
## 기대효과
    - 메뉴 선택장애에서 오는 스트레스 감소를 통한 정신건강 개선
    - 식사 메뉴 고르는 데 쓰이는 시간 절약
    - 식사 기록 관리를 통해 건강한 식생활 가능

## Version 정리

`Major Version . Minor Version . Build or Maintenance Version`

1. Major Version: 기능과 콘텐츠에서 전체적으로 큰 변화가 있는 경우 1부터 1씩 증가시킨다.
2. Minor Version: 기능과 콘텐츠에서 부분적으로 큰 변화(추가/수정 등)가 있는 경우 0부터 1씩 증가시킨다. 
3. Build or Maintenance Version: 버그를 고치거나 스타일에 작은 변화가 있는 경우 0부터 1씩 증가시킨다.

### 참고자료
1. http://seorenn.blogspot.com/2012/02/version.html
2. https://docs.expo.dev/distribution/app-stores/#versioning-your-app
