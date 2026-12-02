# Query Customer Balance

Query a customer's balance through the API.

- URL: `https://api.nxcloud.com/v1/customer/getBalance`
- Method: `POST`
- Content-Type: `application/json`
- Authentication required: Yes

## Authentication

See the [API interface contract](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics) for authentication rules.

## Request Parameters

### Headers

| Parameter | Type   | Required | Example                          | Description                                                                                                                      |
| :-------- | :----- | :------- | :------------------------------- | :------------------------------------------------------------------------------------------------------------------------------- |
| accessKey | String | Yes      | fme2na3kdi3ki                    | User identity.                                                                                                                   |
| ts        | String | Yes      | 1655710885431                    | Request timestamp in milliseconds. NXCLOUD allows a maximum clock difference of 60 seconds.                                      |
| bizType   | String | Yes      | 3                                | Business type; use the fixed value `3`.                                                                                          |
| action    | String | Yes      | getBalance                       | Business operation; use the fixed value `getBalance`.                                                                            |
| sign      | String | Yes      | 6e9506557d1f289501d333ee2c365826 | Request parameter signature. See the [signature algorithm](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics). |

### Body

```json
{}
```

## Response Parameters

| Parameter | Type    | Description                |
| :-------- | :------ | :------------------------- |
| code      | Integer | Result code.               |
| data      | Object  | Request result.            |
| message   | String  | Description of the result. |

Fields in `data`:

| Parameter | Type   | Description                              |
| :-------- | :----- | :--------------------------------------- |
| currency  | String | Customer's currency.                     |
| amount    | String | Balance in the customer's currency.      |
| credit    | String | Credit limit in the customer's currency. |

## Response Examples

### Success

```json
{
  "code": 0,
  "message": "Success",
  "data": {
    "currency": "CNY",
    "amount": "111694.16",
    "credit": "500.00"
  },
  "traceId": "ddef279c5462422ebda6047357fec249"
}
```

### Authentication Failure

```json
{
  "code": 1003,
  "message": "Authentication failed (invalid signature)"
}
```

## Response Codes

| Code      | Message                                           | Resolution                                                         |
| :-------- | :------------------------------------------------ | :----------------------------------------------------------------- |
| 0         | Success                                           | —                                                                  |
| -1        | Failure                                           | Contact technical support to investigate.                          |
| 1000~100X | Authentication failed                             | See the API authentication section.                                |
| 1100      | Customer does not exist / Status is unavailable   | Contact your account representative to resolve the account status. |
| 1102      | Insufficient balance                              | Contact your account representative to add funds.                  |
| 9000      | Request parameter error                           | Check for missing required parameters.                             |
| 9001      | System business error                             | Contact technical support to investigate.                          |
| 9018      | Get balance error                                 | Contact technical support to investigate.                          |
| 211       | Request frequency limited to once every 3 seconds | Rate limit exceeded; at most three requests per second.            |
