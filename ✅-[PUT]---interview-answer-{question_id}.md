## [PUT[ /interview/answer/{question_id}
## 모의면접 질문에 대한 사용자의 답변을 전송하는 API입니다.

<br>

### Request
**request header - must**
```json
{
  "Authorization":"jwt token"
}
```

**request body - form data**
```
question_id에 interview_question_id 전송
formdata : file 형식으로 mp3 파일 전송
```
<img width="961" alt="image" src="https://github.com/Q-CARD/QCARD-ai/assets/80109963/895af232-b38c-48e3-8713-291c0566e976">

<br>

### Response

**response body**

200:
```json
{
  "question_id":106
  "message":"정상적으로 전송됨."
}
```

500:
```json
{
  internal server error
}
```