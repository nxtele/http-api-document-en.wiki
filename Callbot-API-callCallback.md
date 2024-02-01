# callbot-api

> v1.0.0

Base URLs:

* <a href="https://nxbot.nxcloud.com">Production Environment: https://nxbot.nxcloud.com</a>

# aibot External API v3.0/Callback

## Authentication Method

Please refer to the documentation at https://github.com/nxtele/http-api-document/wiki/Callbot-API-authorization



## POST Call Callback(aibot->customer)

POST /api/v3/callCallback

> Request Body

```json
{
  "callbackType": 1,
  "orderID": "string",
  "userPhone": "string",
  "userName": "string",
  "sceneID": "string",
  "userTaskID": "string",
  "taskID": "string",
  "finish": true,
  "other": "string",
  "callInfoDetail": {
    "callID": "string",
    "callStatus": 1,
    "callStartTs": 0,
    "callAnswerTs": 0,
    "callEndTs": 0,
    "callDuration": 0,
    "callAudioUrl": "string",
    "hangupCause": "string",
    "termSipCode": "string",
    "intents": [
      {
        "intentID": "string",
        "intentTag": "string",
        "intentName": "string"
      }
    ],
    "sms": [
      {
        "smsSendTs": 0,
        "sysMessageID": "string",
        "smsContent": "string"
      }
    ],
    "agent": {
      "agentName": "string",
      "agentGroup": "string",
      "agentCallStatus": 1,
      "agentCallElapsed": 0,
      "agentLabel": "string",
      "manualCallStart": 0,
      "manualCallAnswer": 0,
      "manualCallEnd": 0,
      "manualHangupBy": 0
    },
    "params": [
      {
        "name": "string",
        "value": "string"
      }
    ]
  }
}
```

### Request Parameters

| Name                 | Position | Type     | Required | English Name                 | Description                                                  |
|---|---|---|---|---|---|
| requestID            | header   | string   | Yes      |                              | Unique request ID                                            |
| uuid                 | header   | string   | Yes      |                              | UUID provided by the callee                                  |
| createTs             | header   | string   | Yes      |                              | Request timestamp (in seconds)                               |
| sign                 | header   | string   | Yes      |                              | Signature                                                    |
| body                 | body     | object   | No       |                              | None                                                         |
| » callbackType       | body     | integer  | Yes      |                              | None                                                         |
| » orderID            | body     | string   | Yes      | Order ID                     | None                                                         |
| » userPhone          | body     | string   | Yes      | Phone number                 | None                                                         |
| » userName           | body     | string   | Yes      | User name                    | None                                                         |
| » sceneID            | body     | string   | Yes      | Script template ID           | None                                                         |
| » userTaskID         | body     | string   | Yes      | User task ID                 | None                                                         |
| » taskID             | body     | string   | Yes      | Task ID                      | None                                                         |
| » finish             | body     | boolean  | Yes      | Order completed              | None                                                         |
| » other              | body     | string   | Yes      | Transmitted field            | None                                                         |
| » callInfoDetail     | body     | object   | Yes      | Call details                 | None                                                         |
| »» callID            | body     | string   | Yes      | Call ID                      | None                                                         |
| »» callStatus        | body     | integer  | Yes      | Call status                  | None                                                         |
| »» callStartTs       | body     | integer  | Yes      | Call dialing timestamp       | None                                                         |
| »» callAnswerTs      | body     | integer  | Yes      | Call answering timestamp     | The presence of a value does not indicate that the call was answered. Please refer to callStatus to determine the call status. |
| »» callEndTs         | body     | integer  | Yes      | Call hang-up timestamp       | None                                                         |
| »» callDuration      | body     | integer  | Yes      | Call duration in seconds     | None                                                         |
| »» callAudioUrl      | body     | string   | Yes      | Call recording URL           | Call recording URL (valid for 3 months), in the format of wav, e.g., [https://xxxx.wav](https://xxxx.wav/) |
| »» hangupCause | body     | string   | Yes      | hangup cause                                                 | None |
| »» termSipCode | body | string | Yes | sip code | None |
| »» intents           | body     | [object] | Yes      | Intents                      | The intent tags can be obtained by querying the intent labels set for the script template to which this task belongs. |
| »»» intentID         | body     | string   | Yes      | Intent tag ID                | None                                                         |
| »»» intentTag        | body     | string   | Yes      | Intent tag                   | The intent tags can be obtained by querying the intent labels set for the script template to which this task belongs. |
| »»» intentName       | body     | string   | Yes      | Intent tag name              | None                                                         |
| »» sms               | body     | [object] | No       | SMS                          | None                                                         |
| »»» smsSendTs        | body     | integer  | Yes      | SMS sending timestamp        | None                                                         |
| »»» sysMessageID     | body     | string   | Yes      | SMS sending ID               | None                                                         |
| »»» smsContent       | body     | string   | Yes      | SMS content                  | None                                                         |
| »» agent             | body     | object   | No       | Agent-related information    | None                                                         |
| »»» agentName        | body     | string   | Yes      | Answering agent name         | None                                                         |
| »»» agentGroup       | body     | string   | Yes      | Answering agent group        | None                                                         |
| »»» agentCallStatus  | body     | integer  | Yes      | Agent answering status       | None                                                         |
| »»» agentCallElapsed | body     | integer  | Yes      | Agent answering duration     | None                                                         |
| »»» agentLabel       | body     | string   | Yes      | Agent label                  | None                                                         |
| »»» manualCallStart  | body     | integer  | Yes      | Manual call start timestamp  | None                                                         |
| »»» manualCallAnswer | body     | integer  | Yes      | Manual call answer timestamp | None                                                         |
| »»» manualHangupBy | body     | integer  | Yes      | Abandoning who hung up 0: none, 1: Agent hung up, 2: User hung up | None                                                         |
| »»» manualCallEnd | body | integer | Yes | Manual call end timestamp | None |
| »» params            | body     | [object] | No       | Variables                    | None                                                         |
| »»» name             | body     | string   | Yes      | Variable name                | None                                                         |
| »»» value            | body     | string   | Yes      | Variable value               | None                                                         |

#### Enumeration Values

|属性|值||
|---|---|---|
| Attribute           | Value |                                                              |
| » callbackType      | 1     | Task callback                                                |
| » callbackType      | 2     | Order callback                                               |
| » callbackType      | 3     | Call callback                                                |
| »» callStatus       | 1     | Call preparation                                             |
| »» callStatus       | 2     | Call scheduling                                              |
| »» callStatus       | 3     | Call dialing                                                 |
| »» callStatus       | 4     | Call ringing                                                 |
| »» callStatus       | 5     | Call in progress                                             |
| »» callStatus       | 6     | Call ended - Completed call                                  |
| »» callStatus       | 8     | Call ended - Invalid number                                  |
| »» callStatus       | 9     | Call ended - Temporarily unavailable                         |
| »» callStatus       | 10    | Call ended - User busy                                       |
| »» callStatus       | 11    | Call ended - User busy and rejected                          |
| »» callStatus       | 12    | Call ended - User rejected                                   |
| »» callStatus       | 13    | Call ended - User rejected                                   |
| »» callStatus       | 15    | Call ended - TTS synthesis failed                            |
| »» callStatus       | 16    | Call ended - Unknown reason                                  |
| »» callStatus       | 17    | Call ended - Blacklisted number                              |
| »» callStatus       | 18    | Call ended - User stopped                                    |
| »» callStatus       | 21    | Call ended - Invalid number (Number detection illegal, does not meet local number range) |
| »» callStatus | 22    | Call ended - Ring missed                                     |
| »» callStatus       | 23    | Call ended - No response to call                             |
| »» callStatus       | 24    | Call ended - Morning Media - Voice Mail                      |
| »» callStatus       | 25    | Call ended - Ring too long |
| »»» smsSendTs       | 0     | Not sent                                                     |
| »»» smsSendTs       | 1     | Sent                                                         |
| »»» smsSendTs       | 2     | Send successful                                              |
| »»» smsSendTs       | 3     | Send failed                                                  |
| »»» smsSendTs       | 4     | Clicked successfully                                         |
| »»» agentCallStatus | 1     | Call dialing                                                 |
| »»» agentCallStatus | 2     | Call ringing                                                 |
| »»» agentCallStatus | 3     | Call connected                                               |
| »»» agentCallStatus | 4     | Call completed                                               |
| »»» agentCallStatus | 10    | Call completed - Agent busy                                  |

> Response Example

> 200 Response

```json
{
  "retCode": 0,
  "retMsg": "string",
  "responseID": "string"
}
```

### Response Result

| Status Code | Meaning                                                 | Description | Data Model |
|---|---|---|---|
| 200         | [OK](https://tools.ietf.org/html/rfc7231#section-6.3.1) | Success     | Inline     |

### Response Data Structure

Status Code **200**

| Name         | Type    | Required | Constraints | Chinese Name     | Description                                                  |
|---|---|---|---|---|---|
| » retCode    | integer | true     | none        | Response code    | 0 for success, others for failure                            |
| » retMsg     | string  | true     | none        | Response message | none                                                         |
| » responseID | string  | true     | none        | Response ID      | Random unique ID used for request tracking, needed to provide the responseID for troubleshooting |
