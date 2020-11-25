

## 📚 Github Action Script 적용
- 참고: [appleboy 공식문서](https://github.com/appleboy/ssh-action)

<br />

### 🖥 터미널에 원격 접속할때 
```shell=
ssh host@123.456.789 

host@123.456.789's password: mypassword

```
<br />

### 📄 applyboy ssh 원격 접속 설정 githubAction.yml
```shell=
name: Node.js CI
...
jobs:
...
- name: executing remote ssh commands using password
  uses: appleboy/ssh-action@master
  with:
    host: ${{ secrets.HOST }}
    username: ${{ secrets.USERNAME }}
    password: ${{ secrets.PASSWORD }}
    port: ${{ secrets.PORT }}
    script: |
     whoami
     ls -al
```

<br />

### 🔐 Secrets 값 설정
- 프로젝트 > `Settings` > `Secrets`
~~~js
HOST: ncloud public IP
PASSWORD: ncloud 비밀번호
PORT: 22
USERNAME: ncloud username
~~~
<br />

![image](https://user-images.githubusercontent.com/13073517/100197275-735e4300-2f3d-11eb-990f-25c33c14fd8c.png)

<br />

### ⚠ 주의사항
- GitHub Secrets에 특수문자를 포함하여 저장하면 정상적으로 처리되지 않는 오류가 있기 때문에 비밀번호 등 되도록 일반문자로 등록하는 것이 좋습니다