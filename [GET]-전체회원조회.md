### URL

|METHOD|URL|...|
|---|---|---|
|GET|/api/members|전체회원조회|

### Request Header

```json
{
    "Content-Type": "application/json"
}
```

### Response Success

```json
{
  "status": 200,
  "message": "INQUIRY_MEMBER_SUCCESS",
  "data": [
    {
      "email": "wrjs@naver.com",
      "name": "김동건",
      "age": "18",
      "hobby": "술먹고 토하기"
    }
  ]
}
```

### Response Fail Because Not Found Exception

```json
{
  "status": 400,
  "message": "NOT_EXIST_MEMBER"
}
```