# List Call Orders
## Brief Overview
This interface can list call orders

## Request Method
* URL: https://nxbot.nxcloud.com/callcentre/api/v3/listOrder
* Method: POST  
* Content-Type: application/json
* Requires authentication: Yes
* authentication: refer to [CallBot Authentication](https://github.com/nxtele/http-api-document-en/wiki/callbot-authentication)

## Request Body


|Name|Location|Type|Required|English Name|Description|
|-|-|-|-|-|-|
|requestID|header|string| Yes ||Unique request id|
|uuid|header|string| Yes ||UUID provided by callee|
|createTs|header|string| Yes ||Request timestamp (seconds level)|
|sign|header|string| Yes ||Signature|
|body|body|object| No ||None|
|» productID|body|string| Yes | Product ID|Fixed value "callbot"|
|» userTaskID|body|string| Yes | Task ID|Requester's task ID (generated and guaranteed to be unique by caller), recommended to use UUID|
|» options|body|object| Yes | Query conditions|None|
|»» orderID|body|[string]¦null| No | Call order ID|ID imported by caller when importing calls|  
|»» intentID|body|[string]¦null| No | Intent tag ID|Backend intent tag ID, can get through querying intent tag settings of task's dialogue template|
|»» intentName|body|[string]¦null| No | Intent tag name|Backend intent tag name, can get through querying intent tag settings of task's dialogue template|
|»» intentTag|body|[string]¦null| No | Intent tag tag|Custom intent tag tag|
|»» finish|body|integer¦null| No | Completed calls|None|
|»» turnTime|body|object¦null| No | Dialogue turn|None|  
|»»» gt|body|integer| No | Greater than|None|
|»»» lt|body|integer| No | Less than|None|
|»»» enable|body|boolean| Yes | Use dialogue turn condition|None|
|»» callDuration|body|object¦null| No | Call duration|None|
|»»» gt|body|integer| No | Greater than|None|  
|»»» lt|body|integer| No | Less than|None|
|»»» enable|body|boolean| Yes | Condition used|None|
|»» callStatus|body|[integer]¦null| No | Call status|Status of call belonging to call order. Refer to《Call Status Enumeration Values Document》for enumeration values.|
|» page|body|integer| Yes | Page number|None|
|» size|body|integer| Yes | Page size|None|


```json 
{
  "productID": "callbot",
  "userTaskID": "string",
  "options": {
    "orderID": [
      "string"
    ],
    "intentID": [
      "string"
    ],
    "intentName": [
      "string"  
    ],
    "intentTag": [
      "string"
    ],
    "finish": 1,  
    "turnTime": {
      "gt": 0,
      "lt": 0,
      "enable": true
    },
    "callDuration": {  
      "gt": 0,
      "lt": 0,
      "enable": true
    },
    "callStatus": [
      1
    ]
  },
  "page": 1,
  "size": 100
}
```

## Response Body
Status code **200**

|Name|Type|Required|Constraint|Description|
|-|-|-|-|-|
|» retCode|integer|true|none|0 for success, others for failure|
|» retMsg|string|true|none|none|
|» responseID|string|true|none|Random unique ID for request tracking, need to provide this request's responseID when locating problems|
|» totalCount|integer|true|none|none|
|» orderList|[object]|true|none|none|
|»» orderID|string|true|none|none|
|»» userPhone|string|true|none|none|
|»» userName|string|true|none|none|
|»» sceneID|string|true|none|none|
|»» userTaskID|string|true|none|none|
|»» taskID|string|true|none|none|
|»» finish|boolean|true|none|none|
|»» other|string|true|none|none|
|»» callInfoDetail|object|true|none|none|
|»»» callID|string|true|none|none| 
|»»» callStatus|integer|true|none|none|
|»»» callStartTs|integer|true|none|none|
|»»» callAnswerTs|integer|true|Answered timestamp has value but does not necessarily mean call was answered, please refer to callStatus to determine call status|
|»»» callEndTs|integer|true|none|none|
|»»» callDuration|integer|true|none|none|
|»»» callAudioUrl|string|true|none|Call recording URL (valid for 3 months), wav format such as https://xxxx.wav|
|»»» intents|[object]|true|none|Can get through querying intent tag settings of task's dialogue template|  
|»»»» intentID|string|true|none|none|
|»»»» intentTag|string|true|none|Can get through querying intent tag settings of task's dialogue template|
|»»»» intentName|string|true|none|none|
|»»» sms|[object]|false|none|none|
|»»»» smsSendTs|integer|true|none|none|
|»»»» sysMessageID|string|true|none|none|
|»»»» smsContent|string|true|none|none|
|»»» agent|object|false|none|none|
|»»»» agentName|string|true|none|Agent account|  
|»»»» agentGroup|string|true|none|Agent group name|
|»»»» agentCallStatus|integer|true|none|none|
|»»»» agentCallElapsed|integer|true|none|none|
|»»» params|[object]|false|none|none|
|»»»» name|string|true|none|none|
|»»»» value|string|true|none|none|


```json
{
    "retCode": 0,
    "retMsg": "string",
    "responseID": "string",
    "totalCount": 0,
    "orderList": [
        {
            "orderID": "string",
            "userPhone": "string",
            "userName": "string", 
            "sceneID": "string",
            "userTaskID": "string",
            "taskID": "string",
            "finish": false,
            "other": "string",
            "callInfoDetail": {
                "callID": "string",
                "callStatus": 0,
                "callStartTs": 0, 
                "callAnswerTs": 0,
                "callEndTs": 0,
                "callDuration": 0,
                "callAudioUrl": "string",
                "intents": [
                    {
                        "intentID": "string",
                        "intentTag": "string",
                        "intentName": "string"
                    }
                ],
                "agent": {
                    "agentName": "string",
                    "agentGroup": "string",
                    "agentCallStatus": 1,
                    "agentCallElapsed": 30
                },
                "params": [
                    {
                        "name": "string",
                        "value": "string"
                    }
                ],
                "sms": [
                    {
                        "smsSendTs": 0,
                        "sysMessageID": "string",
                        "smsContent": "string"  
                    }
                ]
            }
        }
    ]
}
```

# Return Response Code Enumeration

| Return Response Code | Error Reason |
|-|-|
| 0 | Success |
| 1 | General error |
| 2 | Missing parameter |
| 3 | Parameter format error |
| 4 | Parameter value error |   
| 4001 | Parameter content capacity error (too many array elements) |
| 5 | Server maintenance |
| 5001 | Internal server error |
| 6 | Signature incorrect |
| 6001 | Missing signature |
| 6001 | Missing signature |
| 6002 | Account does not exist|
| 6003 | User does not have permission|
| 7 | System busy|