## 모의면접을 생성하는 API 요청입니다.

<br>

### Request
**request header**
```json
{
  "Authorization":"jwt token"
}
```

**request param**
|Param Name|Type|example|
|:---:|:---:|:---:|
|interview|number|1|
|question|number|1|

<br>

### Response

**response body**
```json
{
  "interviewId"=1,
  "questionId"=1,
  "myAnswer"="",
  "gptAnswer"="",
  "additionalQuestion1"="",
  "additionalQuestion2"="",
  "additionalQuestion3"="",
}
```