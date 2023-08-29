## 모의면접을 생성하는 API 요청입니다.

<br>

### Request
**request header**
```json
{
  "Authorization":"jwt token"
}
```

**request body**
```json
{
  "categories": [
    "CATEGORY_NW",
    "CATEGORY_OS",
    "CATEGORY_DB",
  ]
}
```

<br>

### Response

**response body**
```json
{
  "interview_id":1,
  "account": {
    "id":1,
    "name":"usersname",
    "email":"user@email.com"
  },
  "question": [
    {
      "id":1,
      "question_id":1,
      "question":"이 개념에 대해 설명해주세요.",
    },
    {
      "id":2,
      "question_id":7,
      "question":"이 개념에 대해 설명해주세요.",
    },
    {
      "id":3,
      "question_id":2,
      "question":"이 개념에 대해 설명해주세요.",
    },
    ...
  ]
}
```