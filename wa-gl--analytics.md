# Statistical analysis

- The lookback period for template statistical analysis is 90 days
- The lookback period for message statistical analysis is 1 year

## Function

This API contains 2 interfaces:

```
// Enable statistical analysis
/api/wa/insights

// Message statistical analysis
/api/wa/messageAnalytics

//Template statistical analysis
/api/wa/templateAnalytics
```

## Authentication mechanism

For authentication rules, please refer to the address: [API interface calling convention](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics)

## Request parameters

### header parameters:

| **Parameter name** | **Type** | **Required** | **Example value**                | **Description**                                                                                                                             |
| ------------------ | -------- | ------------ | -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| accessKey          | String   | Yes          | fme2na3kdi3ki                    | User ID                                                                                                                                     |
| ts                 | String   | Yes          | 1655710885431                    | The timestamp of the current request (in milliseconds). The maximum time error allowed by the Niuxin server for user requests is 60 seconds |
| bizType            | String   | Yes          | 2                                | WhatsApp business type, fixed value "2"                                                                                                     |
| action             | String   | Yes          | mt                               | WhatsApp business operation, taking the fixed value "mt"                                                                                    |
| sign               | String   | Yes          | 6e9506557d1f289501d333ee2c365826 | API input parameter signature, [signature algorithm](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics)                   |

## Enable statistical analysis

Confirming access via the API, these insights include link tracking for reporting website clicks. Once confirmed, the meta API starts capturing template analytics for WhatsApp Business business accounts. After confirmation, the template analysis function cannot be disabled.

### Interface

- URL: `https://api2.nxcloud.com/api/wa/insights`
- Method: `POST`
- Content-Type: `application/json`
- Authentication required: `Yes`

### body parameters:

| Parameter name    | Type   | Required | Example value | Description                                                                                    |
| ----------------- | ------ | -------- | ------------- | ---------------------------------------------------------------------------------------------- |
| appkey            | String | Yes      | pem28kje      | Apply appkey                                                                                   |
| messaging_product | String | Yes      | whatsapp      | Value must be "whatsapp"                                                                       |
| business_phone    | String | Yes      | 86133xxx      | The merchant’s WhatsApp number, which needs to include the country code. Such as 86158xxxx1795 |

### Request example

-day

```json
{
  "appkey": "xxx",
  "business_phone": "xxx",
  "messaging_product": "whatsapp"
}
```

### Response results

| Parameters | Type        | Description      |
| ---------- | ----------- | ---------------- |
| code       | Integer     |                  |
| message    | String      |                  |
| `data`     | data Object | return structure |

#### data Object

| Parameters | Type   | Description |
| ---------- | ------ | ----------- |
| `id`       | String | id          |

#### Response example SUCCESS

```json
{
  "code": 0,
  "data": {
    "id": "xxx"
  },
  "message": "success"
}
```

## Message statistical analysis

Provides the number of messages sent and delivered to the phone number associated with a specific WABA

### Interface

- URL: `https://api2.nxcloud.com/api/wa/messageAnalytics`
- Method: `POST`
- Content-Type: `application/json`
- Authentication required: `Yes`

### body parameters:

| Parameter name    | Type   | Required | Example value | Description                                                                                                                                                                                                                              |
| ----------------- | ------ | -------- | ------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| appkey            | String | Yes      | pem28kje      | Apply appkey                                                                                                                                                                                                                             |
| messaging_product | String | Yes      | whatsapp      | Value must be "whatsapp"                                                                                                                                                                                                                 |
| business_phone    | String | Yes      | 86133xxx      | The merchant’s WhatsApp number, which needs to include the country code. Such as 86158xxxx1795                                                                                                                                           |
| start             | Long   | Yes      | 1764547200    | The start timestamp of the date range in which to retrieve analysis data. (according to waba time zone setting)                                                                                                                          |
| end               | Long   | Yes      | 1766275200    | The end timestamp of the date range for retrieving analysis data. (according to waba time zone setting)                                                                                                                                  |
| granularity       | String | No       | day           | The granularity to use when retrieving analysis data. Supported options: half_hour (half-hour dimension) day (day dimension) month (month dimension) If this parameter is omitted, the system will only return the analysis data of day. |

### Request example

- day

```json
{
  "appkey": "xxx",
  "business_phone": "xxx",
  "messaging_product": "whatsapp",
  "start": 1765987200,
  "end": 1766160000,
  "granularity": "day"
}
```

- month

```json
{
  "appkey": "xxx",
  "business_phone": "xxx",
  "messaging_product": "whatsapp",
  "start": 1764547200,
  "end": 1766275200,
  "granularity": "month"
}
```

### Response results

| Parameters | Type        | Description      |
| ---------- | ----------- | ---------------- |
| code       | Integer     |                  |
| message    | String      |                  |
| `data`     | data Object | return structure |

#### data Object

| Parameters | Type          | Description      |
| ---------- | ------------- | ---------------- |
| `data`     | Array[Object] | Return structure |
| `error`    | error Object  | Return structure |

#### data Array[Object]

| Parameters | Type | Description                                            |
| ---------- | ---- | ------------------------------------------------------ |
| start      | Long | Start timestamp (returned according to waba time zone) |
| end        | Long | End timestamp (returned according to waba time zone)   |
| sent       | Long | sent amount                                            |
| delivered  | Long | delivery quantity                                      |

#### error Object

| Parameters       | Type          | Description   |
| ---------------- | ------------- | ------------- |
| error_user_title | Error message |
| message          | String        | Error content |
| error_user_msg   | String        | Error details |

#### Response example SUCCESS

```json
{
  "code": 0,
  "data": {
    "data": [
      {
        "start": 1765987200,
        "end": 1766073600,
        "delivered": 4609,
        "sent": 4679
      },
      {
        "start": 1766073600,
        "end": 1766160000,
        "delivered": 4387,
        "sent": 4452
      }
    ],
    "granularity": "DAY"
  },
  "message": "Request successful"
}
```

#### Response example FAIL

```json
{
  "code": 0,
  "data": {
    "error": {
      "error_user_title": "Insight Time Window For Monthly Data Invalid",
      "code": 100.0,
      "error_subcode": 2388087.0,
      "message": "Invalid parameter",
      "type": "OAuthException",
      "is_transient": false,
      "fbtrace_id": "ANC18rIMBcSBefSnVQSpdBO",
      "error_user_msg": "Too small time window to get monthly granularity data."
    }
  },
  "message": "Request successful"
}
```

## Template performance analysis

Template analytics data describes how many times the template was sent, delivered, and read, as well as clicks on the URL button or quick reply button in the template. In addition, merchants who have accessed the Lite version of marketing messages can track off-site conversion indicators. Data is returned at daily granularity according to the default time zone of WABA time zone, with a lookback window of up to 90 days.

#### Limitations

- Button click analysis only works for templates classified as `MARKETING` or `UTILITY`.

- Read and click event data for WhatsApp template messages will be looked back up to 7 days from the day the message was sent. After the 7-day window, the corresponding reads/clicks will be reset to zero, and subsequent updates to these messages will not be recorded.

### Interface

- URL: `https://api2.nxcloud.com/api/wa/templateAnalytics`
- Method: `POST`
- Content-Type: `application/json`
- Authentication required: `Yes`

### body parameters:

| Parameter name    | Type          | Required | Example value               | Description                                                                                                                                                                                                                                                                                                                              |
| ----------------- | ------------- | -------- | --------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| appkey            | String        | Yes      | pem28kje                    | Apply appkey                                                                                                                                                                                                                                                                                                                             |
| messaging_product | String        | Yes      | whatsapp                    | Value must be "whatsapp"                                                                                                                                                                                                                                                                                                                 |
| business_phone    | String        | Yes      | 86133xxx                    | The merchant’s WhatsApp number, which needs to include the country code. Such as 86158xxxx1795                                                                                                                                                                                                                                           |
| template_name     | Array[String] | No       | ["marketing_en_w"]          | Template name array, supports multiple templates, up to 10, and template id array cannot be empty at the same time                                                                                                                                                                                                                       |
| template_id       | Array[String] | No       | ["1669083294368225"]        | Template id array, supports multiple at most 10. The template name array and the template name array cannot be empty at the same time. The template id value comes from the id returned by creating the template                                                                                                                         |
| language          | String        | No       | en_US                       | Template language. If a template with the same name exists, you can query it accurately through the template language                                                                                                                                                                                                                    |
| start             | String        | Yes      | 2025-12-21                  | The start time of the date range to retrieve analysis data. Can be represented as a date string in YYYY-MM-DD format. Because template analysis data is provided at daily granularity in the UTC time zone, Unix timestamps with start times that do not correspond to 0:00 UTC will be adjusted back to 00:00 UTC for the current date. |
| end               | String        | Yes      | 2025-12-23                  | The end time of the date range when retrieving analysis data. Can be represented as a date string in YYYY-MM-DD format. Because template analysis data is provided at daily granularity in the UTC time zone, Unix timestamps with end times that do not correspond to 0:00 UTC will be adjusted back to 00:00 UTC on the current date.  |
| product_type      | String        | No       | marketing_messages_lite_api | If this parameter is omitted, the system will only return analytics data for marketing_messages_lite_api. `cloud_api`: Validation and notification templates set this value. `marketing_messages_lite_api`: Marketing template sets this value                                                                                           |

### Request example

- marketing_messages_lite_api by template_name

```json
{
  "appkey": "xxx",
  "business_phone": "xxx",
  "messaging_product": "whatsapp",
  "template_name": ["marketing_en_w"],
  "start": "2025-12-21",
  "end": "2025-12-23",
  "product_type": "marketing_messages_lite_api"
}
```

- marketing_messages_lite_api by template_id

```json
{
  "appkey": "xxx",
  "business_phone": "xxx",
  "messaging_product": "whatsapp",
  "template_id": ["1669083294368225", "7857384534079"],
  "start": "2025-12-21",
  "end": "2025-12-23",
  "product_type": "marketing_messages_lite_api"
}
```

- cloud_api

```json
{
  "appkey": "xxx",
  "business_phone": "xxx",
  "messaging_product": "whatsapp",
  "template_name": ["otp_en_w"],
  "start": "2025-12-21",
  "end": "2025-12-23",
  "product_type": "cloud_api"
}
```

### Response results

| Parameters | Type        | Description      |
| ---------- | ----------- | ---------------- |
| code       | Integer     |                  |
| message    | String      |                  |
| `data`     | data Object | return structure |

#### data Object

| Parameters | Type          | Description      |
| ---------- | ------------- | ---------------- |
| `data`     | Array[Object] | Return structure |
| `error`    | error Object  | Return structure |

#### data Array[Object]

| Parameters    | Type          | Description                                            |
| ------------- | ------------- | ------------------------------------------------------ |
| template_id   | String        | template id                                            |
| template_name | String        | Template name                                          |
| start         | Long          | Start timestamp (returned according to waba time zone) |
| end           | Long          | End timestamp (returned according to waba time zone)   |
| sent          | Long          | sent amount                                            |
| delivered     | Long          | delivery quantity                                      |
| read          | Long          | Number of reads                                        |
| clicked       | Array[Object] | Number of clicks                                       |

#### clicked Array[Object]

The returned click metrics are a set of JSON objects, each containing a type and value. Returns URL button and quick reply button clicks only for `MARKETING` or `UTILITY` class templates.

| Parameters     | Type   | Description                                                                                                                                                                                                                                                                                                                                                                                                    |
| -------------- | ------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| button_content | String | Button content                                                                                                                                                                                                                                                                                                                                                                                                 |
| count          | Long   | Clicks                                                                                                                                                                                                                                                                                                                                                                                                         |
| type           | type   | `url_button` — The total number of clicks on the URL button. `unique_url_button` — Number of unique users who clicked tracks the number of different WhatsApp accounts that clicked on a button. This metric helps you understand how many individual users are engaging with your call to action while eliminating duplicate clicks from the same recipient, providing an accurate measurement of engagement. |

#### error Object

| Parameters       | Type          | Description   |
| ---------------- | ------------- | ------------- |
| error_user_title | Error message |
| message          | String        | Error content |
| error_user_msg   | String        | Error details |

#### Response example SUCCESS

```json
{
  "code": 0,
  "data": {
    "data": [
      {
        "template_name": "mkt_65",
        "read": 0,
        "start": 1766246400,
        "template_id": "7597xxx7425",
        "end": 1766332800,
        "delivered": 0,
        "sent": 0,
        "clicked": [
          {
            "button_content": "oportunidad",
            "count": 0,
            "type": "url_button"
          },
          {
            "button_content": "oportunidad",
            "count": 0,
            "type": "unique_url_button"
          }
        ]
      },
      {
        "template_name": "mkt_65",
        "read": 0,
        "start": 1766332800,
        "template_id": "75975xxx7425",
        "end": 1766419200,
        "delivered": 0,
        "sent": 0,
        "clicked": [
          {
            "button_content": "oportunidad",
            "count": 0,
            "type": "url_button"
          },
          {
            "button_content": "oportunidad",
            "count": 0,
            "type": "unique_url_button"
          }
        ]
      },
      {
        "template_name": "mkt_65",
        "read": 20811,
        "start": 1766419200,
        "template_id": "7597xxx7425",
        "end": 1766505600,
        "delivered": 37480,
        "sent": 40816,
        "clicked": [
          {
            "button_content": "oportunidad",
            "count": 5965,
            "type": "url_button"
          },
          {
            "button_content": "oportunidad",
            "count": 5462,
            "type": "unique_url_button"
          }
        ]
      }
    ]
  },
  "message": "Request successful"
}
```

#### Response example FAIL

```json
{
  "code": 0,
  "data": {
    "error": {
      "error_user_title": "Incorrect Start and End Times",
      "code": 100.0,
      "error_subcode": 4182001.0,
      "message": "Invalid parameter",
      "error_data": "End time must be within the query period of the last 90 days.",
      "error_user_msg": "Start time must be earlier than end time."
    }
  },
  "message": "Request successful"
}
```
