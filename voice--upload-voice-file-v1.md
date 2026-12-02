# Upload Voice File

Upload a voice file.

- URL: `https://api.nxcloud.com/v1/voice/uploadFile`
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
| bizType   | String | Yes      | 8             | Business type. The Chinese description says the fixed value is `7`, while its example is `8`.                          |
| action    | String | Yes      | upload        | Fixed operation: `upload`.                                                                                             |
| sign      | String | Yes      | 6e95xxx826    | Request signature; see the [signature algorithm](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics). |

### Form Data

| Parameter | Type   | Required | Description               |
| :-------- | :----- | :------- | :------------------------ |
| appkey    | String | Yes      | Voice application appkey. |
| file      | File   | Yes      | Voice file.               |

## Request Example

![Upload request example](/images/282677424-1aa6e4b1-6036-48ea-bffa-24a10cd27883.png)

## Response Parameters

| Parameter | Type   | Description                                         |
| :-------- | :----- | :-------------------------------------------------- |
| code      | String | Result code; see [Response Codes](#response-codes). |
| message   | String | Response message.                                   |
| data      | String | Uploaded file URL.                                  |
| traceId   | String | Trace ID.                                           |

## Response Examples

### Success

```json
{
  "code": 0,
  "message": "Success",
  "data": "https://nxcloudhk.oss-cn-hongkong.aliyuncs.com/voice_group/1699931848093.m4a",
  "traceId": "1e7532bc7fb642ac9c8feb1156999f47"
}
```

### Failure

```json
{
  "code": 9003,
  "message": "Customer APP does not exist / Status is unavailable",
  "traceId": "246f112ef3104466b82772f131b26724"
}
```

## Response Codes

| Code      | Description                                                                                                        |
| :-------- | :----------------------------------------------------------------------------------------------------------------- |
| 0         | Request successful.                                                                                                |
| 1000~10XX | See [common API authentication errors](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics#cjcwm). |
| 9000      | Request parameter error.                                                                                           |
| 9003      | Customer APP does not exist / Status is unavailable.                                                               |
| 15001     | File exceeds 2 MB.                                                                                                 |
| 15002     | File upload failed.                                                                                                |
