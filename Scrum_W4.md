## 20-12-07 스크럼
### J018 권예지
- [BE] match 옵션 사용 시, ObjectId에 대한 비교는 `mongoose.Types.ObjectId`을 적용해서 비교해야 제대로 비교가 된다.
- transaction.model에 수입과 지출을 확인할 수 있는 type을 넣어 수입/지출, 수입, 지출에 대한 요청에 따른 그래프가 보일 수 있도록 했다.
- reducer를 나누려면 combineReducers를 적용해야할 것 같다. 더 알아보고 적용해봐야 할 듯하다.


### J169 임기봉
- useRef를 쓰면 props 전달할때 너무 더러워 진다.(8개 +@ props를 전달한다)
    - useRef 값들을 하나로 묶어서 보낼 수 는 없을까?
    - useRef 말고 다른 방법은 없을까?
- rechart라는 그래프 library를 사용 할때 값을 변환해야하는데, 이게 엄청 길어진다.
    - 좀 더 간단한 library가 없을까?
    - 꼭 변환해야 했었나?
- fab로 수정/삭제 작성 고민.
    - 수정은 fab에서 제외.
        - 너무 복잡해진다.
        - 선택이 안된다.

### J188 정지찬
- rest api 관련 코드 리팩토링
    - accountBookId를 params로 보낼 것!!
- uuid를 key prop으로 설정
    - delete 후 re-render시에 발생했던 문제 해결
    - 근데 왜 이런 오류가 났었는지에 대한 원인분석이 필요..
- AccountBook 선택 페이지 구현 중
    

### 고민점
- 로그인 전에는 보고서 보기 이런 게 보이면 안된다고 생각!
    - 오오!!! 그러네용!!
    - route / switch 코드 리팩토링 필요할 것 같습니다.

### 우리팀 정한 것
- **userId: token**
- **accoutBookId: 
  cookie에 값 저장하고, 
  API 전송할 때는 params로 넘기기로 결정**

~~~
get, delete 요청 -> params
post, patch 요청 -> body
~~~
