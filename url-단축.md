### url 단축

#### URL

[GET] ~/shortner

| 메소드       | 파라미터명    | 설명                                                         |
| ------------ | ------------- | ------------------------------------------------------------ |
| query string | inputUrl| 단축시킬 주소                                                    |


#### 응답예시
```json
{
    "encodedUrl": "127.0.0.1:3000/4c9f"
}
```

#### inputUrl 이 들어오지 않았을 떼
```json
{
    "message" : "Null Value : inputUrl"
}
```

