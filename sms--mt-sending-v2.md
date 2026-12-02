# SMS outbound sending_V2

Downstream SMS interface

- URL: `https://api2.nxcloud.com/api/sms/mtsend_v2`
- Method: `POST`
- Content-Type: `application/json`
- Requires authentication: Yes

## Authentication Mechanism

Please refer to the following link for authentication rules: [API Protocol](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics)

## Request Parameters

### Header Parameters:

| Parameter Name | Type   | Required | Example                          | Description                                                                                                               |
| -------------- | ------ | -------- | -------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| accessKey      | String | Yes      | fme2na3kdi3ki                    | User identity identifier                                                                                                  |
| ts             | String | Yes      | 1655710885431                    | Current timestamp of the request (in milliseconds). The maximum allowed time difference is 60 seconds on the server side. |
| bizType        | String | Yes      | 2                                | Business type, with a fixed value of "3"                                                                                  |
| action         | String | Yes      | login                            | Business operation, take the fixed value "mtsend"                                                                         |
| sign           | String | Yes      | 6e9506557d1f289501d333ee2c365826 | API input parameter signature, [signature algorithm](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics) |

### body parameters

| Parameter     | Type   | Required | Description                                                                                                                                                                                                                                                                                                  |
| :------------ | :----- | :------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| appKey        | string | Yes      | SMS application appkey                                                                                                                                                                                                                                                                                       |
| phone         | string | Yes      | The called number (country code + mobile phone number, for example: 8615088888888}, which can be multiple and separated by commas (,). If the SMS application is a verification code channel, it is not allowed to submit more than 5 numbers at a time.                                                     |
| content       | string | Yes      | The content of the text message. The content can be up to 1,000 characters in length.                                                                                                                                                                                                                        |
| sourceAddress | string | No       | sourceaddress (must be 1-20 digits or English letters)                                                                                                                                                                                                                                                       |
| sysMessageId  | string | No       | The user-defined messageid, which is between 10 and 50 characters in length and of the type [0-9a-zA-Z-] (this field does not take effect if there are more than one mobile phone number).                                                                                                                   |
| shortLink     | string | No       | Short chain, the data comes from the short chain list; If you assign a value here, the text message content must contain #1# to work, please note                                                                                                                                                            |
| linkVerbose   | string | No       | This parameter specifies whether to collect user click behaviors. If you select collect user click behaviors, you can view the number information of the short link in the console. Parameter: 1: Collect; 0: do not collect. The default value is collection.                                               |
| drUrl         | string | No       | dr push address (if dr push address is also configured on the SMS application, priority is given to pushing dr to the address configured on this interface) ;(if there is more than one mobile phone number, this field does not take effect, please contact noc and set it to the specific SMS application) |
| ext           | string | No       | The pass-through field, which is a custom information and is returned as it is in the receipt. Only http requests are supported. This field does not take effect if there are more than one mobile phone number.                                                                                             |

**Request Example**

```shell
curl --location --request POST 'http://api2.nxcloud.com/api/sms/mtsend_v2' \
--header 'accessKey: asdfsdf' \
--header 'bizType: 3' \
--header 'action: mtsend' \
--header 'ts: 1683277109072' \
--header 'sign: 324324324234324' \
--header 'Content-Type: application/json' \
--data-raw '{
    "appKey": "appKey",
    "phone": "18651883168",
    "content": "content"
}'
```

## Response Parameters

| Parameter Name | Type   | Description                        |
| -------------- | ------ | ---------------------------------- |
| code           | String | Result code                        |
| messageid      | String | The SMS ID returned by the system. |
| result         | String | Request result description         |

## Response Example

### Successful Example

```json
{ "result": "Request Successfully", "code": "0", "messageid": "333444555666" }
```

### Failed Example

```json
{
  "result": "Application isn't available or key is wrong",
  "code": "1",
  "messageid": ""
}
```

## Response Code Explanation

| Code      | Description                                                                                                                                          |
| --------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| 0         | The request is successful.                                                                                                                           |
| 1000~10XX | The result code. For more information, see [Response Code description](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics#cjcwm)    |
| 1         | The application is unavailable or the key is incorrect.                                                                                              |
| 2         | The parameter is incorrect or empty.                                                                                                                 |
| 3         | The balance isn't enough                                                                                                                             |
| 4         | The content is empty or contains invalid keywords.                                                                                                   |
| 5         | The content is too long.                                                                                                                             |
| 6         | Wrong Number                                                                                                                                         |
| 8         | sourceaddress/sender must be 1-20 digits or English letters.                                                                                         |
| 9         | Invalid IP address                                                                                                                                   |
| 27        | The frequency limit is enabled and the maximum number allowed to be sent within one hour (5 messages per hour) for the same number has been reached. |
| 28        | TPS throttling is enabled, and the current traffic has reached the configured TPS flow rate limit.                                                   |
| 88        | Request failed                                                                                                                                       |
| 99        | System error                                                                                                                                         |
| 102       | The current account or the agent account has been disabled.                                                                                          |
| 104       | The application of the verification code channel cannot submit more than 5 numbers at a time.                                                        |
