## [POST] /interview/start
## 모의면접을 생성하는 API 요청입니다.
```
type: TYPE_DEFAULT, TYPE_ALL, TYPE_ME
```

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
  ],
  "type": "TYPE_ALL"
}
```

<br>

### Response

**response body**
```json
{
    "interview_id": 15,
    "account": {
        "id": 1,
        "name": "abc",
        "email": "abc@gmail.com"
    },
    "question": [
        {
            "question": 6,
            "interview": 5,
            "gpt_answer": null,
            "additional_answer_1": null,
            "additional_answer_2": null,
            "additional_answer_3": null,
            "id": 5,
            "answer": null,
            "additional_question_1": null,
            "additional_question_2": null,
            "additional_question_3": null,
            "question_model": {
                "id": 6,
                "title": "JWT 토큰에 대해 설명해주세요.",
                "category": "CATEGORY_NW"
            }
        },
        {
            "question": 7,
            "interview": 5,
            "gpt_answer": null,
            "additional_answer_1": null,
            "additional_answer_2": null,
            "additional_answer_3": null,
            "id": 3,
            "answer": null,
            "additional_question_1": null,
            "additional_question_2": null,
            "additional_question_3": null,
            "question_model": {
                "id": 7,
                "title": "DNS가 무엇인가요?",
                "category": "CATEGORY_NW"
            }
        },
        {
            "question": 10,
            "interview": 5,
            "gpt_answer": null,
            "additional_answer_1": null,
            "additional_answer_2": null,
            "additional_answer_3": null,
            "id": 6,
            "answer": null,
            "additional_question_1": null,
            "additional_question_2": null,
            "additional_question_3": null,
            "question_model": {
                "id": 10,
                "title": "HTTP1, 2, 3의 특징을 차이점에 집중해서 설명해주세요.",
                "category": "CATEGORY_NW"
            }
        },
        {
            "question": 11,
            "interview": 5,
            "gpt_answer": null,
            "additional_answer_1": null,
            "additional_answer_2": null,
            "additional_answer_3": null,
            "id": 4,
            "answer": null,
            "additional_question_1": null,
            "additional_question_2": null,
            "additional_question_3": null,
            "question_model": {
                "id": 11,
                "title": "CORS란 무엇이며 이것에 대해서 설명해보세요.",
                "category": "CATEGORY_NW"
            }
        },
        {
            "question": 1,
            "interview": 5,
            "gpt_answer": null,
            "additional_answer_1": null,
            "additional_answer_2": null,
            "additional_answer_3": null,
            "id": 8,
            "answer": null,
            "additional_question_1": null,
            "additional_question_2": null,
            "additional_question_3": null,
            "question_model": {
                "id": 1,
                "title": "OSI 7계층에 대해 설명해주세요.",
                "category": "CATEGORY_NW"
            }
        },
        {
            "question": 9,
            "interview": 5,
            "gpt_answer": null,
            "additional_answer_1": null,
            "additional_answer_2": null,
            "additional_answer_3": null,
            "id": 10,
            "answer": null,
            "additional_question_1": null,
            "additional_question_2": null,
            "additional_question_3": null,
            "question_model": {
                "id": 9,
                "title": "3-way hand shake, 4-way hand shake 흐름에 대해서 설명해주세요.",
                "category": "CATEGORY_NW"
            }
        },
        {
            "question": 3,
            "interview": 6,
            "gpt_answer": null,
            "additional_answer_1": null,
            "additional_answer_2": null,
            "additional_answer_3": null,
            "id": 16,
            "answer": null,
            "additional_question_1": null,
            "additional_question_2": null,
            "additional_question_3": null,
            "question_model": {
                "id": 3,
                "title": "쿠키(Cookie)와 세션(Session)의 차이점에 대해 말해주세요.",
                "category": "CATEGORY_NW"
            }
        },
        {
            "question": 8,
            "interview": 5,
            "gpt_answer": null,
            "additional_answer_1": null,
            "additional_answer_2": null,
            "additional_answer_3": null,
            "id": 9,
            "answer": null,
            "additional_question_1": null,
            "additional_question_2": null,
            "additional_question_3": null,
            "question_model": {
                "id": 8,
                "title": "TCP 헤더에 대해서 설명해 주세요.",
                "category": "CATEGORY_NW"
            }
        },
        {
            "question": 5,
            "interview": 5,
            "gpt_answer": null,
            "additional_answer_1": null,
            "additional_answer_2": null,
            "additional_answer_3": null,
            "id": 2,
            "answer": null,
            "additional_question_1": null,
            "additional_question_2": null,
            "additional_question_3": null,
            "question_model": {
                "id": 5,
                "title": "TCP와 UDP의 차이를 설명해주세요.",
                "category": "CATEGORY_NW"
            }
        },
        {
            "question": 2,
            "interview": 5,
            "gpt_answer": null,
            "additional_answer_1": null,
            "additional_answer_2": null,
            "additional_answer_3": null,
            "id": 7,
            "answer": null,
            "additional_question_1": null,
            "additional_question_2": null,
            "additional_question_3": null,
            "question_model": {
                "id": 2,
                "title": "HTTP와 HTTPS의 차이점은 무엇인가요?",
                "category": "CATEGORY_NW"
            }
        }
    ]
}
```