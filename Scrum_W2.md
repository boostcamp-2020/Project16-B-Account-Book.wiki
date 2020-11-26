### 20-11-23 스크럼
### J169 임기봉 
- 주말동안 휴식 & 공부
- redux 공부 및 개념정리 => wiki 기술공유

### J188 정지찬
- 잠을 푹 잤습니다.
- redux, mongoDB, koa 공부
- 금융결제원 api 잠깐 고민해보았지만.. 무리라고 판단

<hr />

### 20-11-24 스크럼
- J018 권예지
    - koa 조금 공부 (필요한 거 찾기)
    - 백로그 틀 만들기
- J169 임기봉
    - error-handling 에 대한 공부
    - redux-toolkit 공부
- J188 정지찬
    - redux 인강듣기
    - koa + mongoose 설정 책 보기
    - koa에서 middleware 사용법 확인

<hr />

### 20-11-25 스크럼
- J018 권예지
    - Redux 공부
    - Redux 사용한 프로젝트 구조 확인 (components, modules 폴더는 이해 완료)
        - 아직 컨테이너 관련해선 공부 못했어요
    - 오늘 toolkit을 쓰면 어제 공부한 거에서 얼마나 편해지나를 확인해볼 예정입니다.
- J169 임기봉
    - redux-toolkit 공부 및 정리.
    - toolkit 만세
    - toolkit 찬양
- J188 정지찬
    - Redux 를 다시 봤지만 어렵네요
    - Redux middleware 는 더 어렵지만 그냥 쓰라는대로 쓰면 될 것같기도...
    - Redux-thunk를 많이 사용한다고 하지만, Redux-saga가 프로젝트와 더 맞을 것 같습니다

<hr />

## 20-11-26 스크럼
### J018 권예지
- 어제 지찬님이 마이쮸 준다고 하셨다! (zoom으로..😤 즐거웠다...🤪)
- Redux Toolkit 공부

### J169 임기봉
- 꿀잠 :sleeping_accommodation:
- useSelector 공부

### J188 정지찬
- Redux Toolkit 공부
- https://www.youtube.com/watch?v=9lCmbth63k0

<br />

### ✨ 오늘 할 일 
**0. PR에 대한 review 남기기**
- [질문: {payload: test }의 의미는?](https://github.com/boostcamp-2020/Project16-B-Account-Book/pull/8/files/ce57908f979f9e1e857bee6857fc98f85532d88e#diff-477432419647e6fd6b141f92b56d21105d8d218de7338cf9139bffbe2ceb73e2)
    -  { 객체 프로퍼티: 목표 변수 }로 변경 가능함 확인
    ~~~js
    let options = {
      title: "Menu",
      width: 100,
      height: 200
    };

    // { 객체 프로퍼티: 목표 변수 }
    let {width: w, height: h, title} = options;

    // width -> w
    // height -> h
    // title -> title

    alert(title);  // Menu
    alert(w);      // 100
    alert(h);      // 200
    ~~~

**1. trouble-shooting** <br/>
**2. issue / project / milestone** <br/>
**3. [FE] React - 협업 개발 방법**  
- 원자 단위 : 스토리북
- 컴포넌트 단위: 각 페이지에서 일부 일부를 각자 맡음
- 페이지 단위: 가장 빠르게 구현 가능 
    - but, 컴포넌트 재사용성을 위해서는 각자 하나를 개발하면 어떤 것을 개발했는지 바로바로 말해주고, 공유를 잘해야 함
    - 잘못하면 각 페이지 별로 각자 다른 느낌이 발생 할 수 있음
 
=> ✔ 2번과 3번을 섞어서 진행하기로 결정!! <br/>
=> 우선 header나 sidebar는 같이 만드는 것도 좋을 것 같네용 ㅎㅎ <br/>

<br/>

**4. 디자인 & 오늘 구현 목표!** 
- 우리 팀 색: `#19ce60`
    - 무슨 색인지 알고 싶다면 ㅎㅎ ↓
    - ![image](https://user-images.githubusercontent.com/13073517/100301675-fe8e1600-2fdb-11eb-958c-b743eab8313e.png) <br/>
- Header
- Sidebar
- 수입/지출 시각화(그래프)
- 결제 방식별 지출