## [POST] /interview/additional
## 추가 질문의 답변을 전송하는 API입니다.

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
    "sequence":1, // 추가질문의 순서를 의미합니다(1, 2, 3만 가능)
    "question_id":107,
    "answer":"아니진짜레알모르겠서요..."
}
```

<br>

### Response

**response body**
```json
{
    "id": 107,
    "sequence": 1,
    "message": "성공적으로 저장됨."
}