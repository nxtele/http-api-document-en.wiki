# Identity Verification Result

Get the identity verification result through the API.

- URL: `https://api2.nxcloud.com/api/ota/verify`
- Method: `POST`
- Content-Type: `application/json`
- Authentication required: Yes

## Authentication

See the [API interface contract](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics).

## Request Parameters

### Headers

| Parameter | Type   | Required | Example                          | Description                                                                                                            |
| :-------- | :----- | :------- | :------------------------------- | :--------------------------------------------------------------------------------------------------------------------- |
| accessKey | String | Yes      | fme2na3kdi3ki                    | User identity.                                                                                                         |
| ts        | String | Yes      | 1655710885431                    | Timestamp in milliseconds; the server allows a maximum clock difference of 60 seconds.                                 |
| bizType   | String | Yes      | 6                                | Fixed OTA business type: `6`.                                                                                          |
| action    | String | Yes      | verify                           | Fixed OTA operation: `verify`.                                                                                         |
| sign      | String | Yes      | 6e9506557d1f289501d333ee2c365826 | Request signature; see the [signature algorithm](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics). |

### JSON Body

| Parameter | Type   | Required | Example                          | Description                                          |
| :-------- | :----- | :------- | :------------------------------- | :--------------------------------------------------- |
| appkey    | String | Yes      | pem28kje                         | Application appkey.                                  |
| requestId | String | Yes      | 989d535f78338411f7de07c028ddee4b | `requestId` returned by the one-click login request. |

## Request Example

```json
{
  "appkey": "pem28kje",
  "requestId": "989d535f78338411f7de07c028ddee4b"
}
```

## Response Parameters

| Parameter | Type       | Description         |
| :-------- | :--------- | :------------------ |
| code      | Integer    | Result code.        |
| data      | JsonObject | Request result.     |
| msg       | String     | Result description. |

On success, `data` contains:

| Parameter | Type   | Description                                                                     |
| :-------- | :----- | :------------------------------------------------------------------------------ |
| requestId | String | Request ID.                                                                     |
| status    | String | Verification result: `SUCCESS`, `PENDING`, `MISMATCH`, `FAILURE`, or `UNKNOWN`. |

## Response Examples

### Success

```json
{
  "code": 0,
  "msg": "Request successful",
  "data": {
    "requestId": "989d535f78338411f7de07c028ddee4b",
    "status": "SUCCESS"
  }
}
```

### Failure

```json
{
  "code": 88,
  "msg": "Request failed",
  "data": null
}
```

## Response Codes

| Code      | Message                              | Resolution                                     |
| :-------- | :----------------------------------- | :--------------------------------------------- |
| 0         | Request successful                   | —                                              |
| 99        | System error                         | Contact technical support.                     |
| 1000~100X | Authentication error                 | See API authentication.                        |
| 9901      | Parameter error or empty             | Check for missing required parameters.         |
| 9906      | App does not exist or is unavailable | Check whether the app was created or disabled. |
| 2204      | Request failed                       | Contact technical support.                     |
| 2206      | Exceeded rate limit                  | Try again later.                               |
