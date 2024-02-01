# callbot-api

> v1.0.0

Base URLs:

* <a href="https://nxbot.nxcloud.com">Production Environment: https://nxbot.nxcloud.com</a>

# aibot External API v3.0/Task Operations

## Authentication Method

For authentication, please refer to the documentation at https://github.com/nxtele/http-api-document/wiki/Callbot-API-authorization



## POST Modify Task Function

POST /callcentre/api/v3/updateTask

### This interface only supports modifying tasks that are paused or not yet started.

1. The modification parameters only support taskCreateSetting and funcFlag.
2. Modifying the number encryption and SMS function parameters will not be effective for completed or imported numbers.
   The changes will take effect after 5 minutes.

> Body Request Parameters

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
    "maxCall": 0,
    "taskName": "string",
    "taskCallbackUrl": "string",
    "manualCallSetting": {
      "agentGroup": "string",
      "dispatchType": 0,
      "ratioCallRate": 0,
      "predictCallRate": 0
    }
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
  }
}
```

### Request Parameters

| Name                 | Position | Type     | Required | Chinese Name                         | Description                                                  |
|---|---|---|---|---|---|
| requestID            | header   | string   | Yes      |                                      | Unique request ID                                            |
| uuid                 | header   | string   | Yes      |                                      | UUID provided by the callee                                  |
| createTs             | header   | string   | Yes      |                                      | Request timestamp (in seconds)                               |
| sign                 | header   | string   | Yes      |                                      | Signature                                                    |
| body                 | body     | object   | No       |                                      | None                                                         |
| » productID          | body     | string   | Yes      | Product ID                           | Fixed value "callbot"                                        |
| » userTaskID         | body     | string   | Yes      | Task ID                              | Task ID generated and guaranteed to be unique by the requester (recommended to use UUID) |
| » sceneID            | body     | string   | Yes      | Dialogue Template ID                 | Dialogue template ID, go to the background "Dialogue Management" -> Select the corresponding template name to view |
| » taskCreateSetting  | body     | object   | Yes      | Task parameter settings              | None                                                         |
| »» strategyName      | body     | string   | Yes      | Dialing Strategy                     | Strategy name; log in to the aibot platform -> "Dialogue Management" -> "Dialogue" (find the corresponding dialogue, click the dialogue name or click Edit) -> Click "Dialing Strategy" (top right corner) to view the strategy name; this field can be used by default (default strategy); if you need to set other dialing strategies, please set a new strategy name on the aibot platform |
| »» startupType       | body     | integer  | Yes      | Startup Strategy                     | None                                                         |
| »» startupAt         | body     | integer  | Yes      | Startup Timestamp                    | The timestamp of task startup when startupType=2             |
| »» zoneSecond        | body     | integer  | Yes      | Task Time Zone                       | Task working time zone, an offset value in seconds relative to the zero time, for example, the value for GMT+8 is 8 * 3600=28800, and for GMT-8 it is -8 * 3600=-28800 |
| »» dialAtWeekDay     | body     | string   | Yes      | Dialing Weekday                      | For the task working time range, multiple values separated by commas, range is [1, 7], 1: Monday, ... 6: Saturday, 7: Sunday |
| »» dialAtUpHour      | body     | string   | Yes      | Dialing Hour (Upper Half-hour)       | Multiple values separated by commas, for the task working time range, range is [0, 23], 0: [00:00 ~ 00:30] can be dialed, 1: [01:00 ~ 01:30] can be dialed, ... 23: [23:00 ~ 23:30] can be dialed |
| »» dialAtDownHour    | body     | string   | Yes      | Dialing Hour (Lower Half-hour)       | Multiple values separated by commas, for the task working time range, range is [0, 23], 0: [00:30 ~ 01:00] can be dialed, 1: [01:30 ~ 02:00] can be dialed, ... 23: [23:30 ~ 24:00] can be dialed |
| »» maxCall           | body     | integer  | Yes      | Robot Quantity                       | Maximum number of concurrent robot calls                     |
| »» taskName          | body     | string   | Yes      | Task Name                            | None                                                         |
| »» taskCallbackUrl   | body     | string   | Yes      | Task Status Change Callback URL      | URL type, callback when the task status changes              |
| »» manualCallSetting | body     | object   | No       | Settings for Transfer to Human Agent | Only used for AICC templates                                 |
| »»» agentGroup       | body     | string   | Yes      | Agent Group ID                       | Agent Group ID                                               |
| »»» dispatchType     | body     | integer  | Yes      | Dialing Type                         | Dialing type, 0: none, 1: ratio-based dialing, 3: pre-test dialing 2.0 |
| »»» ratioCallRate    | body     | number   | Yes      | Agent Call Rate                      | Agent call rate (fill in this value for ratio-based dialing) |
|»»» predictCallRate|body|number| 是 | Pre-test call rate                   | Pre-test call rate (used for pre-test outbound)              |
|» funcFlag|body|object| 是 | Task function flags                  | none                                                         |
|»» taskKeep|body|boolean| 是 | Task keep (permanent task survival)  | When enabled, even if there are no call orders in the task, the task will not automatically end |
|»» roundRedial|body|boolean| 是 | Round-robin redial                   | When enabled, unanswered calls within a round will be automatically redialed once |
|»» wholeTTS|body|boolean| 是 | Whole sentence TTS                   | When enabled, sentences with variables will be treated as a whole for TTS synthesis; when there are variables, this must be enabled |
|»» smsEnable|body|boolean| 是 | SMS sending function switch          | true to enable; after the task call order ends, a message will be sent based on the set intention (SMS service needs to be activated in advance, and appKey needs to be set) |
|»» smsFuncFlag|body|[object]| 是 | SMS sending function                 | Used when smsEnable is true; fill in the relevant fields as conditions for sending SMS, please do not repeat intentID, otherwise it will be overwritten in array order |
|»»» smsID|body|string| 是 | Sent SMS template ID                 | The SMS template to be sent can be found through the SMS template (please contact customer service for SMS copy testing and delivery rate testing before sending the SMS template) |
|»»» intentID|body|[string]| 是 | Intention ID                         | After the call order ends, an SMS will be sent based on the set intention ID |
|»»» intentName|body|[string]| 是 | Intention name                       | After the call order ends, an SMS will be sent based on the set intention name (the effect is the same as setting intentID) |
|»» phoneEncrypt|body|boolean| 是 | Number encryption function           | When enabled, the displayed number in the background will be shown as an encrypted number |

#### Enumerated Values

| Attribute      | Value |                 |
|---|---|---|
| »» startupType | 1     | Manual Start    |
| »» startupType | 2     | Scheduled Start |
| »» startupType | 3     | Immediate Start |

> Example Response

> 200 Response

```json
{
  "retCode": 0,
  "retMsg": "string",
  "responseID": "string",
  "taskID": "string"
}
```

### Response Result

| Status Code | Status Code Meaning                                     | Description | Data Model |
|---|---|---|---|
| 200         | [OK](https://tools.ietf.org/html/rfc7231#section-6.3.1) | Success     | Inline     |

### Response Data Structure

Status Code **200**

| Name         | Type    | Required | Constraints | Chinese Name     | Description                                                  |
|---|---|---|---|---|---|
| » retCode    | integer | true     | none        | Response Code    | 0 for success, others for failure                            |
| » retMsg     | string  | true     | none        | Response Message | none                                                         |
| » responseID | string  | true     | none        | Response ID      | Random unique ID used for request tracking, required for troubleshooting |
| » taskID     | string  | true     | none        | Task ID          | Actual task ID returned by the callee                        |
