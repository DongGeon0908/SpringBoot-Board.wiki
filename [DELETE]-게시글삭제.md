### URL

|METHOD|URL|...|
|---|---|---|
|DELETE|/api/member/{id}|게시글삭제|

### Request Header

```json
{
    "Content-Type": "application/json"
}
```

### Request Body

```json
{
   "email" : "wrjs@naver.com"
}
```

### Response Success

```json
{
  "status": 200,
  "message": "POST_UPDATE_SUCCESS",
  "data": null
}
```

### Response Fail Because Invalid Exception

```json
{
  "status": 400,
  "message": "INVALID_MEMBER_EMAIL"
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