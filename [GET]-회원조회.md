### URL

|METHOD|URL|...|
|---|---|---|
|GET|/api/member|회원조회|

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
  "message": "MEMBER_INQUIRY_SUCCESS",
  "data": {
    "email": "wrjs@naver.com",
    "name": "김동건",
    "age": "18",
    "hobby": "술먹고 토하기"
  }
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
```