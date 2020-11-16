## Commit Convention
### 형식
```jsx
[FE] fix: 내용~~~ #14(이슈번호)
~~~~ 한 줄 띄고 ~~~~
- 상세내용
- 상세내용
```

### 타입 종류
- **`feat`**: 새로운 기능을 추가
- **`fix`**: 버그 수정
- **`refactor`**: 코드 리팩토링
- **`style`**: 코드 형식, 정렬, 주석 등의 변경(동작에 영향을 주는 코드 변경 없음) - css 수정
- **`test`**: 테스트 추가, 테스트 리팩토링(제품 코드 수정 없음, 테스트 코드에 관련된 모든 변경에 해당)
- **`docs`**: 문서 수정(제품 코드 수정 없음, md 작성)
- **`chore`**: 빌드 업무 수정, 패키지 매니저 설정 등 위에 해당되지 않는 모든 변경(제품 코드 수정 없음)
- **`build`**: 모듈 설치
- **`CI`**: config 파일 수정 시 (webpack.config 같은 파일 수정 시)

<br>

## Issue Convention (label과 함께 생성)
```js
## 💡 이슈 내용
- 해당 이슈의 내용과 기대되는 결과를 적어주세요.

## ✅ 작업 내용
- [ ] Todo1
- [ ] Todo2
```

<br>

## PR Convention
```js
## ✅ 작업 내용
- [ ] Todo1
- [ ] Todo2

## 🔨 변경로직
- 내용을 적어주세요.

## 📸 스크린샷 (Optional)

## 🔒 관련이슈 (Optional)
- (close #issueNumber) 형식으로 닫을 이슈를 명시해주세요.
```

<br>

## Git 브랜치 전략
### 1. `master`: Production 브랜치
### 2. `dev` → 개발용 브랜치
### 3. 기능별 브랜치
- `dev` 브랜치에서 각자 checkout해서(e.g.`issue-list`) 생성
- 개발 완료 후, dev 브랜치로 다시 merge