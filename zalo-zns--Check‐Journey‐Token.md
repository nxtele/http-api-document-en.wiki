# Verify Journey Token

Verify Zalo Journey Token via API

- URL：`https://api.nxcloud.com/v1/zalo/checkJourneyToken`
- Method：`POST`
- Content-Type：`application/json`
- Authentication required：`Yes`

## Authentication Mechanism

Please refer to the authentication rules at the specified address：[[The API interface invocation conventions]](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics)

### Parameters Header：

| **Parameter** | **Datatype** | **Mandatory** | **Example Value**                | **Description**                                                                                                                                  |
| ------------- | ------------ | ------------- | -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| accessKey     | String       | yes           | fme2na3kdi3ki                    | User identity identifier                                                                                                                         |
| ts            | String       | yes           | 1655710885431                    | The current timestamp of the request (units: milliseconds). The NXCLOUD server allows a maximum time deviation of 60 seconds for client requests |
| bizType       | String       | yes           | 9                                | The Zalo business type, set to a fixed value“9”                                                                                                  |
| action        | String       | yes           | mt                               | Send Zalo ZNS request，set to a fixed value“mt”                                                                                                  |
| sign          | String       | yes           | 6e9506557d1f289501d333ee2c365826 | The API input parameter signature，[Signature algorithm](API%20auth%20basics.pdf)                                                                |

### Receipt Parameters

- body parameters:

| Parameter    | Datatype | Mandatory | Example Value         | Description        |
| ------------ | -------- | --------- | --------------------- | ------------------ |
| appkey       | String   | yes       | pem28kje              | Application appkey |
| journeyToken | String   | yes       | HmXFqeO5jM1Mw96Xu.... | Journey Token      |

### Receipt Examples

```json
{
  "appkey": "O5XEr10d",
  "journeyToken": "HmXFqeO5jM1Mw96XuhlVwR1uQQQAxvu8faW8LtTFhXaHuDrywWweA9Zt5bmFCy0JZOMG_2uo3ZWdRDS1rBeJ7NnOZgiLtw78NzDehSkeEyWJCETRMvHCF-8PVSI16UjNuEMVkAkP21p-xCcMcba7l74cJuouUgZlyW1sMIx1Dm6yu6aKswXaeG3zSCb5mYwJb-AZvxsFd8U1BJhmNQYKPe78TyRz5NphTrX-bI8wF5bOpYDxv4DmkcDDgABP6n6E"
}
```

## Example Respond

### Successful Example

```json
{
  "code": 0,
  "message": "Success",
  "data": {
    "createdAt": "1719xxxx69012",
    "expiredAt": "1720xxxx69012",
    "appId": "33101xxxxxx45180048",
    "tokenType": "token_logistics_7",
    "oaId": "352403xxxxxx1237819"
  }
}
```

### Failure Example

```json
{
  "code": -1,
  "message": "Failure",
  "traceId": "77f8709b545f4fee93fd7f098be9df04"
}
```

<a name="xymsm"></a>

## Status code description

| Code  | Message                                             | Description                                                                                                                 |
| ----- | --------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| 0     | Success                                             |
| -1    | Failure                                             | Please contact technical personnel to troubleshoot the issue.                                                               |
| 9003  | Customer APP does not exist / Status is unavailable | Application status is abnormal, contact business personnel to handle cloud platform application creation/disablement issues |
| 9005  | Missing customer APP routes                         | Supplier application does not exist                                                                                         |
| 9010  | Rate limit exceeded                                 | Rate limit exceeded                                                                                                         |
| 17008 | Zalo get journey token error({0})                   | Token verification exception                                                                                                |
