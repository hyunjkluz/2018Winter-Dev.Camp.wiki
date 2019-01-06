### 단축 url 접속

#### URL

[GET] ~/

| 메소드       | 파라미터명    | 설명                                                         |
| ------------ | ------------- | ------------------------------------------------------------ |
| parameter | url| 단축시킨 주소                                                    |


#### 응답예시
```json
{
    "message": "Successfully Get Data",
    "originalUrl": "localhost:3000/shortner?iid=dlknsfkjn"
}
```

#### 서버 에러
```json
{
    "message" : "Internal Server Error : Database Error"
}
```

