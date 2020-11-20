## 📄 2020.11.16 (월)
### What did we do?
- `Wiki 작성`: Ground Rule, Coding/Issue/PR Convention
- `마스터 세션`: GitHub OAuth 수업
### 📚 회고
- 저번 3주차에 비해 경험자분들이 많아서 빠르게 진행됐던 것 같습니다.
- 새로운 팀원분들을 만나게 되어서 좋았습니다.
- 3 주차와 달리 멘토가 있어서 좋았습니다.

<br>

## 📄 2020.11.17 (화)
### What did we do?
- 그라운드 룰 완성
- DB 스키마 설계
- FE 개발환경 설정
### 📚 회고
- 스파크플러스에서 팀원들과 직접 만나서 작업하니 좋았습니다
- 밖에서 사람들을 만나서 기분이 좋았습니다
- 오프라인으로 만나서 좋았습니다. 개발 외에 결정할 사항이 많은 날은 직접 만나는 것도 좋은 것 같아요~!
<br>

## 📄 2020.11.18 (수)
### What did we do?
[10:00 ~ 10:55] 3일차 스크럼 진행 + 허겁지겁 test code 과제 작성
[11:00 ~ 12:20] 크롱님 마스터 세션 > test code 구현 실습
[13:30 ~ 15:00] work flow & 가계부 명세서 작성
- 크롱님의 조언에 따라 대략적인 화면 설계를 시작
- [비주얼 가계부](https://visualbank.io/app) 웹앱을 참고하여 구조 작성 시작
- work flow & 가계부 명세서 (완료)
    - VS code에 Draw.io extension을 설치한 후 live share를 통해 진행

![image](https://user-images.githubusercontent.com/38288479/99493488-a25f3c80-29b2-11eb-88b0-e098e44bfdc1.png)

![image](https://user-images.githubusercontent.com/38288479/99493565-cae73680-29b2-11eb-8e4a-4df28a4a31aa.png)

<hr />


## MMS -> Text Parsing
- 문자 내용을 통해 지출 카테고리를 어떻게 확인할 수 있을까?
~~~
[Web발신]
8,000원 일시불
딸부자네11번출구점
~~~

- [kakao/credit-card-sms-parser](https://github.com/kakao/credit-card-sms-parser)
    - 이건 아쉽지만 현재 지원 안함 

<hr />

## API 명세서 참고용
- 지난 번 3주차 프로젝트 API 명세서 [issue & comment](https://documenter.getpostman.com/view/10085882/TVYNYF44#1b94c1bf-8a22-4307-bb54-f8b122ed5dea)
- [Login API 문서](https://documenter.getpostman.com/view/7326919/TVemB9H7)

<hr />

### 📚 회고
- 진짜 크롱님 말씀대로 화면 설계가 되니까 쭉쭉 진행되어서 재밌었습니다!! 
- 소회의실 인원이 랜덤이라 신기했어요 3명... 2명... 1명....

<br>

## 📄 2020.11.19 (목)
### What did we do?
- 생활연구소 기업 네트워크 세미나 "그럴 수 있지"
- [PR, Issue 템플릿 생성](https://soft.plusblog.co.kr/66)
- [moqups를 활용한 화면 설계](https://app.moqups.com/ke9262o4KM/view/page/a8dc1668a)
- PR 수정(fast-refresh 플러그인 추가)
- 기술 스택 논의 내용 정리
- trouble shooting 정리한 내용들 공유
### 📚 회고
- 어제의 기획서(+flow chart)를 발전시켜서, 구체적인 화면설계 작업을 진행했다.
- 화면설계 및 기획서를 완성하지는 못했기 때문에, 추가적인 기능들을 개발을 진행하면서 추가할 예정입니다.
- 기획서를 만드는 작업이 생각보다 많이 어렵고 시간이 필요한 작업이라는 것을 깨달았습니다.
- 우와~ 벌써 한 주가 가버렸네?

<br>

## 📄 2020.11.20 (금)
## 🙋‍♂️ 이번주는 어땠나요?
- 일주일 빨리 가네요 :sob: 한것도 없는데:sob::sob::sob::sob::sob::sob::sob:
- 한 번 해본 미션이라 쉬울 줄 알았는데 역시나 그럴 일은~! ... (이하 생략)
- 스파크플러스에서 처음으로 팀원들 만나서 작업도 같이하고 밥도 먹었던 것 너무 좋았어요
    - :+1: 
- 기획이 어렵다는 걸 새삼 느끼게 되었습니다. 그동안 마스터님들이 제공해주신 기획서의 고마움을 느끼게 되었습니다.
- 공부 할께 너무 많아요 :sob::sob::sob::sob::sob::sob::sob::sob::sob::sob::sob::sob::sob::sob::sob::sob::sob:
- 
  ㄴ 공감합니다 🤪🤪
- 멘토님들이 확인하실 수 있다는 생각에 꼼꼼히 작업하게 되었지만, 그만큼 속도가 느려지는 것 같습니다.
<br />

## :hammer_and_wrench: 개선할 사항이 있을까요?
- 공부했던걸 기술공유에 올리면 좋을것 같습니다.
- 50 작업 후 10분 쉬기!!!!!!!!!!!!!!!!!!!
- 결정장애를 극복합시다!!
<br />

## 🤗 발표 후 받은 피드백
~~~js
다른 가계부와 차별점은?
          그래프를 통한 시각화 & 통계화
          깔끔하고 직관적인 UI (비주얼 가계부 참고)
해외에서도 가계부를 많이 쓸까?
https://defter.net/#packages
가계부는 이전에 해본 경험이 있으니까, 더 좋은 사용자 경험을 추가해줬으면 좋겠어요
반응형(모바일 지원)은 지원 안하나요? => 모바일도 가능하게 해야할 수도 있겠다.
실제로 가계부를 많이 쓰는지? => 자주 쓰는 사람들 사용자 경험을 받아야 할 수도 있겠다.
OAuth 로그인
       네이버 OAuth 로그인 => OAuth 로그인 API 신청한 user만 로그인 가능, 개발자 모드에서는 여러 사람 네이버 OAuth 로그인 불가능
       페이스북/구글 OAuth 로그인 => https 만 가능
       노란색 OAuth 로그인 => 넣지말자 ㅎㅎㅎㅎㅎ
~~~