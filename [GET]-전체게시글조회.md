### URL

|METHOD|URL|...|
|---|---|---|
|GET|/api/posts|전체게시글조회|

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
  "message": "POSTS_INQUIRY_SUCCESS",
  "data": [
    {
      "title": "술좋아용",
      "content": "마시장 또 마시장",
      "email": "wrjs@naver.com"
    },
    {
      "title": "술좋아용",
      "content": "마시장 또 마시장",
      "email": "wrjs@naver.com"
    },
    {
      "title": "술좋아용",
      "content": "마시장 또 마시장",
      "email": "wrjs@naver.com"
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

{
  "status": 400,
  "message": "NOT_EXIST_POST"
}
```