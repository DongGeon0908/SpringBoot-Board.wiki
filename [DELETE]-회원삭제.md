### URL

|METHOD|URL|...|
|---|---|---|
|DELETE|/api/member|회원삭제|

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
  "message": "MEMBER_DELETE_SUCCESS",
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

### Response Fail Because Duplication Exception

```json
{
  "status": 400,
  "message": "NOT_EXIST_MEMBER"
}
```