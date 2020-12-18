## 20-12-14 스크럼
### J018 권예지
- 가계부에 등록되지 않은 User 들을 찾아 list를 return 해주는 API 개발
- 가계부 Member 추가/삭제하는 API 개발
- 초대 가능한 & 내보내기 가능한 Member List 를 보여주는 Modal을 구현
- 멤버 초대하기/내보내기를 위한 체크박스 상태관리 & 가계부에 등록할 User 배열 생성하는 함수 구현
- TO-DO 
    - 내가 가계부에서 빠지면, 다시 가계부 선택 페이지로 이동시키기
    - User 프로필 이미지 변경

### J169 임기봉
- 구글 Oauth로그인 기능 개발 중단
  - 사용하는 domain(piggy.kro.kr)을 현제 redirect로 되게끔 해서 redirect url인 (http://118.67.129.125:8080/)를 google에서 용납?을 못한다고 한다. 추후 수정하면 기능 추가 예정
- 내역추가에 currency를 선택할 수 있는 옵션 줌
  - 고민점: 이것을 currency를 그대로 db에 저장해도 될지?
    - db에 그대로 저장하게 되면 수정 사항이 어마어마하게 많아진다
  - 현제 상태: currency에 따라 기존 '원' 저장 방식으로 변환후 저장
- 그외 자잘한거
  - 내역 없으면 없다고 출력함
  - linechart responsive하게 변경

### J188 정지찬
- 보고서 페이지 필터링 기능 추가
- 카테고리/태그 드랍다운 기능 -> 보고서 페이지 이어지기
- front 배포 방법 찾아보기(nginx)


### 고민점(optional)
- 고정 수입 & 고정 지출
    - 하게되면 User DB 안에 Field로!
- currency
    - cost변환 없이 입력한 currency type으로 db에 저장해도 될지?
    - db에 그대로 저장하게 되면 수정 사항이 어마어마하게 많아진다
- 배포

<hr />

## 20-12-15 스크럼
### J018 권예지
- 이미지 업로드 코드 리팩토링

### J169 임기봉
- :sleeping_accommodation:...

### J188 정지찬
- 차트 관련 sort 수정
- Kakao 로그인 구현 중
    - email 받지 못하는 오류

### 고민 점(optional)
- 고정 수입 & 고정 지출
    - 하게되면 User DB 안에 Field로!
- 배포
    - FE/BE: Nginx 사용해서 배포하는 걸로 바꿔보기
    - BE: Ncloud -> PM2 배포
    - GitHub Action


### 일정
- **12월 15일 화요일**
    - 개발 스타일링, 리팩토링
    - **우리 팀 파이팅! 4시!! 🔥**
    - GitHub Action
    - 배포 방식 고민
    - 발표 주제 쓸 내용 정하기!
    - PPT 틀 잡기 (대충 어느 구성으로 갈지? 컨셉이라던지 ㅎㅎ)

    
- **12월 16일 수요일 16:00 까지**
    - 발표 주제 notion에 제출!
    - (개인) 이력서 작성
    - PPT 자료 만들기(내용 자세히)

    
- **12월 17일 목요일 16:00 까지**
    - 발표 자료 boostcamp@connect.or.kr로 제출
<hr />

## 20-12-16 스크럼
### J018 권예지
- 로딩 스피너 구현
- 로그인 페이지 디자인 일부 수정

### J169 임기봉
- :sleeping:
- 대시보드 default 값 추가
- slice 리펙토링 

### J188 정지찬
- 카테고리/태그 수정필요
    - 카테고리가 선택된 경우 해당 카테고리와 관련있는 태그들만 체크박스에 선택된 상태로 수정해야함
- TODO: slice.js 수정하기

### 고민 점(optional)
- dashboard 뭐를 추가하면 좋을까?!
    - 지난 달 보다 얼마나 더썼나?
    - 몇 % 더 썼는지?
    - ex) 전월에 비해 특정 카테고리에서 
    - 
- 가장 비중 높았던 것을 보여주기
- 식사, 카페/간식 등
 

### 일정
- **12월 16일 수요일 16:00 까지**
    - 발표 주제 notion에 제출!
    - (개인) 이력서 작성
    - PPT 자료 만들기(내용 자세히)
- 데이터 정제(?)..ㅎㅎ
- 백엔드 API 문서 작성
    - 
    <hr />
    
- **12월 17일 목요일 16:00 까지**
    - 발표 자료 boostcamp@connect.or.kr로 제출
<hr />


## 20-12-17 스크럼
### J018 권예지
- PPT 디자인 & 문장 수정
- User의 달력 시작 요일에 따라 다르게 보이도록 기능 수정 예정

### J169 임기봉
- 대시보드 
    - 카테고리별 지출 내역 표시
    - 전월 대비 지출 내역 표시
    - 전월 지출 내역 표시

### J188 정지찬
- 배포 관련 webpack 설정 검색
- bundleAnalyzer 플러그인을 사용해 bundle 문제점 확인
- react-icons 사이즈 줄이는 법 찾고있음..

<hr />

## 20-12-18 스크럼
### J018 권예지
- Setting 페이지 Modal scroll 적용 & Header 추가
- slice 페이지 별 파일 분리
  (payment, calendar, setting)
- 발표 스크립트 작성

### J169 임기봉
- 월 지출/수입 내역 필터 변경(gmt로 필터)
- transaction slice 생성 및 refactoring
- transaction input form css 변경

### J188 정지찬
- 보고서 페이지 filter가 category 나 tag 중 하나만 적용되도록 수정
- 약간의 code refactoring
- todo: slice.js 수정
- todo: 태그 삭제 -> store에 저장된 transaction 과 일치시켜야 함
