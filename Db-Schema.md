## Collections

![erd](https://user-images.githubusercontent.com/57941049/99783866-59e48200-2b5e-11eb-9931-96e94e61a03a.jpeg)

## Mongoose schema
```js
const user = new Schema(
  {
    authName: String,
    authId: Number,
  },
);
```
```js
const accountBook = new Schema(
  {
    accountBookId: Number,
    accountBookName: String,
    accountBookAuthorizedUsers: [String],
  },
);
```
```js
const transactions = new Schema(
  {
    accountBookId: Number,
    date: Date,
    category: String,
    paymentMethod: String,
    description: String,
    cost: Number,
    tag: [String],
    imageUrl: String,
    author: String,
  },
);
```
```js
const paymentMethod = new Schema(
  {
    name: String
  },
);
```
```js
const category = new Schema(
  {
    name: String
  },
);
```
```js
const tag = new Schema(
  {
    name: String
  },
);
```



## Db Collection sample

### user
```js
const user = [{
  "_id": 1,
  "authName": "name",
  "authId": 1234,
},]
```
### accountBook

```js
const accountBook = [{
  "_id": 1,
  "accountBookId": 1,
  "accountBookName": 'Name',
  "accountBookAuthorizedUsers": ['Name'],
},]
```

### transactions
```js
const transactions = [{
  "_id": 1,
  "accountBookId": 1,
  "date": "2020-01-15 14:20",
  "category": "food",
  "card": "naver card",
  "description": "분식집에서 떡볶이 먹엇으~",
  "cost": 20000,
  "tag": ["분식집", "떡볶이"],
  "imageUrl": "https://www.asiatime.co.kr/news/data/20191217/p1065600532377147_587_thum.jpg",
  "author": "name",
},]
```
### account
```js
const account = [{
  "_id": 1,
  "name": "현대카드",
},{
  "_id": 2,
  "name": "네이버페이"
},]
```


### category
```js
const category = [{
  "_id": 1,
  "name": "food"
}, {
  "_id": 2,
  "name": "transportation"
}, {
  "_id": 3,
  "name": "education"
},]
```

### tag
```js
const tag = [{
  "_id": 1,
  "name": "분식집"
}, {
  "_id": 1,
  "name": "떡볶이"
},]
```