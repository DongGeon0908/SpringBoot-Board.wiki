### URL

|METHOD|URL|...|
|---|---|---|
|POST|/api/member|회원가입|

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
	"name" : "김동건",
	"age" : "18",
	"hobby" : "술먹고 술먹고 술먹고"
}
```

### Response Success

```json
{
  "status": 201,
  "message": "MEMBER_SIGN_SUCCESS",
  "data": null
}
```

### Response Fail Because InvalidArgument Exception 

```json
{
  "status": 400,
  "message": "INVALID_MEMBER_EMAIL"
}

{
  "status": 400,
  "message": "INVALID_MEMBER_NAME"
}

{
  "status": 400,
  "message": "INVALID_MEMBER_AGE"
}

{
  "status": 400,
  "message": "INVALID_MEMBER_HOBBY"
}
```

### Response Fail Because Duplication Exception

```json
{
  "status": 400,
  "message": "DUPLICATION_MEMBER_EMAIL"
}
```