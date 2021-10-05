### URL

|METHOD|URL|...|
|---|---|---|
|GET|/api/post/{id}|게시글조회|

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
  "message": "POST_INQUIRY_SUCCESS",
  "data": {
    "title": "술좋아용",
    "content": "마시장 또 마시장",
    "email": "wrjs@naver.com"
  }
}
```

### Response Fail Because Not Found Exception

```json
{
  "status": 400,
  "message": "NOT_EXIST_POST"
}
```