# Super API Message Callback

Super API pushes channel events to the supplied webhook URL.

## Message Receipt

After a Super API message is sent, its status is pushed to the webhook.

- URL: `dr_webhook`
- Method: `POST`
- Content-Type: `application/json`

### Callback Body

| Parameter | Type   | Description                                     |
| :-------- | :----- | :---------------------------------------------- |
| requestId | String | Message send request ID.                        |
| phone     | String | Phone number with country code.                 |
| channel   | String | Channel (`SMS` or `VIBER`).                     |
| code      | Number | Status code; see [Status Codes](#status-codes). |
| message   | String | Status message.                                 |
| sendTime  | String | Send time.                                      |
| cost      | Object | Cost information.                               |

Fields in `cost`:

| Parameter     | Type   | Description                     |
| :------------ | :----- | :------------------------------ |
| currency      | String | Currency.                       |
| localPrice    | Number | Price in local currency (CNY).  |
| originalPrice | Number | Price in the original currency. |

### Callback Example

```json
{
  "requestId": "62e6c4a55c79435aa2228ca0bd6b2671",
  "phone": "86186XX10196",
  "channel": "VIBER",
  "code": 14004,
  "message": "Viber message has delivered",
  "sendTime": "2023-10-25 10:00:09",
  "cost": {
    "currency": "CNY",
    "localPrice": 28.7172,
    "originalPrice": 28.7172
  }
}
```

## Status Codes

| Code  | Message                 | Meaning                |
| :---- | :---------------------- | :--------------------- |
| 14003 | Send error              | Sending failed.        |
| 14004 | Message has delivered   | Message delivered.     |
| 14005 | Message has undelivered | Message not delivered. |
| 14006 | Message has expired     | Message expired.       |
