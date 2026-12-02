# Query OA Quality

Check Zalo OA Quality through the API.

- URL: `https://api.nxcloud.com/v1/zalo/oaQuality`
- Method: `POST`
- Content-Type: `application/json`
- Authentication required: Yes

## Authentication

See the [API interface contract](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics).

## Request Parameters

### Headers

| Parameter | Type   | Required | Example                          | Description                                                                                                                      |
| :-------- | :----- | :------- | :------------------------------- | :------------------------------------------------------------------------------------------------------------------------------- |
| accessKey | String | Yes      | fme2na3kdi3ki                    | User identity.                                                                                                                   |
| ts        | String | Yes      | 1655710885431                    | Request timestamp in milliseconds. The server permits a maximum clock difference of 60 seconds.                                  |
| bizType   | String | Yes      | 9                                | Zalo business type; fixed value `9`.                                                                                             |
| action    | String | Yes      | mt                               | Zalo operation; fixed value `mt`.                                                                                                |
| sign      | String | Yes      | 6e9506557d1f289501d333ee2c365826 | Request parameter signature; see the [signature algorithm](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics). |

### Body

| Parameter | Type   | Required | Example  | Description         |
| :-------- | :----- | :------- | :------- | :------------------ |
| appkey    | String | Yes      | pem28kje | Application appkey. |

## Request Example

JSON body:

```json
{
  "appkey": "O5XEr10d"
}
```

## Response Examples

### Success

```json
{
  "code": 0,
  "message": "Success",
  "data": {
    "oa7dayQuality": "HIGH",
    "oaCurrentQuality": "HIGH"
  }
}
```

### Failure

```json
{
  "code": -1,
  "message": "Failure",
  "traceId": "77f8709b545f4fee93fd7f098be9df04"
}
```

## Response Codes

| Code  | Message                                             | Resolution                                                                       |
| :---- | :-------------------------------------------------- | :------------------------------------------------------------------------------- |
| 0     | Success                                             | —                                                                                |
| -1    | Failure                                             | Contact technical support.                                                       |
| 9003  | Customer APP does not exist / Status is unavailable | Contact your account representative about the cloud platform application status. |
| 9005  | Missing customer APP routes                         | The provider application does not exist.                                         |
| 9010  | Rate limit exceeded                                 | The rate limit was exceeded.                                                     |
| 17013 | Zalo get oa quality error({0})                      | Failed to obtain OA Quality.                                                     |
