## 모의면접 별 모든 질문 & 추가질문을 전송하는 API입니다.

<br>

### Request
**request header**
```json
{
  "Authorization":"jwt token"
}
```

**request Path Variable**
|interview_id|number|
|:---:|:---:|

<br>

### Response

**response body**
```json
{
  "interview_id":1,
  "question": [
    {
      "id":1,
      "questionId":1,
      "question":"이 개념에 대해 설명해주세요.",
      "answer":"이 개념에 대해 설명해주세요.",
      "gptAnswer":"이 개념에 대해 설명해주세요.",
      "additionalQuestions":[
        "이 개념에 대해 설명해주세요.",
        "이 개념에 대해 설명해주세요.",
        "이 개념에 대해 설명해주세요.",
      ]
    },
    {
      "id":1,
      "questionId":1,
      "question":"이 개념에 대해 설명해주세요.",
      "answer":"이 개념에 대해 설명해주세요.",
      "gptAnswer":"이 개념에 대해 설명해주세요.",
      "additionalQuestions":[
        "이 개념에 대해 설명해주세요.",
        "이 개념에 대해 설명해주세요.",
        "이 개념에 대해 설명해주세요.",
      ]
    },
    {
      "id":1,
      "questionId":1,
      "question":"이 개념에 대해 설명해주세요.",
      "answer":"이 개념에 대해 설명해주세요.",
      "gptAnswer":"이 개념에 대해 설명해주세요.",
      "additionalQuestions":[
        "이 개념에 대해 설명해주세요.",
        "이 개념에 대해 설명해주세요.",
        "이 개념에 대해 설명해주세요.",
      ]
    },
    ...
  ]
}
```