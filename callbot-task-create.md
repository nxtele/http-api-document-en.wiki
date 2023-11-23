# Create Task
## Brief Overview
This interface can create an AI dialing task.

## Request Method
* URL: https://nxbot.nxcloud.com/callcentre/api/v3/createTask
* Method: POST
* Content-Type: application/json
* Requires authentication: Yes
* authentication: refer to [CallBot Authentication](https://github.com/nxtele/http-api-document-en/wiki/callbot-authentication)

## Request Body


|Name|Location|Type|Required|Description|
|-|-|-|-|-|
|requestID|header|string| Yes ||Unique request id|
|uuid|header|string| Yes ||UUID provided by callee|
|createTs|header|string| Yes ||Request timestamp (seconds level)|
|sign|header|string| Yes ||Signature|
|body|body|object| No ||None|
|» productID|body|string| Yes | Product ID|Fixed value "callbot"|
|» userTaskID|body|string| Yes | Task ID|Requester's task ID (generated and guaranteed to be unique by caller), recommended to use UUID|
|» sceneID|body|string| Yes | Dialogue template ID|Dialogue template ID, login backend dialogue management - select corresponding template name to view|
|» taskCreateSetting|body|object| Yes | Task parameter setting|None|
|»» strategyName|body|string| Yes | Dialing strategy|Strategy name; Please login aibot platform->dialogue management->dialogue(find corresponding dialogue, click dialogue name or click edit)->click dialing strategy (top right) to view strategy name; This field can use default strategy by default; If other dialing strategies need to be set, please set on aibot platform|
|»» startupType|body|integer| Yes | Startup strategy|None|
|»» startupAt|body|integer| Yes | Startup timestamp|When startupType=2, the task startup timestamp|  
|»» zoneSecond|body|integer| Yes | Task time zone|Task working time zone offset from zero time in seconds, for example, Beijing time is 28800 seconds, Singapore time is -28800 seconds|
|»» dialAtWeekDay|body|string| Yes | Dial day of week|For task working time range, multiple values separated by English commas, range is [1,7], 1: Monday,...6: Saturday, 7: Sunday|
|»» dialAtUpHour|body|string| Yes | Dial hour (upper half)|Multiple values separated by English commas, for task working time range, range is [0,23], 0: [00:00 ~ 00:30] can dial, 1:[01:00 ~ 01:30] can,...23:[23:00 ~ 23:30] can dial|
|»» dialAtDownHour|body|string| Yes | Dial hour (lower half)|Multiple values separated by English commas, for task working time range, range is [0,23], 0: [00:30 ~ 01:00] can dial, 1:[01:30 ~ 02:00] can,...23:[23:30 ~ 24:00] can dial| 
|»» maxCall|body|integer| Yes | Robot quantity|Maximum concurrent calls|
|»» taskName|body|string| Yes | Task name|None|
|»» taskCallbackUrl|body|string| Yes | Task state change callback URL|URL type, callback when task status changes|
|» funcFlag|body|object| Yes | Task function flag|None|
|»» taskKeep|body|boolean| Yes | Task keep (permanent task keepalive)|Open keeps task active even if no call orders, otherwise task will end automatically|      
|»» roundRedial|body|boolean| Yes | Intra-round automatic redial|Open to automatically redial within a round if call not answered|
|»» wholeTTS|body|boolean| Yes | Whole TTS|Open to handle sentences containing variables as whole for TTS synthesis, must be open if variables present|
|»» smsEnable|body|boolean| Yes | SMS sending function switch|True to enable, after enabling calls orders completion SMS will be sent according to intent settings (SMS service needs to be enabled and appKey set in advance)|
|»» smsFuncFlag|body|[object]| Yes | SMS sending function|Use when smsEnable is true, need to fill in related fields as SMS sending conditions, intentID should not be duplicate, otherwise will overwrite by array order|
|»»» smsID|body|string| Yes | Sent SMS template ID|Can get SMS template ID to send through SMS template (please contact customer service to test SMS template before official SMS, test delivery rate)|
|»»» intentID|body|[string]| Yes | Intent ID|Intent ID to send SMS after calls completion according to settings|
|»»» intentName|body|[string]| Yes | Intent name|Intent name to send SMS after calls completion according to settings (same effect as setting intentID)|
|»» phoneEncrypt|body|boolean| Yes | Number encryption function|Enable to display encrypted number instead of real number on backend|
|other|body|string|No|None|None|
|taskCallbackUrl|body|string|No|Task callback URL|URL for task status callback|
|orderCallbackUrl|body|string|No|Order callback URL|URL for order status callback|


```json
{
  "productID": "callbot",
  "userTaskID": "string",
  "sceneID": "string",
  "taskCreateSetting": {
    "strategyName": "默认策略",
    "startupType": 1,
    "startupAt": 0,
    "zoneSecond": 0,
    "dialAtWeekDay": "string",
    "dialAtUpHour": "string",
    "dialAtDownHour": "string",
    "taskName": "string",
    "taskCallbackUrl": "string"
  },
  "funcFlag": {
    "taskKeep": false,
    "roundRedial": false,
    "wholeTTS": false,
    "smsEnable": false,
    "smsFuncFlag": [
      {
        "smsID": "string",
        "intentID": [
          "string"
        ],
        "intentName": [
          "string"
        ]
      }
    ],
    "phoneEncrypt": true
  },
  "other": "string",
  "taskCallbackUrl": "http://ikpvlbq.mp/ybsuiyb",
  "orderCallbackUrl": "http://ulz.lu/igb"
}
```

## Response Body
Status code **200**

|Name|Type|Required|Constraint|Description|
|-|-|-|-|-|
|» retCode|integer|true|none|0 for success, others for failure|
|» retMsg|string|true|none|none|
|» responseID|string|true|none|Random unique ID for request tracking, need to provide this request's responseID when locating problems|
|» taskID|string|true|none|Actual task ID returned by callee|

```json
{
    "retCode": 0,  
    "retMsg": "string",
    "responseID": "string",
    "taskID": "string"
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