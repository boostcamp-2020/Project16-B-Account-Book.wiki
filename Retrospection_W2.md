## 📄 2020.11.23 (월)

### What did we do?

- backend framework 설치(Koa), dotenv, lint + prettier, mongodb, mongoose
- schema 검토 및 부분 작성

### 📚 회고

#### 보완할 부분
- error-handling
    -  try-catch를 쓸지 아니면 전역 default error handling을 할지
    -  https://github.com/koajs/koa/blob/master/docs/error-handling.md  
    -  https://github.com/koajs/koa/wiki/Error-Handling  

- db와 통신하는 코드들을 어디에 둘지 고민.
    1. 서버에서 바로 db와 통신
    2. 따로 폴더에 분리
        - 분리시 model 폴더는 schema를 정의 하므로 다른 폴더에 넣기 예) user.repository.js
    3. schema 정의 하는 곳(model 폴더)에서 바로 db와 통신하는 code를 작성해서 그 메서드들을 export한다(schema로 만든 model 대신).
        - 파일에 책임이 3개이다. (스키마 정의, model을 만들고, db와 통신)

#### 내일 할것
- api 명세서 작성
- back log 작성



## 📄 2020.11.24 (화)
### What did we do?
- 
### 📚 회고
- 

## 📄 2020.11.25 (수)
### What did we do?
- 
### 📚 회고
- 
<br>

## 📄 2020.11.26 (목)
### What did we do?
- 
### 📚 회고
- 

<br>

## 📄 2020.11.27 (금)
## 🙋‍♂️ 이번주는 어땠나요?

## :hammer_and_wrench: 개선할 사항이 있을까요?

<br />

## 🤗 발표 후 받은 피드백
