### 📌 Mongoose 소개
Mongoose는 데이터를 위한 모델링 환경을 제공하는 ODM(object data modeling) 라이브러리다.

### 📌 Object modeling
```
    // user schema 정의
    const userSchema = new mongoose.Schema({
      name: {
        first: String,
        last: { type: String, trim: true }
      },
      age: { type: Number, min: 0 }
    });
   
    // user schema 사용하여 모델 생성
    const PUser = mongoose.model('PowerUsers', userSchema);
    
    // 모델로 유저 생성
    const johndoe = new PUser ({
      name: { first: 'John', last: '  Doe   ' },
      age: 25
    });

    // 저장
    johndoe.save(function (err) {if (err) console.log ('Error on save!')});

```

### 📌 프로젝트에서 느낀점

데이터의 type validation과 그외 자잘한것을 쉽게 도와줘서 너무 좋았다. 설정도 너무 쉽게 되서 좋았다. 가령 default값을 추가 혹은 수정 할때.