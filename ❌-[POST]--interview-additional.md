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
  "questionId":15,
  "answerNumber":1, // 1, 2, 3 중 하나 -> 추가 질문의 순서를 기입
  "answer":"답변입니다.",
}
```

<br>

### Response

**response body**
```json
{
  "message":"정상적으로 생성되었습니다."
}