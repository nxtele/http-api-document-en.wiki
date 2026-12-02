# Submit Number Check

## Brief instruction

- Number detection submission interface

## Request URL

`http://api2.nxcloud.com/api/number/check`

## Request Method

- Method: POST
- Content-Type: application/json

**Authentication Mechanism**

For authentication rules, please refer to: [API Interface Call Agreement](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics)

![image](/images/number-check-submit.png)

## Request Header

| Parameter Name | Parameter Type | Required? | Example                          | Description                                                                                                                              |
| :------------- | -------------- | --------- | -------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| accessKey      | String         | Yes       | fme2na3kdi3ki                    | User Identity                                                                                                                            |
| ts             | String         | Yes       | 1655710885431                    | The timestamp of the current request (in milliseconds). The Niuxin server allows a maximum time error of 60 seconds for client requests. |
| bizType        | String         | Yes       | 1                                | [Business Type] Fixed value used to identify number detection                                                                            |
| action         | String         | Yes       | numbercheck                      | Fixed value used to identify number detection                                                                                            |
| sign           | String         | Yes       | 6e9506557d1f289501d333ee2c365826 | API input parameter signature, [signature algorithm](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics)                |

## Request Body

| Parameter  | Required | Type    | Description                                                                                                                                                                                                                                                          |
| :--------- | :------- | :------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| phone      | Yes      | string  | The number requested for verification **must include the country code**, for example: 852xxxxxxxxx, 8527xxxxxxx [Multiple numbers should be separated by commas; numbers from different countries can be verified in the same batch]                                 |
| batchNo    | No       | string  | Batch number Identifies different numbers in the same batch of tests. If not provided, a 12-digit random code will be generated automatically, with a maximum length of 64 digits.                                                                                   |
| checkLevel | No       | integer | Test type If left blank, the default is the Basic version; 1: Basic version; 4: Call version; 5: HLR version                                                                                                                                                         |
| drUrl      | No       | string  | Callback address for test results If left blank, the callback address configured for the application corresponding to the appkey will be used by default. If the application has not configured a callback address either, the test results will not be called back. |
| appkey     | Yes      | string  | Application AppKey                                                                                                                                                                                                                                                   |

#### Request example

```json
{
  "phone": "234800001xxxxx",
  "batchNo": "700265316182",
  "checkLevel": 1,
  "drUrl": "http://my.callback.url/test",
  "appkey": "a1b2c3d4"
}
```

**Returned successfully. No error number.**

```json
{
  "code": 0,
  "message": "Success",
  "data": {
    "requestId": "309b8fb7ce694391a17aa35f5b512209",
    "batchNo": "101813108534",
    "failNumber": []
  },
  "traceId": "e8e81d8209164cde9ca509a5c3f241f1"
}
```

**Successful return with error number**

```json
{
  "code": 0,
  "message": "Success",
  "data": {
    "requestId": "dc99712066bd483b84b3641c787dab33",
    "batchNo": "100999527241",
    "failNumber": [
      {
        "number": "999***6789",
        "code": 209
      }
    ]
  },
  "traceId": "186c82b63eb449bb9d07866c042e88dd"
}
```

**Description of Return Parameters**

| Parameter | Type    | Description                    |
| :-------- | :------ | ------------------------------ |
| data      | object  | Request Result                 |
| message   | string  | Explanation of Request Results |
| code      | integer | Result Code                    |

**data**

| Parameter  | Type   | Description                                                                                     |
| :--------- | :----- | ----------------------------------------------------------------------------------------------- |
| requestId  | string | The business ID uniquely identifies this test task and must not exceed 64 characters in length. |
| batchNo    | string | Batch number entered by the user or automatically generated by the system                       |
| failNumber | array  | Error number and its corresponding error code                                                   |

**failNumber**

| Parameter | Type    | Description                       |
| :-------- | :------ | --------------------------------- |
| number    | string  | Error Number                      |
| code      | integer | Error code for the invalid number |

requestId= uuid or requestId= uuid-6-digit incremental code<br>
Relationship between the request `requestId` and callback `requestId`:<br>
If a batch contains only one number, the request and callback return the same `requestId`.<br>
If a batch contains multiple numbers, the request returns `uuid` and each callback returns `uuid` plus a hyphen and a six-digit increasing suffix.<br>

**Failed response**

```json
{
  "code": 203,
  "message": "Appkey not available or incorrect"
}
```

#### Error codes

| code | message                                    |
| :--- | ------------------------------------------ |
| 0    | Success                                    |
| 201  | Appkey missed                              |
| 202  | Phone missed                               |
| 203  | Appkey not available or incorrect          |
| 204  | CheckLevel illegal                         |
| 205  | DrUrl length beyond the limit 255          |
| 206  | BatchNo length beyond the limit 64         |
| 207  | Phone count beyond the limit 5000          |
| 208  | Destination not enabled on your rate plan. |
| 209  | Phone number is invalid                    |
| 210  | Phone number repeat                        |
| -1   | Failure                                    |

### Callback (Webhook)

After a successful request, NXCloud queues the detection and asynchronously pushes results to the callback URL. Set this URL in the submit API or configure it on the platform.
For the callback protocol, see:

- [Number detection callback](https://github.com/nxtele/http-api-document-en/wiki/number-detection--Number-Check-API-callback)
