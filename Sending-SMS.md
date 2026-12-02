# Send Outbound SMS

Send an outbound SMS message.

- URL: `https://api.nxcloud.com/v1/sms/mt`
- Method: `POST`
- Content-Type: `application/json`
- Authentication required: Yes

## Authentication

See the [API interface contract](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics).

## Request Parameters

### Headers

| Parameter | Type   | Required | Example       | Description                                                                                                            |
| :-------- | :----- | :------- | :------------ | :--------------------------------------------------------------------------------------------------------------------- |
| accessKey | String | Yes      | fmexxx3ki     | User identity.                                                                                                         |
| ts        | String | Yes      | 1655710885431 | Timestamp in milliseconds; the server allows a maximum clock difference of 60 seconds.                                 |
| bizType   | String | Yes      | 3             | Fixed business type: `3`.                                                                                              |
| action    | String | Yes      | mtsend        | Fixed operation: `mtsend`.                                                                                             |
| sign      | String | Yes      | 6e95xxx826    | Request signature; see the [signature algorithm](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics). |

### JSON Body

| Parameter     | Type   | Required | Description                                                                                                                                                                                         |
| :------------ | :----- | :------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| appKey        | String | Yes      | SMS application appkey.                                                                                                                                                                             |
| phone         | String | Yes      | Recipient number including country code, for example `8615088888888`. Multiple numbers can be separated by commas. A verification-channel application cannot submit more than five numbers at once. |
| content       | String | Yes      | Message content, up to 1,000 characters.                                                                                                                                                            |
| sourceAddress | String | No       | Sender address of 1 to 20 letters or digits.                                                                                                                                                        |
| sysMessageId  | String | No       | Custom message ID, 10 to 50 characters from `[0-9a-zA-Z-]`. Ignored when sending to multiple numbers.                                                                                               |
| shortLink     | String | No       | Short link from the short link list. The message must contain `#1#` for this to take effect.                                                                                                        |
| linkVerbose   | String | No       | Collect click behavior so clicked phone numbers can be viewed in the console. `1`: collect; `0`: do not collect. Defaults to collecting.                                                            |
| drUrl         | String | No       | Delivery receipt callback URL. Overrides the URL configured on the SMS application. Ignored for multiple recipients; contact NOC to configure the application URL instead.                          |
| ext           | String | No       | Custom pass-through value returned unchanged in receipts. Supported only for HTTP requests; ignored for multiple recipients.                                                                        |

## Request Example

```shell
curl --location --request POST 'http://api2.nxcloud.com/v1/sms/mt' \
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

| Parameter | Type       | Description           |
| :-------- | :--------- | :-------------------- |
| code      | string     | Error code.           |
| message   | string     | Request message.      |
| data      | JsonObject | System response data. |

The `data` object contains:

| Parameter | Type   | Example                          | Description                        |
| :-------- | :----- | :------------------------------- | :--------------------------------- |
| messageid | String | 7db05a1c246b4954b8cca9aeed6792e6 | Message ID returned by the system. |

## Response Examples

### Success

```json
{
  "code": 0,
  "message": "Success",
  "data": {
    "messageid": "7db05a1c246b4954b8cca9aeed6792e6"
  }
}
```

### Failure

```json
{
  "code": 13002,
  "message": "Unavailable app or incorrect key"
}
```

## Response Codes

| Code      | Description                                                                                                        |
| :-------- | :----------------------------------------------------------------------------------------------------------------- |
| 0         | Success.                                                                                                           |
| -1        | Failure.                                                                                                           |
| 1000~10XX | See [common API authentication errors](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics#cjcwm). |
| 1100      | Customer does not exist / Status is unavailable.                                                                   |
| 1102      | Insufficient balance.                                                                                              |
| 9000      | Request parameter error.                                                                                           |
| 13001     | Exceeded content length limit (1,000 characters).                                                                  |
| 13002     | Unavailable app or incorrect key.                                                                                  |
| 13003     | IP not in whitelist.                                                                                               |
| 13005     | Incorrect phone number format.                                                                                     |
| 13006     | Incorrect source address; use 1 to 20 letters or digits.                                                           |
| 13007     | Rate limit exceeded (5 messages per hour).                                                                         |
| 13008     | TPS limit exceeded.                                                                                                |
| 13009     | Empty content or illegal keywords.                                                                                 |
| 13010     | Maximum number count for verification channel exceeded.                                                            |
