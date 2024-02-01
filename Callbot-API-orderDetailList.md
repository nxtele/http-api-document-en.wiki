# callbot-api

> v1.0.0

Base URLs:

* <a href="https://nxbot.nxcloud.com">Production Environment: https://nxbot.nxcloud.com</a>

# aibot External API v3.0/Call Operations

## Authentication Method

Authentication details can be found in the documentation at https://github.com/nxtele/http-api-document/wiki/Callbot-API-authorization



## POST List Call Details

POST /callcentre/api/v3/listOrderDetail

Lists the detailed information of each call under a specific order ID.

> Body Request Parameters

```json
{
  "productID": "callbot",
  "userTaskID": "string",
  "orderList": [
    "string"
  ]
}
```

### Request Parameters

| Name         | Location | Type     | Required | Chinese Name | Description                                                  |
|---|---|---|---|---|---|
| requestID    | header   | string   | Yes      |              | Unique ID for the request                                    |
| uuid         | header   | string   | Yes      |              | UUID provided by the callee                                  |
| createTs     | header   | string   | Yes      |              | Request timestamp (in seconds)                               |
| sign         | header   | string   | Yes      |              | Signature                                                    |
| body         | body     | object   | No       |              | None                                                         |
| » productID  | body     | string   | Yes      | 产品id       | Fixed value "callbot"                                        |
| » userTaskID | body     | string   | Yes      | 任务id       | Task ID generated and guaranteed to be unique by the caller. It is recommended to use UUID. |
| » orderList  | body     | [string] | Yes      | 订单列表     | List of order IDs, limited to a maximum of 500               |

> Response Example

> 200 Response

```json
{
  "retCode": 0,
  "retMsg": "string",
  "responseID": "string",
  "orderDetailList": [
    {
      "orderID": "string",
      "userPhone": "string",
      "userName": "string",
      "sceneID": "string",
      "userTaskID": "string",
      "taskID": "string",
      "finish": true,
      "other": "string",
      "callInfoDetailList": [
        {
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
            {}
          ],
          "sms": [
            {}
          ],
          "agent": {
            "agentName": null,
            "agentGroup": null,
            "agentCallStatus": null,
            "agentCallElapsed": null,
            "agentLabel": null,
            "manualCallStart": null,
            "manualCallAnswer": null,
            "manualCallEnd": null,
            "manualHangupBy": 0
          },
          "params": [
            {}
          ],
          "recordDetail": [
            {}
          ]
        }
      ]
    }
  ]
}
```

### Response Result

| Status Code | Status Code Meaning                                     | Description | Data Model |
|---|---|---|---|
| 200         | [OK](https://tools.ietf.org/html/rfc7231#section-6.3.1) | Success     | Inline     |

### Response Data Structure

Status Code **200**

| Name                   | Type     | Required | Constraint | Chinese Name          | Description                                                  |
|---|---|---|---|---|---|
| » retCode              | integer  | true     | none       | Response Code         | 0 indicates success, others indicate failure                 |
| » retMsg               | string   | true     | none       | Response Message      | none                                                         |
| » responseID           | string   | true     | none       | Response ID           | Random unique ID used for request tracking. It needs to be provided when troubleshooting the specific request |
| » orderDetailList      | [object] | true     | none       |                       | none                                                         |
| »» orderID             | string   | true     | none       | Order ID              | none                                                         |
| »» userPhone           | string   | true     | none       | Phone Number          | none                                                         |
| »» userName            | string   | true     | none       | User Name             | none                                                         |
| »» sceneID             | string   | true     | none       | Script Template ID    | none                                                         |
| »» userTaskID          | string   | true     | none       | User Task ID          | none                                                         |
| »» taskID              | string   | true     | none       | Task ID               | none                                                         |
| »» finish              | boolean  | true     | none       | Order Completion      | none                                                         |
| »» other               | string   | true     | none       | Transmission Field    | none                                                         |
| »» callInfoDetailList  | [object] | true     | none       |                       | none                                                         |
| »»» Call Details       | object   | false    | none       | Call Details          | none                                                         |
| »»»» callID            | string   | true     | none       | Call ID               | none                                                         |
| »»»» callStatus        | integer  | true     | none       | Call Status           | none                                                         |
| »»»» callStartTs       | integer  | true     | none       | Call Start Timestamp  | none                                                         |
| »»»» callAnswerTs      | integer  | true     | none       | Call Answer Timestamp | The existence of a value for the answer timestamp does not indicate the call was answered. Please refer to the callStatus to determine the call status |
| »»»» callEndTs         | integer  | true     | none       | Call End Timestamp    | none                                                         |
| »»»» callDuration      | integer  | true     | none       | Call Duration         | none                                                         |
| »»»» callAudioUrl      | string   | true     | none       | Call Recording URL    | Call recording URL (valid for 3 months) in the format of wav, e.g., [https://xxxx.wav](https://xxxx.wav/) |
| »»»» hangupCause | string   | true     | none       | hangup cause                                                 | None                                                         |
| »»»» termSipCode       | string   | true     | none       | sip code                                                     | None |
| »»»» intents           | [object] | true     | none       | Intents               | Intents can be obtained by querying the intention labels of the corresponding script template |
| »»»»» intentID         | string   | true     | none       | Intention Label ID    | none                                                         |
| »»»»» intentTag        | string   | true     | none       | Intention Label Tag   | Intention labels can be obtained by querying the intention labels of the corresponding script template |
| »»»»» intentName       | string   | true     | none       | Intention Label Name  | none                                                         |
| »»»» sms               | [object] | false    | none       | SMS                   | none                                                         |
| »»»»» smsSendTs        | integer  | true     | none       | SMS Send Timestamp    | none                                                         |
| »»»»» sysMessageID     | string   | true     | none       | SMS Send ID           | none                                                         |
| »»»»» smsContent       | string   | true     | none       | SMS Content           | none                                                         |
| »»»» agent             | object   | false    | none       | Agent Information     | none                                                         |
| »»»»» agentName        | string   | true     | none       | Agent Name            | none                                                         |
| »»»»» agentGroup       | string   | true     | none       | Agent Group           | none                                                         |
| »»»»» agentCallStatus  | integer  | true     | none       | Agent Call Status     | none                                                         |
| »»»»» agentCallElapsed | integer  | true     | none       | Agent Call Duration   | none                                                         |
| »»»»» agentLabel       | string   | true     | none       | Agent Label           | none                                                         |
|»»»»» manualCallStart|integer|true|none|Manual Call Start|none|
|»»»»» manualCallAnswer|integer|true|none|Manual Call Answer|none|
|»»»»» manualHangupBy|integer|true|none|Abandoning who hung up 0: none, 1: Agent hung up, 2: User hung up|none|
|»»»»» manualCallEnd|integer|true|none|Manual Call End|none|
|»»»» params|[object]|false|none|Variables|none|
|»»»»» name|string|true|none|Variable Name|none|
|»»»»» value|string|true|none|Variable Value|none|
|»»»» recordDetail|[object]|false|none|Call Record Details|none|
|»»»»» recordWord|string|true|none|Record Text|none|
|»»»»» recordIndex|integer|true|none|Record Order|none|
|»»»»» recordRole|integer|true|none|Record Role|none|
|»»»»» recordType|integer|true|none|Record Type|none|
|»»»»» nodeID|string|true|none|Node ID|none|
|»»»»» nodeDesc|string|true|none|Node Description|none|
|»»»»» createTs|integer|true|none|Record Time|none|

#### Enumerated Values

| Property        | Value | Description                                    |
|---|---|---|
| callStatus      | 1     | Call Preparation                               |
| callStatus      | 2     | Dispatching                                    |
| callStatus      | 3     | Dialing                                        |
| callStatus      | 4     | Ringing                                        |
| callStatus      | 5     | In Call                                        |
| callStatus      | 6     | Call Completed                                 |
| callStatus      | 8     | Call Completed - Invalid Number                |
| callStatus      | 9     | Call Completed - Temporarily Unreachable       |
| callStatus      | 10    | Call Completed - User Busy                     |
| callStatus      | 11    | Call Completed - User Busy and Rejected        |
| callStatus      | 12    | Call Completed - User Rejected                 |
| callStatus      | 13    | Call Completed - User Rejected                 |
| callStatus      | 15    | Call Completed - TTS Synthesis Failed          |
| callStatus      | 16    | Call Completed - Unknown Reason                |
| callStatus      | 17    | Call Completed - Blacklisted Number            |
| callStatus      | 18    | Call Completed - User Terminated               |
| callStatus      | 21    | Call Completed - Invalid Number (Number Check) |
| callStatus | 22    | Call ended - Ring missed                       |
| callStatus      | 23    | Call ended - No response to call               |
| callStatus      | 24    | Call ended - Morning Media - Voice Mail        |
| callStatus      | 25    | Call ended - Ring too long |
| smsSendTs       | 0     | Not Sent                                       |
| smsSendTs       | 1     | Sent                                           |
| smsSendTs       | 2     | Send Successful                                |
| smsSendTs       | 3     | Send Failed                                    |
| smsSendTs       | 4     | Click Successful                               |
| agentCallStatus | 1     | Dialing                                        |
| agentCallStatus | 2     | Ringing                                        |
| agentCallStatus | 3     | Connected                                      |
| agentCallStatus | 4     | Call Completed                                 |
| agentCallStatus | 10    | Call Completed - Agent Busy                    |
| agentCallStatus | 12    | Call Completed - User Rejected                 |
| recordRole      | 0     | Robot Record                                   |
| recordRole      | 1     | User Record                                    |
| recordRole      | 2     | Agent Record                                   |
| recordType      | 5     | User Timeout                                   |
| recordType      | 6     | User Interruption                              |
| recordType      | 7     | User Normal Response                           |
| recordType      | 8     | Server Response                                |
| recordType      | 18    | Customer Service Reply                         |
