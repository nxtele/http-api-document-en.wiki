# Query message template

Query the message template bound to a single number under the WhatsApp application through API

- URL: `https://api2.nxcloud.com/api/wa/getTemplate`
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
| action             | String   | Yes          | getTemplate       | WhatsApp business operation, takes the fixed value "getTemplate"                                                                            |
| sign               | String   | Yes          | 6e95xxx826        | API input parameter signature, [signature algorithm](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics)                   |

### body parameters:

| Parameter name     | Type    | Required | Sample value | Description                                                                                                                                                                                                |
| ------------------ | ------- | -------- | ------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| appkey             | String  | Yes      |              | appkey of Niu Xinyun WhatsApp application                                                                                                                                                                  |
| **business_phone** | String  | Yes      | 86158xxx1795 | Merchant’s WhatsApp number list, need to include country code, such as 185xxx99                                                                                                                            |
| messaging_product  | String  | Yes      | whatsapp     | The channel for sending messages. When applied to sending WhatsApp messages, the value must be "whatsapp"                                                                                                  |
| after              | String  | No       |              | Backward paging cursor value                                                                                                                                                                               |
| before             | String  | No       |              | Forward paging cursor value                                                                                                                                                                                |
| limit              | integer | No       |              | Number of templates per page (if limit is empty, the default value is 20)                                                                                                                                  |
| name               | String  | No       |              | Template name (different language templates with the same name will be returned)                                                                                                                           |
| source             | String  | No       |              | Template source source=AUTO_GENERATED means querying automatically created templates. Automatically created templates do not support deletion and editing; source=MANUAL means manually created templates. |
| optimization_spec  | Integer | No       | 1            | If you want to get the bidding data configuration of the bidding message. Then pass in the parameter optimization_spec=1, query the results or return the bidding data configuration                       |

#### Multiple different language versions under the same name are regarded as one template

## Request example

body(application/json) parameters:

```json
{
  "business_phone": "185xxx99",
  "appkey": "jh42xxxd434",
  "messaging_product": "whatsapp"
}
```

## Response parameters

| Parameter name | Type       | Description                |
| -------------- | ---------- | -------------------------- |
| code           | Integer    | result encoding            |
| data           | JsonObject | request result             |
| message        | String     | request result description |

- data JsonObject parameters:

| Parameter name | Type                       | Description                |
| -------------- | -------------------------- | -------------------------- |
| data           | array[templateInfo object] | template information array |
| paging         | object                     | paging information         |

- templateInfo object parameters:

| Parameter name        | Type                    | Description                                                                                                                                                                                                                                                                                |
| --------------------- | ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| id                    | string                  | template ID                                                                                                                                                                                                                                                                                |
| category              | string                  | template type                                                                                                                                                                                                                                                                              |
| language              | string                  | template language                                                                                                                                                                                                                                                                          |
| name                  | string                  | template name                                                                                                                                                                                                                                                                              |
| library_template_name | string                  | Template library name [template created through template library]                                                                                                                                                                                                                          |
| status                | string                  | Review status enumeration <br>Enumeration values: <br>APPROVED: In use IN_APPEAL: Appeal submitted <br>PENDING: Pending REJECTED: Rejected <br>PENDING_DELETION: Pending deletion DELETED: Deleted <br>DISABLED: Not available PAUSED: Temporarily disabled LIMIT_EXCEEDED: Limit exceeded |
| rejected_reason       | string                  | Reason for rejection                                                                                                                                                                                                                                                                       |
| quality_score         | object                  | template quality                                                                                                                                                                                                                                                                           |
| components            | array[component object] | template component                                                                                                                                                                                                                                                                         |
| parameter_format      | string                  | Variable type POSITIONAL(number)/NAMED(name)                                                                                                                                                                                                                                               |

- quality_score object parameters:

| Parameter name | Type   | Description                                                                                                                        |
| -------------- | ------ | ---------------------------------------------------------------------------------------------------------------------------------- |
| score          | string | Template quality enumeration <br>Enumeration values: <br>GREEN: High YELLOW: Medium <br>RED: Low UNKNOWN: Quality to be determined |

- component object parameters:

| Parameter name | Type                 | Description                                                                                                                                                                      |
| -------------- | -------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| type           | string               | component type, values include: HEADER, BODY, FOOTER, BUTTONS                                                                                                                    |
| format         | string               | This item is only available when type= HEADER. It describes the type of content in HEADER. The types include TEXT, DOCUMENT, IMAGE, and VIDEO.                                   |
| text           | string               | When type= HEADER and format=text, it is the text content of HEADER; when <br>type=BODY, it is the text content of BODY; when <br>type=FOOTER, it is the text content of FOOTER. |
| example        | object               | variable example, this item is available when variables and example values are configured in the HEADER or BODY content                                                          |
| buttons        | array[button object] | This item is only available when type=BUTTONS, describing the configuration information of template buttons                                                                      |

- example object parameters:

| Parameter name           | Type                 | Description                                                                                                                            |
| ------------------------ | -------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| header_handle            | string               | header media resource link                                                                                                             |
| custom_header_handle_url | string               | Custom header media resource link, select custom_header_handle_url with value when creating/editing                                    |
| header_text              | array[string]        | Header text variable example, there is only 1 value in the array                                                                       |
| body_text                | array[array[string]] | Content text variable example, depending on the content configuration of the template BODY, there may be 1 or more values in the array |

- button object parameters:

| Parameter name  | Type          | Description                                                                                                                                                                                                                                                                         |
| --------------- | ------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| type            | string        | Button type, including QUICK_REPLY, URL, PHONE_NUMBER,COPY_CODE, FLOW. <br>1. QUICK_REPLY is the quick reply button;<br>2. URL is the call-to-action url button;<br>3. PHONE_NUMBER is the call-to-action phone_number button;<br> 4. COPY_CODE copy optimization code <br> 5. FLOW |
| text            | string        | The text displayed on the button                                                                                                                                                                                                                                                    |
| url             | string        | The URL configured on the call-to-action button. This item is only available when type=URL                                                                                                                                                                                          |
| phone_number    | string        | The phone number configured on the call-to-action button. This item is only available when type= PHONE_NUMBER                                                                                                                                                                       |
| example         | array[string] | Example URL, for example: https://www.baidu.com/user                                                                                                                                                                                                                                |
| flow_id         | string        | Value when type =Flow, the unique identifier of the flow provided by WhatsApp. Process must be published                                                                                                                                                                            |
| flow_action     | string        | Value when type =Flow, navigate or data_exchange Default: navigate                                                                                                                                                                                                                  |
| navigate_screen | string        | Value when type =Flow, this is required only when flow_action is navigate. The first screen of the process.                                                                                                                                                                         |

- optimization_spec object parameters:

| Parameter name                   | type    | whether required | description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| -------------------------------- | ------- | ---------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| bid_amount                       | Integer | Required         | Maximum price per 1,000 message deliveries                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| bid_strategy                     | string  | required         | fixed value LOWEST_COST_WITH_BID_CAP                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| bid_country_multiplier_overrides | Object  | Optional         | Destination country map to bid multiplier, set in optimization_spec. The keys are ISO 3166-1 alpha-2 country codes; each value is a multiplier applied to the bid_amount sent to that country. Countries not listed use 1.0x (unmodified bid_amount). There is a limit of 50 entries on bid_country_multiplier_overrides. Each adjustment factor must be greater than 0 and can be at most 10. The key must be a valid ISO 3166-1 alpha-2 country code (e.g. MX, IN, BR). Example values { "IN": 1.2, "MX": 0.8 } |

- paging object parameters:

| Parameter name | Type   | Description                           |
| -------------- | ------ | ------------------------------------- |
| cursors        | object | cursor                                |
| next           | string | next is not empty to page backward.   |
| previous       | string | previous is not empty to page forward |

- cursors object parameters:

| Parameter name | Type   | Description                  |
| -------------- | ------ | ---------------------------- |
| before         | string | Cursor value (previous page) |
| after          | string | Cursor value (next page)     |

## Response example

### Success Example

```json
{
  "code": 0,
  "data": {
    "data": [
      {
        "components": [
          {
            "format": "TEXT",
            "text": "ni{{1}}hao",
            "type": "HEADER",
            "example": {
              "header_text": ["AA"]
            }
          },
          {
            "text": "hello{{1}}world{{2}}hahah",
            "type": "BODY",
            "example": {
              "body_text": [["BB", "CC"]]
            }
          },
          {
            "text": "I am footer",
            "type": "FOOTER"
          },
          {
            "buttons": [
              {
                "text": "I am QR1",
                "type": "QUICK_REPLY"
              },
              {
                "text": "I am QR2",
                "type": "QUICK_REPLY"
              }
            ],
            "type": "BUTTONS"
          }
        ],
        "rejected_reason": "INVALID_FORMAT",
        "quality_score": {
          "score": "UNKNOWN"
        },
        "parameter_format": "POSITIONAL",
        "name": "normal_text3",
        "language": "en_US",
        "id": "15xxxx67",
        "category": "OTP",
        "status": "REJECTED"
      }
    ],
    "paging": {
      "next": "https://graph.facebook.com/v15.0/10xxx925/message_templates?fields=id%2Ccategory%2Clanguage%2Cname%2Cstatus%2Ccomponents%2Crejected_reason%2Cquality_score&limit=20&after=MTkZD",
      "cursors": {
        "before": "MAZDZD",
        "after": "MTkZD"
      }
    }
  },
  "message": "Request successful"
}
```

### Bidding message data

```json
{
  "code": 0,
  "data": {
    "data": [
      {
        "components": [
          {
            "format": "TEXT",
            "text": "this is my question",
            "type": "HEADER"
          },
          {
            "text": "what is your answer?",
            "type": "BODY"
          },
          {
            "text": "thank you faceback",
            "type": "FOOTER"
          },
          {
            "buttons": [
              {
                "text": "happy answer",
                "type": "QUICK_REPLY"
              }
            ],
            "type": "BUTTONS"
          }
        ],
        "rejected_reason": "NONE",
        "parameter_format": "POSITIONAL",
        "name": "bid_spec",
        "language": "en",
        "id": "1819239772816403",
        "optimization_spec": {
          "bid_amount": 95000.0,
          "bid_strategy": "LOWEST_COST_WITH_BID_CAP"
        },
        "category": "MARKETING",
        "status": "APPROVED"
      }
    ],
    "paging": {
      "cursors": {
        "before": "QVFIU0tsV3BNQS1Icmp5dTJ2T3pGaEQtWHlvQjV6dlZAyUUE4UWFqVm53ZADNVWGY1VDBlMkxRdGs2ZAGp5bkZAHeTdkQnd0ODBmaV80WVVNX2NhRDQ0azQyOENB",
        "after": "QVFIU0tsV3BNQS1Icmp5dTJ2T3pGaEQtWHlvQjV6dlZAyUUE4UWFqVm53ZADNVWGY1VDBlMkxRdGs2ZAGp5bkZAHeTdkQnd0ODBmaV80WVVNX2NhRDQ0azQyOENB"
      }
    }
  },
  "message": "success"
}
```

### Failure example

```json
{
  "code": -1,
  "message": "Request failed",
  "data": null
}
```

## Response code description

| code      | message                                              | solution                                                                                                  |
| --------- | ---------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| 0         | Request successful                                   |
| -1        | Request failed                                       | Please contact technical personnel to troubleshoot the problem                                            |
| 1000~100X | Authentication problem                               | See the API authentication section for details                                                            |
| 9000      | Parameter exception                                  | Parameter missing, please check required parameters                                                       |
| 9001      | System business error                                | Please contact technical personnel to troubleshoot the problem                                            |
| 9002      | Wrong merchant mobile number                         | Please confirm whether the merchant number belongs to whatsapp number                                     |
| 9006      | This WhatsApp number is not bound to the application | Please contact the sales staff to handle the binding operation of the application and mobile phone number |
