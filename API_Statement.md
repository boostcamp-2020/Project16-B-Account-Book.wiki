### 🎈 User

|Name |HTTP METHOD |URL|Description|
|---|---|---|---|
|getUserInfo|GET|/user/info|해당 유저 정보 조회|
|getUsersByAccountBook|GET|/user/accountBook|해당 가계부에 소속된 유저 목록 조회|
|getInviteUsers|GET|/user/inviteUser|해당 가계부에 유저 추가|
|updateMembers|POST|/user/members|가계부에 초대할 멤버, 내보낼 멤버 리스트를 받아 <br /> 새로운 가계부 멤버 리스트로 수정|
|updateUserInfo|POST|/user|유저 정보 수정|
|postLoginGithub|POST|/user/githublogin|깃허브 OAuth 로그인|
|postLoginNaver|POST|/user/naverlogin|네이버 OAuth 로그인|
|postLoginKakao|POST|/user/kakaologin|카카오 OAuth 로그인|

<br />

### 🎈 Payment

|Name |HTTP METHOD |URL|Description|
|---|---|---|---|
|getPayments|GET|/payment|선택한 가계부의 모든 결제수단 조회|
|getTransactions|GET|/payment/:cardName/:type/:year/:month|선택한 카드의 [:year], [:month]의 결제내역 상세 조회 <br /> - type은 all(수입+지출), 수입, 지출|
|addPayment|POST|/payment|결제수단 추가|
|updatePayment|PATCH|/payment|결제수단 정보 수정|
|deletePayment|DELETE|/payment|결제수단 삭제|

<br />

### 🎈 Transaction

|Name |HTTP METHOD |URL|Description|
|---|---|---|---|
|getTransactions|GET|/transaction|해당 가계부의 거래 내역 조회|
|getCalendarTransactions|GET|/transaction/:year/:month|선택한 [:year], [:month]에 맞는 거래내역 조회|
|addTransaction|POST|/transaction|거래 내역 추가|
|updateTransaction|PATCH|/transaction|거래 내역 수정|
|deleteTransaction|DELETE|/transaction|거래 내역 삭제|


<br />

### 🎈 AccountBook

|Name |HTTP METHOD |URL|Description|
|---|---|---|---|
|getAllAccountBooks|GET|/accountBook|로그인한 사용자의 권한이 있는 모든 가계부 목록 조회|
|getAccountBook|GET|/accountBook/:accountBookId|특정 가계부 조회|
|createAccountBook|POST|/accountBook|가계부 생성|
|addAccountBookUsers|POST|/accountBook/users|가계부에 유저 추가|
|addAccountBookTag|POST|/accountBook/tag|가계부에 tag 추가|
|updateAccountBook|PATCH|/accountBook|가계부 이름 수정|
|updateAccountBookTag|PATCH|/accountBook/tag|가계부 tag 이름 수정|
|deleteAccountBook|DELETE|/accountBook/:accountBookId|가계부 삭제|
|deleteAccountBookTag|DELETE|/accountBook/:accountBookId/tag/:tagName|가계부 tag 삭제|