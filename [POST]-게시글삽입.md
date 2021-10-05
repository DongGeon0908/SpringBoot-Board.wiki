### URL

|METHOD|URL|...|
|---|---|---|
|POST|/api/post|게시글삽입|

### Request Header

```json
{
    "Content-Type": "application/json"
}
```

### Request Body

```json
{
	"email" : "wrjs@naver.com",
	"title" : "술좋아용",
	"content" : "마시장 또 마시장"
}
```

### Response Success

```json
{
  "status": 201,
  "message": "POST_INSERT_SUCCESS",
  "data": null
}
```

### Response Fail Because Invalid Exception

```json
{
  "status": 400,
  "message": "INVALID_MEMBER_EMAIL"
}

{
  "status": 400,
  "message": "INVALID_POST_TITLE"
}


{
  "status": 400,
  "message": "INVALID_POST_CONTENT"
}
```

### Response Fail Because Not Found Exception

```json
{
  "status": 400,
  "message": "NOT_EXIST_MEMBER"
}
```