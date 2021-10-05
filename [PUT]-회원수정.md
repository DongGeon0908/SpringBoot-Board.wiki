### URL

|METHOD|URL|...|
|---|---|---|
|PUT|/api/member|회원수정|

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
	"name" : "김동건건",
	"age" : "20",
	"hobby" : "술먹기"
}
```

### Response Success

```json
{
  "status": 200,
  "message": "MEMBER_UPDATE_SUCCESS",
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
  "message": "NOT_EXIST_MEMBER"
}
```