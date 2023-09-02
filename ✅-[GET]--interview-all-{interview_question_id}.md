## /interview/all/{interview_question_id}
## 모의면접의 interview_question_id 당 모든 값을 반환하는 api입니다.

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
|interview_question_id|number|1|

<br>

### Response

**response body**
```json
{
    "answer": "TCP 3-Way Handshake는 가상회선을 수립하는 단계입니다. 클라이언트는 서버에 요청을 전송할 수 있는지, 서버는 클라이언트에게 응답을 전송할 수 있는지 확인하는 과정에 해당됩니다. Sequence, ACK Packet을 주고받으며, 이미의 난수로 SYN 플래그를 전송하고, ACK 플래그에는 이를 더한 값을 전송합니다. 정확한 순서는 SYN, 다음에 ACK, 그리고 SYN과 ACK을 다음에 한 번 더 전송하는 순으로 일어납니다. TCP 4-Way Handshake는 TCP 연결을 해제하는 단계로, 클라이언트는 서버에게 연결 해제를 통지하고, 서버는 이를 확인하고 클라이언트에게 이를 받았음을 전송해주게 됩니다. 그 후에 최종적으로 연결이 해제되는데, 단 서버에서 소켓이 닫혔다고 송지해도 클라이언트 측에서는 일정시간 대기하는데, 그는 혹시나 패킷이 나중에 도착할 수 있기 때문을 방지하기 위해서입니다.",
    "id": 106,
    "additional_question_1": "3-way hand shake의 각 단계에 대해 자세히 설명해보세요.",
    "additional_question_2": "4-way hand shake에서 클라이언트와 서버가 각각 어떤 동작을 하는지 설명해보세요.",
    "additional_question_3": "4-way hand shake에서 왜 클라이언트는 일정 시간 동안 대기해야 하는지 설명해보세요.",
    "interview": 15,
    "question": 9,
    "gpt_answer": "TCP 3-Way Handshake는 클라이언트와 서버 간에 TCP 연결을 수립하는 과정입니다. 이 과정은 다음과 같이 진행됩니다.\n\n1. 클라이언트는 서버에게 연결 요청을 보내기 위해 SYN 패킷을 전송합니다. 이 패킷에는 클라이언트의 초기 순서 번호(Sequence Number)가 포함되어 있습니다.\n\n2. 서버는 클라이언트의 연결 요청을 받고, SYN 패킷을 받았다는 응답으로 ACK 패킷을 전송합니다. 이때, 서버는 자신의 초기 순서 번호를 클라이언트의 순서 번호에 1을 더한 값으로 설정합니다. 또한, 서버는 클라이언트의 SYN 패킷을 받았다는 의미로 SYN 패킷을 포함한 ACK 패킷을 전송합니다.\n\n3. 클라이언트는 서버의 ACK 패킷을 받고, 연결이 수립되었다는 의미로 ACK 패킷을 다시 서버에게 전송합니다. 이때, 클라이언트는 서버의 초기 순서 번호에 1을 더한 값을 자신의 순서 번호로 설정합니다.\n\n이렇게 3-Way Handshake가 완료되면 클라이언트와 서버는 연결이 수립되고, 데이터를 주고받을 수 있게 됩니다.\n\nTCP 4-Way Handshake는 클라이언트와 서버 간에 TCP 연결을 해제하는 과정입니다. 이 과정은 다음과 같이 진행됩니다.\n\n1. 클라이언트는 서버에게 연결 해제 요청을 보내기 위해 FIN 패킷을 전송합니다. 이때, 클라이언트는 더 이상 데이터를 전송하지 않을 것임을 나타내기 위해 FIN 플래그를 설정합니다.\n\n2. 서버는 클라이언트의 연결 해제 요청을 받고, ACK 패킷을 전송하여 클라이언트의 FIN 패킷을 받았다는 것을 알립니다.\n\n3. 서버는 더 이상 데이터를 전송하지 않을 것임을 나타내기 위해 FIN 패킷을 전송합니다. 이때, 서버는 자신의 초기 순서 번호를 클라이언트의 순서 번호에 1을 더한 값으로 설정합니다.\n\n4. 클라이언트는 서버의 FIN 패킷을 받고, ACK 패킷을 전송하여 서버의 FIN 패킷을 받았다는 것을 알립니다.\n\n이렇게 4-Way Handshake가 완료되면 클라이언트와 서버는 연결이 해제되고, 더 이상 데이터를 주고받을 수 없게 됩니다.",
    "additional_answer_1": "아니진짜레알모르겠어요..",
    "additional_answer_2": null,
    "additional_answer_3": null,
    "question_model": {
        "title": "3-way hand shake, 4-way hand shake 흐름에 대해서 설명해주세요.",
        "id": 9,
        "category": "CATEGORY_NW"
    }
}
```