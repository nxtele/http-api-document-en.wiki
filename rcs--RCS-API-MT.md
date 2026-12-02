# RCS outbound sending

Initiate RCS message delivery through the API.

- URL: `https://api.nxcloud.com/v1/rcs/mt`
- Method: `POST`
- Content-Type: `application/json`
- Authentication required: `Yes`

## Authentication

For authentication rules, see [API Call Conventions](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics).

## Request Parameters

### Header Parameters

| **Parameter** | **Type** | **Required** | **Example**                      | **Description**                                                                                                                       |
| ------------- | -------- | ------------ | -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| accessKey     | String   | Yes          | fme2na3kdi3ki                    | User identity identifier                                                                                                              |
| ts            | String   | Yes          | 1655710885431                    | Current request timestamp in milliseconds. The maximum permitted time difference between the client and NXCloud server is 60 seconds. |
| bizType       | String   | Yes          | 11                               | RCS business type. The fixed value is `11`.                                                                                           |
| action        | String   | Yes          | send                             | RCS business operation. The fixed value is `send`.                                                                                    |
| sign          | String   | Yes          | 6e9506557d1f289501d333ee2c365826 | API request parameter signature. See the [signature algorithm](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics).  |

### Body Parameters

| Field        | Type                         | Required | Description                                                                                                                     |
| ------------ | ---------------------------- | -------- | ------------------------------------------------------------------------------------------------------------------------------- |
| appkey       | String                       | Yes      | Customer application identifier                                                                                                 |
| agentCode    | String                       | Yes      | RCS Agent code                                                                                                                  |
| phone        | String                       | Yes      | Recipient phone number                                                                                                          |
| functionType | String                       | Yes      | Message type: `text` for text, `file` for a file, `card` for a single card, or `carousel` for a card carousel                   |
| webhook      | String                       | No       | Callback URL specified for this message. If omitted, the application's default webhook is used. Maximum length: 256 characters. |
| text         | [Text](#text-object)         | No       | Required when `functionType=text`. See the [request example](#text-message-example).                                            |
| file         | [File](#file-object)         | No       | Required when `functionType=file`. See the [request example](#file-message-example).                                            |
| card         | [Card](#card-object)         | No       | Required when `functionType=card`. See the [request example](#card-message-example).                                            |
| carousel     | [Carousel](#carousel-object) | No       | Required when `functionType=carousel`. See the [request example](#carousel-message-example).                                    |

#### Message Body Objects

##### Text Object

| Field       | Type                                    | Required | Description                                     |
| ----------- | --------------------------------------- | -------- | ----------------------------------------------- |
| content     | String                                  | Yes      | Text content. Maximum length: 2,500 characters. |
| suggestions | Array[[Suggestion](#suggestion-object)] | No       | Suggested action list. Maximum: 4 items.        |

---

##### File Object

| Field        | Type                                    | Required | Description                                                                                                                  |
| ------------ | --------------------------------------- | -------- | ---------------------------------------------------------------------------------------------------------------------------- |
| url          | String                                  | Yes      | File media URL. It must be publicly accessible, with a maximum length of 2,048 characters and a maximum file size of 100 MB. |
| thumbnailUrl | String                                  | No       | Thumbnail URL. Maximum length: 2,048 characters.                                                                             |
| suggestions  | Array[[Suggestion](#suggestion-object)] | No       | Suggested action list. Maximum: 4 items.                                                                                     |

---

##### Card Object

| Field       | Type                                    | Required | Description                                                                                                                  |
| ----------- | --------------------------------------- | -------- | ---------------------------------------------------------------------------------------------------------------------------- |
| title       | String                                  | No       | Card title. Maximum length: 200 characters.                                                                                  |
| description | String                                  | No       | Card description. Maximum length: 2,000 characters.                                                                          |
| url         | String                                  | No       | Card media URL. It must be publicly accessible, with a maximum length of 2,048 characters and a maximum file size of 100 MB. |
| suggestions | Array[[Suggestion](#suggestion-object)] | No       | Suggested action list. Maximum: 4 items.                                                                                     |

---

##### Carousel Object

| Field | Type                        | Required | Description                                  |
| ----- | --------------------------- | -------- | -------------------------------------------- |
| cards | Array[[Card](#card-object)] | Yes      | Card collection. Must contain 2 to 10 cards. |

---

##### Suggestion Object

| Field       | Type   | Required | Description                                                                                                                                                           |
| ----------- | ------ | -------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| type        | String | Yes      | Suggested action type: `reply` for a text reply, `dial` to dial a number, `url` to open a link, `calendar` to add a calendar event, or `location` to open a location. |
| text        | String | Yes      | Text displayed on the button. Maximum length: 25 characters.                                                                                                          |
| postback    | String | Yes      | Pass-through value returned to the customer when the user taps the button. Maximum length: 2,048 characters.                                                          |
| url         | String | No       | Required when `type=url`. Maximum length: 2,048 characters.                                                                                                           |
| phoneNumber | String | No       | Required when `type=dial`. It must be parseable as a valid phone number.                                                                                              |
| latitude    | Number | No       | Required when `type=location`. Range: `-90.0` to `+90.0`.                                                                                                             |
| longitude   | Number | No       | Required when `type=location`. Range: `-180.0` to `+180.0`.                                                                                                           |
| startTime   | String | No       | Required when `type=calendar`. Must use RFC 3339 UTC time format.                                                                                                     |
| endTime     | String | No       | Required when `type=calendar`. Must use RFC 3339 UTC time format and must not be earlier than the start time.                                                         |
| title       | String | No       | Required when `type=calendar`. Calendar event title. Maximum length: 100 characters.                                                                                  |
| description | String | No       | Required when `type=calendar`. Calendar event description. Maximum length: 500 characters.                                                                            |

###### Suggestion Types

###### reply

| Field    | Type   | Required | Description                                                                                                  |
| -------- | ------ | -------- | ------------------------------------------------------------------------------------------------------------ |
| type     | String | Yes      | Fixed value: `reply`.                                                                                        |
| text     | String | Yes      | Text displayed on the button. Maximum length: 25 characters.                                                 |
| postback | String | Yes      | Pass-through value returned to the customer when the user taps the button. Maximum length: 2,048 characters. |

###### dial

| Field       | Type   | Required | Description                                                                                                  |
| ----------- | ------ | -------- | ------------------------------------------------------------------------------------------------------------ |
| type        | String | Yes      | Fixed value: `dial`.                                                                                         |
| text        | String | Yes      | Text displayed on the button. Maximum length: 25 characters.                                                 |
| postback    | String | Yes      | Pass-through value returned to the customer when the user taps the button. Maximum length: 2,048 characters. |
| phoneNumber | String | Yes      | Must be parseable as a valid phone number.                                                                   |

###### url

| Field    | Type   | Required | Description                                                                                                  |
| -------- | ------ | -------- | ------------------------------------------------------------------------------------------------------------ |
| type     | String | Yes      | Fixed value: `url`.                                                                                          |
| text     | String | Yes      | Text displayed on the button. Maximum length: 25 characters.                                                 |
| postback | String | Yes      | Pass-through value returned to the customer when the user taps the button. Maximum length: 2,048 characters. |
| url      | String | Yes      | Maximum length: 2,048 characters.                                                                            |

###### calendar

| Field       | Type   | Required | Description                                                                                                  |
| ----------- | ------ | -------- | ------------------------------------------------------------------------------------------------------------ |
| type        | String | Yes      | Fixed value: `calendar`.                                                                                     |
| text        | String | Yes      | Text displayed on the button. Maximum length: 25 characters.                                                 |
| postback    | String | Yes      | Pass-through value returned to the customer when the user taps the button. Maximum length: 2,048 characters. |
| startTime   | String | Yes      | RFC 3339 UTC time format.                                                                                    |
| endTime     | String | Yes      | RFC 3339 UTC time format. Must not be earlier than the start time.                                           |
| title       | String | Yes      | Calendar event title. Maximum length: 100 characters.                                                        |
| description | String | Yes      | Calendar event description. Maximum length: 500 characters.                                                  |

###### location

| Field     | Type   | Required | Description                                                                                                  |
| --------- | ------ | -------- | ------------------------------------------------------------------------------------------------------------ |
| type      | String | Yes      | Fixed value: `location`.                                                                                     |
| text      | String | Yes      | Text displayed on the button. Maximum length: 25 characters.                                                 |
| postback  | String | Yes      | Pass-through value returned to the customer when the user taps the button. Maximum length: 2,048 characters. |
| latitude  | Number | Yes      | Range: `-90.0` to `+90.0`.                                                                                   |
| longitude | Number | Yes      | Range: `-180.0` to `+180.0`.                                                                                 |

#### Request Examples

##### Text Message Example

Body (`application/json`) parameters:

```json
{
  "appkey": "your-appkey",
  "agentCode": "brand_agent_001",
  "phone": "8613800138000",
  "functionType": "text",
  "webhook": "https://example.com/rcs/webhook",
  "text": {
    "content": "hello from rcs",
    "suggestions": [
      {
        "type": "reply",
        "text": "View details",
        "postback": "detail"
      },
      {
        "type": "url",
        "text": "Open official site",
        "postback": "open_site",
        "url": "https://example.com"
      }
    ]
  }
}
```

##### File Message Example

Body (`application/json`) parameters:

```json
{
  "appkey": "your-appkey",
  "agentCode": "brand_agent_001",
  "phone": "8613800138000",
  "functionType": "file",
  "file": {
    "url": "https://example.com/file.jpg",
    "thumbnailUrl": "https://example.com/file-thumb.jpg",
    "suggestions": [
      {
        "type": "reply",
        "text": "Continue",
        "postback": "continue"
      }
    ]
  }
}
```

##### Card Message Example

Body (`application/json`) parameters:

```json
{
  "appkey": "your-appkey",
  "agentCode": "brand_agent_001",
  "phone": "8613800138000",
  "functionType": "card",
  "card": {
    "title": "New product recommendations",
    "description": "Select to view details",
    "url": "https://example.com/card.jpg",
    "suggestions": [
      {
        "type": "reply",
        "text": "Buy",
        "postback": "buy_now"
      }
    ]
  }
}
```

##### Carousel Message Example

Body (`application/json`) parameters:

```json
{
  "appkey": "your-appkey",
  "agentCode": "brand_agent_001",
  "phone": "8613800138000",
  "functionType": "carousel",
  "carousel": {
    "cards": [
      {
        "title": "Card 1",
        "description": "Description 1",
        "url": "https://example.com/1.jpg",
        "suggestions": [
          {
            "type": "reply",
            "text": "View 1",
            "postback": "view_1"
          }
        ]
      },
      {
        "title": "Card 2",
        "description": "Description 2",
        "url": "https://example.com/2.jpg",
        "suggestions": [
          {
            "type": "reply",
            "text": "View 2",
            "postback": "view_2"
          }
        ]
      }
    ]
  }
}
```

---

## Response Parameters

| Parameter | Type                 | Description    |
| --------- | -------------------- | -------------- |
| code      | Integer              | Error code     |
| data      | [Data](#data-object) | Request result |
| message   | String               | Error message  |
| traceId   | String               | Trace ID       |

#### Data Object

| Parameter    | Type   | Description |
| ------------ | ------ | ----------- |
| sysMessageId | String | Message ID  |

#### Response Examples

Success:

```json
{
  "code": 0,
  "message": "Success",
  "data": {
    "sysMessageId": "rcs-demo-001"
  },
  "traceId": "202603231430001234567890"
}
```

Failure:

```json
{
  "code": -1,
  "message": "Failure",
  "traceId": "77f8709b545f4fee93fd7f098be9df04"
}
```

---

#### Response Codes

| code      | message                                                          | Resolution                                                                                                                                     |
| --------- | ---------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| 0         | Success                                                          |
| -1        | Failure                                                          | Contact technical support to troubleshoot the issue.                                                                                           |
| 1000~100X | Authentication failed                                            | See the API authentication section for details.                                                                                                |
| 1100      | Customer does not exist / Status is unavailable                  | The account status is abnormal. Contact your account representative to resolve the account issue.                                              |
| 1102      | Insufficient balance                                             | The account balance is insufficient. Contact your account representative to top up the account.                                                |
| 9000      | Request parameter error                                          | Required parameters are missing. Check the required parameters.                                                                                |
| 9001      | System business error                                            | A system business error occurred. Contact technical support to troubleshoot the issue.                                                         |
| 9002      | Phone number error                                               | The phone number is invalid. Check that the number is correct.                                                                                 |
| 9003      | Customer APP does not exist / Status is unavailable              | The application status is abnormal. Contact your account representative to resolve the cloud platform application creation or disabling issue. |
| 9004      | Destination not enabled on your rate plan.                       | The application quotation is missing. Contact your account representative to resolve the quotation issue.                                      |
| 9011      | Customer APP quotation currency error                            | The quotation currency is incorrect. Contact technical support to troubleshoot the issue.                                                      |
| 9999      | Unknown error                                                    | Contact technical support to troubleshoot the issue.                                                                                           |
| 19001     | Agent does not exist / Status is not approved / Agent unbind app | The Agent status is abnormal. Contact technical support to troubleshoot the issue.                                                             |
| 19002     | Rcs service configuration error                                  | RCS service configuration error.                                                                                                               |
