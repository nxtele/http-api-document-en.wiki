# One-Click Login

Get an authorized login URL through the API.

- URL: `https://api2.nxcloud.com/api/ota/init`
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
| action    | String | Yes      | init                             | Fixed OTA operation: `init`.                                                                                           |
| sign      | String | Yes      | 6e9506557d1f289501d333ee2c365826 | Request signature; see the [signature algorithm](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics). |

### JSON Body

| Parameter | Type   | Required | Example         | Description               |
| :-------- | :----- | :------- | :-------------- | :------------------------ |
| appkey    | String | Yes      | pem28kje        | Application appkey.       |
| phone     | String | Yes      | 86158xxxx1795   | Phone number.             |
| userIp    | String | Yes      | xxx.xxx.xxx.xxx | Mobile device IP address. |

## Request Example

```json
{
  "appkey": "pem28kje",
  "phone": "86158xxxx1795",
  "userIp": "xxx.xxx.xxx.xxx"
}
```

## Response Parameters

| Parameter | Type       | Description         |
| :-------- | :--------- | :------------------ |
| code      | Integer    | Result code.        |
| data      | JsonObject | Request result.     |
| msg       | String     | Result description. |

On success, `data` contains:

| Parameter | Type   | Description                |
| :-------- | :----- | :------------------------- |
| requestId | String | Request ID.                |
| url       | String | Identity verification URL. |

## Response Examples

### Success

```json
{
  "code": 0,
  "msg": "Request successful",
  "data": {
    "requestId": "989d535f78338411f7de07c028ddee4b",
    "url": "https://api.xxxxx.com/auth?response_type=code&client_id=xxx"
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

| Code      | Message                                         | Resolution                                         |
| :-------- | :---------------------------------------------- | :------------------------------------------------- |
| 0         | Request successful                              | —                                                  |
| 99        | System error                                    | Contact technical support.                         |
| 1000~100X | Authentication error                            | See API authentication.                            |
| 9901      | Parameter error or empty                        | Check for missing required parameters.             |
| 9906      | App does not exist or is unavailable            | Check whether the app was created or disabled.     |
| 9907      | App does not have corresponding country pricing | Contact your account representative about pricing. |
| 9908      | Insufficient account balance                    | Check your balance.                                |
| 2204      | Request failed                                  | Contact technical support.                         |
| 2206      | Exceeded rate limit                             | Try again later.                                   |
