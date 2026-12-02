# SMS MT Sending API V1

Send outbound SMS messages.

- URL: `https://api.nxcloud.com/v1/sms/mt`
- Method: `POST`
- Content-Type: `application/json`
- Authentication required: Yes

## Authentication

See the [API calling conventions](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics) for authentication rules.

## Request parameters

### Headers

| Parameter   | Type   | Required | Example         | Description                                                                                                            |
| ----------- | ------ | -------- | --------------- | ---------------------------------------------------------------------------------------------------------------------- |
| `accessKey` | String | Yes      | `fmexxx3ki`     | User identity key.                                                                                                     |
| `ts`        | String | Yes      | `1655710885431` | Current timestamp in milliseconds. The server accepts at most 60 seconds of clock difference.                          |
| `bizType`   | String | Yes      | `3`             | Business type; fixed value `3`.                                                                                        |
| `action`    | String | Yes      | `mtsend`        | Action; fixed value `mtsend`.                                                                                          |
| `sign`      | String | Yes      | `6e95xxx826`    | Request signature; see the [signature algorithm](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics). |

### Body

| Parameter       | Type   | Required | Description                                                                                                                                                                                                          |
| --------------- | ------ | -------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `appKey`        | String | Yes      | SMS application appkey.                                                                                                                                                                                              |
| `phone`         | String | Yes      | Destination number (country code + mobile number, for example `8615088888888`). Separate multiple numbers with commas. Verification-code applications cannot submit more than five numbers at once.                  |
| `content`       | String | Yes      | SMS content, up to 1,000 characters.                                                                                                                                                                                 |
| `sourceAddress` | String | No       | Source address, consisting of 1–20 letters or digits.                                                                                                                                                                |
| `sysMessageId`  | String | No       | Custom message ID of 10–50 characters, using `0-9`, `a-z`, `A-Z`, and `-`. Has no effect when sending to multiple numbers.                                                                                           |
| `shortLink`     | String | No       | Short link from the short-link list. The SMS content must include `#1#` for this value to take effect.                                                                                                               |
| `linkVerbose`   | String | No       | Collect recipient clicks on the short link. `1`: collect; `0`: do not collect. Default: collect. Clicked numbers can be viewed in the console.                                                                       |
| `drUrl`         | String | No       | Delivery-report push URL. This URL takes precedence over the one configured on the SMS application. For multiple destination numbers, this field has no effect; contact NOC to configure the URL on the application. |
| `ext`           | String | No       | Custom passthrough data returned unchanged in the receipt. Supported only for HTTP requests. Has no effect when sending to multiple numbers.                                                                         |

## Request example

```shell
curl --location --request POST 'http://api2.nxcloud.com/api/sms/mt' \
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

## Response parameters

| Parameter | Type       | Description      |
| --------- | ---------- | ---------------- |
| `code`    | string     | Error code.      |
| `message` | string     | Request message. |
| `data`    | JsonObject | Returned data.   |

`data` contains `messageid` (String), the system-generated message ID, for example `7db05a1c246b4954b8cca9aeed6792e6`.

## Response examples

Success:

```json
{
  "code": 0,
  "message": "Success",
  "data": {
    "messageid": "7db05a1c246b4954b8cca9aeed6792e6"
  }
}
```

Failure:

```json
{
  "code": 13002,
  "message": "Unavailable app or incorrect key"
}
```

<a name="xymsm"></a>

## Response codes

| Code        | Description                                                                                                             |
| ----------- | ----------------------------------------------------------------------------------------------------------------------- |
| `0`         | Success.                                                                                                                |
| `-1`        | Failure.                                                                                                                |
| `1000~10XX` | See [common API authentication error codes](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics#cjcwm). |
| `1100`      | Customer does not exist or its status is unavailable.                                                                   |
| `1102`      | Insufficient balance.                                                                                                   |
| `9000`      | Request parameter error.                                                                                                |
| `13001`     | Content exceeds 1,000 characters.                                                                                       |
| `13002`     | Application unavailable or key incorrect.                                                                               |
| `13003`     | IP address is not in the whitelist.                                                                                     |
| `13005`     | Incorrect phone number format.                                                                                          |
| `13006`     | Incorrect source address; use 1–20 letters or digits.                                                                   |
| `13007`     | Rate limit exceeded (five messages per hour).                                                                           |
| `13008`     | TPS limit exceeded.                                                                                                     |
| `13009`     | Content is empty or contains prohibited keywords.                                                                       |
| `13010`     | Too many numbers for the verification channel.                                                                          |
