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

<hr />

## 20-12-08 스크럼
### J018 권예지
- 카드/계좌 거래 내역 조회 시, 년도와 월 검토하는 query 구현
- 최근 6개월 년도와 월을 구해 date list 리턴해주는 함수 구현
    - month, year는 UTC로 변경 필요
-  6개월 년도, 월을 선택할 수 있는 dropdown 구현
-  calendar 디자인 진행


### J169 임기봉
- 수입 지출
    - 추가 수정 모달 변경
        - select로 고정 payment, tag 줌
        - tag를 tag페이지에서 생성 한다는게 조금 ux면에서 안좋은 것 같아서 고민중
    - 다수 삭제 기능 추가
        - 체크박스
        - 삭제 상태 추가


### J188 정지찬
- 가계부 선택 페이지
    - 현재 선택된 가계부 glowing 효광
    - 가계부 선택시 cookie에 accountBookId 추가
    - dashboard 페이지로 이동
    - 추가/삭제 구현 중
- 피드백
    - 색상 random 주면 혼란스러울 수 있다
    - ${} 대신 params: { } 에 넣으면 더 좋을듯
    

### 고민점
- **MMS parsing format**
    - 있는 거 같은데 못찾겠다..
    - 직접 만들어야할지..?
    - format을 찾거나 만드신 팀이 있는지..?

<hr />

## 20-12-09 스크럼
### J018 권예지
-  Calendar Util 함수 구현
-  Calendar 페이지 구현

### J169 임기봉
- :sleeping_accommodation: 
- 로그인 페이지 디자인중
- 라우터 수정중

### J188 정지찬
- 가계부 선택페이지 구현 완료
- 디자인? 관련 피드백 받고 수정하면 좋을 듯
    - 카드 그림자
    - 배경 넣는다면 엄청 연하게
    - 현재 accountbook
    - 선택된 가계부 상단에 명시 + 여집합 opacity 줄이기
- 보고서 페이지 기능 구상중
    

### 고민점(optional)
- 통장 형식으로 디자인
    - 지금 디자인도 이쁩니다!
- accessToken 유무에 따라 routing 및 layout 적용  

<hr />

## 20-12-10 스크럼
### J018 권예지
- Calendar 페이지 
    - 리팩토링 (진행했지만 아직 더 필요..ㅎㅎㅎㅎ)
    - 수입/지출 체크박스 컴포넌트 구현
    - 체크 박스 선택에 따라 수입/지출 트랜잭션을 필터링해서 보여줄 수 있도록 TypeTemplate 구현

- Settings 페이지
    -  Settings에 필요한 userInfo 상태관리 진행
    - 설정(셋팅) 페이지 기본 틀 구현 & 로그인한 user 정보 출력
    - media query 적용
    
### J169 임기봉


### J188 정지찬
- 보고서 페이지 작성중
    - 일별 누적 지출 / 건별 평균 지출액 
    - 분석 항목 추가해야 함!
    - UTCMonth 수정해야한다
- cookie에서 accountBookId 추출하는 middleware도 만들어보자!!


### 고민점(optional)
- Cookie는 Header

