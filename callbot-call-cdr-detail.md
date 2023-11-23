# Call Details
## Brief Overview
This interface can get call details (including text records)

## Request Method
* URL: https://nxbot.nxcloud.com/callcentre/api/v3/listOrderDetail 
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
|» orderList|body|[string]| Yes | Order List|Limit to a maximum of 500 order IDs|


```json
{
  "productID": "callbot",
  "userTaskID": "string", 
  "orderList": [
    "string"
  ]
}
```

## Response Body
Status code **200**


|Name|Type|Required|Constraint|Description|
|-|-|-|-|-|
|» retCode|integer|true|none|0 for success, others for failure|
|» retMsg|string|true|none|none|
|» responseID|string|true|none|Random unique ID for request tracking, need to provide this request's responseID when locating problems|
|» orderDetailList|[object]|true|none|none|
|»» orderID|string|true|none|none|
|»» userPhone|string|true|none|none|
|»» userName|string|true|none|none|
|»» sceneID|string|true|none|none|
|»» userTaskID|string|true|none|none|
|»» taskID|string|true|none|none|
|»» finish|boolean|true|none|none|
|»» other|string|true|none|none|
|»» callInfoDetailList|[object]|true|none|none|
|»»» Call Details|object|false|none|none|
|»»»» callID|string|true|none|none|
|»»»» callStatus|integer|true|none|none|
|»»»» callStartTs|integer|true|none|none|
|»»»» callAnswerTs|integer|true|Answered timestamp has value but does not necessarily mean call was answered, please refer to callStatus to determine call status|
|»»»» callEndTs|integer|true|none|none|
|»»»» callDuration|integer|true|none|none|
|»»»» callAudioUrl|string|true|none|Call recording URL (valid for 3 months), wav format such as https://xxxx.wav|
|»»»» intents|[object]|true|none|Can get intent tags through querying intent tag settings of task's dialogue template|
|»»»»» intentID|string|true|none|none|
|»»»»» intentTag|string|true|none|Can get through querying intent tag settings of task's dialogue template|
|»»»»» intentName|string|true|none|none|
|»»»» sms|[object]|false|none|none|
|»»»»» smsSendTs|integer|true|none|none|
|»»»»» sysMessageID|string|true|none|none|
|»»»»» smsContent|string|true|none|none|
|»»»» agent|object|false|none|none|
|»»»»» agentName|string|true|none|none|
|»»»»» agentGroup|string|true|none|none|
|»»»»» agentCallStatus|integer|true|none|none|
|»»»»» agentCallElapsed|integer|true|none|none|
|»»»» params|[object]|false|none|none|
|»»»»» name|string|true|none|none|
|»»»»» value|string|true|none|none|
|»»»» recordDetail|[object]|false|none|none|
|»»»»» recordWord|string|true|none|none|
|»»»»» recordIndex|integer|true|none|none|
|»»»»» recordRole|integer|true|none|none|
|»»»»» recordType|integer|true|none|none|
|»»»»» nodeID|string|true|none|none|
|»»»»» nodeDesc|string|true|none|none|
|»»»»» createTs|integer|true|none|none|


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
                    "callStatus": 8, 
                    "callStartTs": 14,
                    "callAnswerTs": 72,
                    "callEndTs": 35,
                    "callDuration": 9,
                    "callAudioUrl": "string",
                    "intents": [
                        {
                            "intentID": "string",
                            "intentTag": "string",
                            "intentName": "string"
                        }
                    ],
                    "sms": [
                        {
                            "smsSendTs": 3,
                            "sysMessageID": "string",
                            "smsContent": "string"
                        }
                    ],
                    "agent": {
                        "agentName": "string", 
                        "agentGroup": "string",
                        "agentCallStatus": 2,
                        "agentCallElapsed": 11
                    },
                    "recordDetail": [
                        {
                            "recordWord": "string",
                            "recordIndex": 0,
                            "recordRole": 0,
                            "recordType": 0, 
                            "nodeID": "string",
                            "nodeDesc": "string",
                            "createTs":0
                        }
                    ],
                    "params": [
                        {
                            "name": "string",
                            "value": "string"
                        }
                    ]
                }
            ]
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