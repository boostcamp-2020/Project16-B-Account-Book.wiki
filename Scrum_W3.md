## 20-11-30 스크럼
### J018 권예지
- 프로젝트 구조 공부
- favicon 만들기
    - [png -> ico 파일로 만들어주는 사이트](https://convertico.com/)
- slice.js 구조 여쭤보기
    - 파일을 나눌까?
    - 하나의 파일로 관리하되, 객체로 나눌까?
    - [결론] 일단은 하나로 써보자! 너무 길어져서 불편해지면 나누자^^!
### J169 임기봉
- sever 단일 test 작성.
    - 역시!!!
    - date 때문에 test 통과 안되서 date 넣는 방법 찾아 보기.
### J188 정지찬
- production / development 시 환경파일 분리
- redux toolkit 공부
- 웹 소켓 맛보기 (Socket.IO)

### 이번주 페이지 도전~! 💪
- 백로그 역할 넣기 & 이슈 등록
- 마일스톤 생성
- dashboard
- 카드/계좌
- 카테고리/태그
- 이번 주는 테스트는 **선택**
  (다음 주부터는 필수가 될 수 있음..^^)
  
### 할 일 - 남은 거
- 페이지 개발(이번주에 완성하기)
- 테스트 추가
- 배포

<hr />

## 20-12-01 스크럼
### J018 권예지
- 코드 리뷰를 바탕으로 코드 수정.

### J169 임기봉
- 코드 리뷰 함.

### J188 정지찬
- 코드리뷰를 바탕으로 수정 및 UI 추가 작업

### 이번주 페이지 도전~! 💪
- 공통 DB 만들기
- 대시보드
- 카드/계좌
- 카테고리/태그
- 이번 주는 테스트는 **선택**
  (다음 주부터는 필수가 될 수 있음..^^)
  
### 할 일 - 남은 거
- 페이지 개발(이번주에 완성하기)
- 테스트 추가
- 배포

<hr />

## 20-12-02 스크럼
### J018 권예지
- 결제수단 수정 기능 구현 예정

### J169 임기봉
- 로그인 구현중
    - (github) 서버에 토큰 발행까지 작성

### J188 정지찬
- Category / AccountBook api 작성
- Tag api 진행중
- 공통 DB 만들기

### 이번주 페이지 도전~! 💪
- 로그인
- 대시보드
- 카드/계좌
- 카테고리/태그
- 이번 주는 테스트는 **선택**
  (다음 주부터는 필수가 될 수 있음..^^)
  
### 할 일 - 남은 거
- 페이지 개발(이번주에 완성하기)
- 테스트 추가
- 배포

<hr />

## 20-12-03 스크럼
### J018 권예지
- 결제수단 수정 기능 구현
- sweetalert2 error, success, confirm 공통 템플릿 구현
- 상태관리 공부

### J169 임기봉
- 로그인 완성
   - 로그인 후 토큰 발행할때 유저 정보도 같이 줘야 할지 고민중

### J188 정지찬
- tag 페이지 드랍다운 이벤트 구현중

### 이번주 페이지 도전~! 💪

  
### 할 일 - 남은 거

### 고민점
- tag 를 accountbook 마다 관리
    - 한 사람이 tag를 등록할 경우, 같은 가계부를 관리 중인 다른 사람도 해당 tag를 똑같이 공유가능하는 것이 좋지 않을까 고민
- 결제수단의 경우 
    - 현재: 추가/수정/삭제하면 그 user가 쓰고있는 모든 가계부에 영향을 끼친다.
    - 가계부 별로 관리하려면 가계부 별 결제수단 관리가 필요 
~~~
accountBook - paymentMethod
["KB 국민카드", "카카오"]

user - paymentMethod
[{accoutBookId: objectId, name: "KB 국민카드"}, {accoutBookId: objectId, name: "카카오"}]
~~~
=> userId 추가, accountBook 스키마에도 card 정보 추가..?!

- 로그인 후 개인 정보 가져올때
    - 로그인 후 토큰 발행할때 유저 정보도 같이 줘야 할지 고민중
    - 아니면 따로 요청을 한번 더 보내는게 맞는지 고민중

<hr />

## 20-12-04 스크럼
### J018 권예지
- 특정 결제수단을 선택하면 보여지는 payment 상세 페이지 구현
- 리팩토링

### J169 임기봉
- 수입 지출 페이지 CRUD
    - useRef를 쓰기 위해서 props 전달을 많이 해서 코드가 너무 더러워졌다. 리펙토링이 시급하다.

### J188 정지찬
- tag 페이지 드랍다운 CRUD 기능 완성
- userId 받아오는 부분은 수정해야함(아직 하드코딩)
    

### 고민점
- transaction에 수입인지 지출인지 확인할 수 있는 컬럼 필요
    - 추가 외의 방법이 있을까?
    1) 양수 음수로 구분
    2) isExpenditure 같은 boolean을 추가적인 field로 준다
- aggregate 에서 match and 연산... 어떻게 해야할까

### 우리팀 정한 것
- **userId: token**
- **accoutBookId: cookie**

### 알게된 점
- JSON format의 default encoding은 UTF-8이다!

~~~
Content-type: application/json; charset=utf-8 designates the content to be in JSON format, encoded in the UTF-8 character encoding. Designating the encoding is somewhat redundant for JSON, since the default (only?) encoding for JSON is UTF-8. So in this case the receiving server apparently is happy knowing that it's dealing with JSON and assumes that the encoding is UTF-8 by default, that's why it works with or without the header.
~~~