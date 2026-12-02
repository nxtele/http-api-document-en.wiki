# Query a single template based on template ID

Query the details of a single template under the WhatsApp application based on the template ID through the API.

- URL: `https://api2.nxcloud.com/api/wa/getTemplateById`
- Method: `POST`
- Content-Type: `application/json`
- Authentication required: `Yes`

## Authentication mechanism

For authentication rules, please refer to the address: [API interface calling convention](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics)

## Request parameters

### header parameters:

| **Parameter name** | **Type** | **Required** | **Example value** | **Description**                                                                                                                             |
| ------------------ | -------- | ------------ | ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| accessKey          | String   | Yes          | fmexxx3ki         | User ID                                                                                                                                     |
| ts                 | String   | Yes          | 1655710885431     | The timestamp of the current request (in milliseconds). The maximum time error allowed by the Niuxin server for user requests is 60 seconds |
| bizType            | String   | Yes          | 2                 | WhatsApp business type, fixed value "2"                                                                                                     |
| action             | String   | Yes          | mt                | WhatsApp business operation, taking the fixed value "mt"                                                                                    |
| sign               | String   | Yes          | 6e95xxx826        | API input parameter signature, [signature algorithm](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics)                   |

### body parameters:

| Parameter name    | Type    | Required | Example value    | Description                                                                                              |
| ----------------- | ------- | -------- | ---------------- | -------------------------------------------------------------------------------------------------------- |
| appkey            | String  | Yes      | xxx              | Appkey of Niu Xinyun WhatsApp application                                                                |
| business_phone    | String  | Yes      | xxx              | Merchant’s WhatsApp number, country code required                                                        |
| messaging_product | String  | Yes      | whatsapp         | Send message channel, the value must be "whatsapp"                                                       |
| optimization_spec | Integer | No       | 1                | If you need to return the bidding message configuration, you can pass `1` [for bidding message template] |
| template_id       | String  | Yes      | 1723376129022277 | Template ID                                                                                              |

## Request example

body (application/json) parameters:

```json
{
  "appkey": "xxx",
  "business_phone": "xxx",
  "messaging_product": "whatsapp",
  "template_id": "1723376129022277"
}
```

## Response parameters

| Parameter name | Type       | Description                |
| -------------- | ---------- | -------------------------- |
| code           | Integer    | Result encoding            |
| data           | JsonObject | request result             |
| message        | String     | Request result description |

- data JsonObject parameters:

| Parameter name        | Type                    | Description                                                                                                        |
| --------------------- | ----------------------- | ------------------------------------------------------------------------------------------------------------------ |
| id                    | string                  | template ID                                                                                                        |
| category              | string                  | template type                                                                                                      |
| language              | string                  | template language                                                                                                  |
| name                  | string                  | template name                                                                                                      |
| library_template_name | string                  | Template library name [template created through template library]                                                  |
| status                | string                  | review status                                                                                                      |
| rejected_reason       | string                  | Rejection reason                                                                                                   |
| quality_score         | object                  | template quality                                                                                                   |
| components            | array[component object] | template component                                                                                                 |
| parameter_format      | string                  | Variable type: `POSITIONAL` (number)/`NAMED` (name)                                                                |
| optimization_spec     | object                  | Bidding message configuration (returned only when `optimization_spec=1` is passed in and the template supports it) |

- quality_score object parameters:

| Parameter name | Type   | Description                                                                                |
| -------------- | ------ | ------------------------------------------------------------------------------------------ |
| score          | string | Template quality enum: `GREEN` (high), `YELLOW` (medium), `RED` (low), `UNKNOWN` (pending) |
| date           | number | Quality score update timestamp                                                             |

- component object parameters:

| Parameter name | Type                 | Description                                                                 |
| -------------- | -------------------- | --------------------------------------------------------------------------- |
| type           | string               | Component type: `HEADER`, `BODY`, `FOOTER`, `BUTTONS`                       |
| format         | string               | Only exists when `type=HEADER`, can be `TEXT`, `DOCUMENT`, `IMAGE`, `VIDEO` |
| text           | string               | Text content (HEADER/BODY/FOOTER)                                           |
| example        | object               | variable example or media example                                           |
| buttons        | array[button object] | Only exists when `type=BUTTONS`                                             |

- example object parameters:

| Parameter name           | Type                 | Description                                                                                                                            |
| ------------------------ | -------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| header_handle            | string               | Header media resource link                                                                                                             |
| custom_header_handle_url | string               | Custom header media resource link, select custom_header_handle_url with value when creating/editing                                    |
| header_text              | array[string]        | Header text variable example, only 1 value in the array                                                                                |
| body_text                | array[array[string]] | Content text variable example, depending on the content configuration of the template BODY, there may be 1 or more values in the array |

- button object parameters:

| Parameter name  | Type          | Description                                                                                                                                                                                                                                                                               |
| --------------- | ------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| type            | string        | Button type, including QUICK_REPLY, URL, PHONE_NUMBER,COPY_CODE, FLOW. <br>1. QUICK_REPLY is the quick reply button;<br>2. URL is the call-to-action url button;<br>3. PHONE_NUMBER is the call-to-action phone_number button;<br> 4. COPY_CODE copy optimization code <br> 5. FLOW, etc. |
| text            | string        | The text displayed on the button                                                                                                                                                                                                                                                          |
| url             | string        | The URL configured on the call-to-action button. This item is only available when type=URL                                                                                                                                                                                                |
| phone_number    | string        | The phone number configured on the call-to-action button. This item is only available when type= PHONE_NUMBER                                                                                                                                                                             |
| example         | array[string] | Example URL, for example: https://www.baidu.com/user                                                                                                                                                                                                                                      |
| flow_id         | string        | Value when type =Flow, the unique identifier of the flow provided by WhatsApp. Process must be published                                                                                                                                                                                  |
| flow_action     | string        | Value when type =Flow, navigate or data_exchange Default: navigate                                                                                                                                                                                                                        |
| navigate_screen | string        | Value when type =Flow, this is required only when flow_action is navigate. The first screen of the process.                                                                                                                                                                               |

- optimization_spec object parameters:

| Parameter name                   | Type    | Whether required | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| -------------------------------- | ------- | ---------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| bid_amount                       | Integer | Required         | Maximum price per 1,000 message deliveries                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| bid_strategy                     | string  | required         | fixed value LOWEST_COST_WITH_BID_CAP                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| bid_country_multiplier_overrides | Object  | Optional         | Destination country map to bid multiplier, set in optimization_spec. The keys are ISO 3166-1 alpha-2 country codes; each value is a multiplier applied to the bid_amount sent to that country. Countries not listed use 1.0x (unmodified bid_amount). There is a limit of 50 entries on bid_country_multiplier_overrides. Each adjustment factor must be greater than 0 and can be at most 10. The key must be a valid ISO 3166-1 alpha-2 country code (e.g. MX, IN, BR). Example values { "IN": 1.2, "MX": 0.8 } |

## Response example

### Success Example

```json
{
  "code": 0,
  "data": {
    "components": [
      {
        "format": "IMAGE",
        "type": "HEADER",
        "example": {
          "header_handle": ["https://scontent.whatsapp.xxx"]
        }
      },
      {
        "text": "Hola",
        "type": "BODY"
      },
      {
        "buttons": [
          {
            "text": "Si quiero",
            "type": "QUICK_REPLY"
          },
          {
            "text": "No, gracias",
            "type": "QUICK_REPLY"
          },
          {
            "text": "Más información",
            "type": "QUICK_REPLY"
          }
        ],
        "type": "BUTTONS"
      }
    ],
    "rejected_reason": "NONE",
    "parameter_format": "POSITIONAL",
    "quality_score": {
      "date": 1779937958,
      "score": "UNKNOWN"
    },
    "name": "image_url_test",
    "language": "es_MX",
    "id": "1723376129022277",
    "category": "MARKETING",
    "status": "PENDING"
  },
  "message": "success"
}
```

### Failure example

#### The template id is wrong or has been deleted

```json
{
  "code": 0,
  "data": {
    "error": {
      "code": 100,
      "error_subcode": 33,
      "message": "Unsupported get request. Object with ID '1723376129022207' does not exist, cannot be loaded due to missing permissions, or does not support this operation. Please read the Graph API documentation at https://developers.facebook.com/docs/graph-api",
      "type": "GraphMethodException",
      "fbtrace_id": "A3UJLYUvR4j16Z0GaW_c6ry"
    }
  },
  "message": "success"
}
```

#### Other exceptions

```json
{
  "code": -1,
  "message": "Request failed",
  "data": null
}
```

## Response code description

| code      | message                                              | solution                                                                                                      |
| --------- | ---------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| 0         | Request successful                                   |                                                                                                               |
| -1        | Request failed                                       | Please contact technical personnel for troubleshooting                                                        |
| 1000~100X | Authentication issues                                | See the API authentication section for details                                                                |
| 9000      | Parameter exception                                  | Parameter missing, please check required parameters                                                           |
| 9001      | System business error                                | Please contact technical personnel for troubleshooting                                                        |
| 9002      | Wrong merchant mobile number                         | Please confirm whether the merchant number belongs to whatsapp number                                         |
| 9006      | This WhatsApp number is not bound to the application | Please contact the sales personnel to handle the binding operation of the application and mobile phone number |

## Notes on docking

1. `template_id` is required and cannot be empty.
2. If you want to return the bidding message configuration, you need to pass in `optimization_spec=1`.
3. Suggested business success determination: `code == 0` and `data.error` does not exist.
