# callbot-api

> v1.0.0

Base URLs:

* <a href="https://nxbot.nxcloud.com">Production Environment: https://nxbot.nxcloud.com</a>

# aibot External API v3.0/Callback

## Authentication Method

To authenticate, please refer to the documentation https://github.com/nxtele/http-api-document/wiki/Callbot-API-authorization



## POST Task Callback (aibot->customer)

POST /api/v3/taskCallback

> Body Request Parameters

```json
{
  "callbackType": 1,
  "userTaskID": "string",
  "taskID": "string",
  "sceneID": "string",
  "taskStatus": 1,
  "createTs": 0,
  "taskStat": {
    "answerOrderCount": 0,
    "finishOrderCount": 0,
    "totalOrderCount": 0,
    "finishRate": 0,
    "totalAnswerCall": 0,
    "totalCall": 0,
    "answerRate": 0
  }
}
```

### Request Parameters

| Name                | Location | Type          | Required | Chinese Name              | Description                                                  |
|---|---|---|---|---|---|
| requestID           | header   | string        | Yes      |                           | Unique request ID                                            |
| uuid                | header   | string        | Yes      |                           | UUID provided by the callee                                  |
| createTs            | header   | string        | Yes      |                           | Request timestamp (in seconds)                               |
| sign                | header   | string        | Yes      |                           | Signature                                                    |
| body                | body     | object        | No       |                           | None                                                         |
| » callbackType      | body     | integer       | Yes      | Callback type             | None                                                         |
| » userTaskID        | body     | string        | Yes      | Caller's task ID          | None                                                         |
| » taskID            | body     | string        | Yes      | Callee's task ID          | None                                                         |
| » sceneID           | body     | string        | Yes      | Script template ID        | None                                                         |
| » taskStatus        | body     | integer       | Yes      | Task status               | None                                                         |
| » createTs          | body     | integer       | Yes      | Task creation timestamp   | None                                                         |
| » taskStat          | body     | object        | Yes      |                           | None                                                         |
| »» answerOrderCount | body     | integer       | Yes      | Answered order count      | None                                                         |
| »» finishOrderCount | body     | integer       | Yes      | Completed order count     | None                                                         |
| »» totalOrderCount  | body     | integer       | Yes      | Total order count         | None                                                         |
| »» finishRate       | body     | number(float) | Yes      | Task completion rate      | Rounded to 2 decimal places, calculated as finishOrderCount/totalOrderCount |
| »» totalAnswerCall  | body     | integer       | Yes      | Total answered call count | None                                                         |
| »» totalCall        | body     | integer       | Yes      | Total call count          | None                                                         |
| »» answerRate       | body     | number(float) | Yes      | Call answer rate          | Rounded to 2 decimal places, calculated as totalAnswerCall/totalCall |

#### Enumerated Values

| Attribute      | Value |                        |
|---|---|---|
| » callbackType | 1     | Task callback          |
| » callbackType | 2     | Order callback         |
| » callbackType | 3     | Call callback          |
| taskStatus     | 1     | Task pending           |
| taskStatus     | 2     | Task in progress       |
| taskStatus     | 3     | Task completed         |
| taskStatus     | 4     | Task finished (failed) |
| taskStatus     | 5     | Task paused            |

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

| Status Code | Status Code Meaning                                     | Description | Data Model |
|---|---|---|---|
| 200         | [OK](https://tools.ietf.org/html/rfc7231#section-6.3.1) | Success     | Inline     |

### Response Data Structure

Status Code **200**

| Name         | Type    | Required | Constraints | Chinese Name     | Description                                                  |
|---|---|---|---|---|---|
| » retCode    | integer | true     | none        | Response code    | 0 for success, others for failure                            |
| » retMsg     | string  | true     | none        | Response message | none                                                         |
| » responseID | string  | true     | none        | Response ID      | Random unique ID used for request tracking, needed to provide the responseID for troubleshooting |
