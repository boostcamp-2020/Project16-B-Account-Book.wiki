### 20-11-17 스크럼
### J169 임기봉 
- 타입 스크립트를 공부하면서 굳이 적용 해야 할지 고민입니다.
- koa를 조금 보긴 했는데 async/await 에러를 잡아 준다는게 신기했습니다. express 와 달리 try/catch를 쓸 필요 없다던데 조금 더 공부 해봐야 할것 같습니다.

### J188 정지찬
- 팀원들과 작성한 wiki 내용 리뷰
- 타입스크립트 온라인 강의 수강(조금...)
- Koa에 대해서 간단하게 공부해야겠습니다..!
- MongoDB vs MySQL에 대하여 팀원들과 고민해야 할 것 같습니다

### J018 권예지
- 어제 지찬님께서 정리해주신 내용으로 흐름을 잡았습니다.
- Koa에 대해 공부해볼 예정입니다.

<hr />

### 20-11-18 스크럼
### [FE] React 구조
- 이전 프로젝트 <br />
  👉 Components 디렉토리 안에, feature 별 디렉토리를 두고 개발 진행
- [Container 관리 예시](https://github.com/CodeSoom/week8-assignment-1/blob/daadaadaah/src/containers/LoginFormContainer.jsx) 방법도 있음
- [전역 상태 관리 공부](https://velog.io/@djaxornwkd12/%EC%A0%84%EC%97%AD%EC%83%81%ED%83%9C%EA%B4%80%EB%A6%AC-Redux%EC%97%90-%EB%8C%80%ED%95%B4-%EC%95%8C%EC%95%84%EB%B3%B4%EC%9E%90) 하기

### [FE] Redux 사용
- Redux vs Mobx 중 Redux 사용으로 결정

#### [HW] [TDD는 무엇이고 왜 하는것일까?](https://www.notion.so/6-TDD-584c7af698e444b8a3d1d9bf7f91e71b)
- 수업 듣기 전 함께 자료조사

<hr />

### 20-11-19 스크럼
## 권예지 J018
- typescript 공부
    - 도입은 안할 수 있음
- type을 써서 구조체처럼 사용할 수 있음을 배웠다.
- yarn에 대해서 조금 더 조사해보기
    - package.json을 그대로 사용 가능
    - npm과 호환성 그대로 유지하는데 성능이 더 빠르고, 일관적으로 버전관리가 잘된다.
## 임기봉 J169
- mongodb 공부
- koa 공부
- express가 koa보다 빠르다.
- mongodb
   - nosql(Not Only SQL)
  - Document Database. Collections으로 구성 되어 있는데 collection은 table이라고 생각 하면 편하고 table안에 record는 document로 구성 되어 있다.
  - document는 field/value 값을 가지는데 이것은 json이랑 거의 같은 구조라고 생각 하면된다.
  - 다른 점은 document가 생성 되면 고유 field 인 _id와 임의 숫자가 value값에 들어간다.
![mongodb](https://poiemaweb.com/img/mongodb-structure.png)
- 장점
  - document는 json 형태라고 볼수도 있으니 많은 언어에 호환이 된다.
  - 동적 스키마/Schema-less
    - collection내의 각 Document는 스키마가 없거나 다를 수 있다. (rdbms 는 schema 를 변경시 모든 데이터를 변경 해야 하지만 nosql은 그렇지 않다.)
    - joinless 대신 고속 crud query
    - Scalability(확장성)이 좋고 Sharding(db 분할 기술)클러스터 구축 이 가능하다

### webpack-dev-server public path vs contentbase
https://www.programmersought.com/article/923487066/
https://stackoverflow.com/questions/62991326/difference-between-publicpath-and-contentbase-in-webpack
https://stackoverflow.com/questions/40078688/webpack-publicpath-path-and-webpack-dev-server-contentbase-relationship

## 정지찬 J188
- webpack 설정 공부
- koa 가볍게 공부
- koa가 express보다 더 가볍다.


<hr />

### 20-11-20 스크럼
## 임기봉 J169
- redux 공부시작
- 제일 중요한 원칙?
    * 상태값을 하나의 객체에 저장
    * 상태값들은 불변 객체여야만 한다
    * 상태값은 순수함수에 의해서만 변경되어야 한다
    * api 호출은 부수효과(?)이므로 순수함수가 아니다
    * api 호출을 action 생성자 또는 미들웨어를 통해 하는것이 바람직하다 
## 정지찬 J188
- logo랑 service명 고민해보았습니다
- tailorbrands.com에서 로고제작
- 기획서(화면설계)에 가계부 선택 페이지 추가
- 주말동안 redux, koa, mongoDB 공부예정입니다


















