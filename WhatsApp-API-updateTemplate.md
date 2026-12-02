#Edit message template
Edit a specified message template for a specified single number under the WhatsApp application. <br>
It should be noted that if you use a rich media interactive template when creating a template, you need to submit a rich media sample file at the same time. The rich media sample file is uploaded through the "Template Sample Media Upload" API interface.

- URL: `https://api2.nxcloud.com/api/wa/updateTemplate`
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
| action             | String   | Yes          | updateTemplate    | WhatsApp business operation, taking the fixed value "updateTemplate"                                                                        |
| sign               | String   | Yes          | 6e95xxx826        | API input parameter signature, [signature algorithm](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics)                   |

### body parameters:

| Parameter name     | Type                     | Required | Sample value | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| ------------------ | ------------------------ | -------- | ------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| appkey             | String                   | Yes      |              | appkey of Niu Xinyun WhatsApp application                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| **business_phone** | String                   | Yes      | 86158xxx1795 | Merchant’s WhatsApp number list, need to include country code, such as 185xxx99                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| messaging_product  | String                   | Yes      | whatsapp     | The channel for sending messages. When applied to sending WhatsApp messages, the value must be "whatsapp"                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| category           | String                   | No       | MARKETING    | Template type, the type can be modified when the template is rejected <br>Enumeration value: <br>"MARKETING" : "Includes promotions or offers, information updates, or information inviting customers to respond/take action. Anything that does not meet utility or authentication purposes is marketing",<br>"UTILITY" : "Facilitate a specific agreed-upon request or transaction, or provide customers with the latest information related to ongoing transactions, including after-sales notifications and periodic billing",<br>"AUTHENTICATION": "Enables merchants to verify user identity using a one-time password, which may appear at multiple steps in the login process (such as account authentication, account retrieval, integrity challenges)" |
| template_id        | String                   | Yes      |              | Template id                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| components         | array[component object]  | Yes      |              | Template component                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| optimization_spec  | optimization_spec Object | No       |              | Set the maximum price of the bidding message                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |

- component object parameters:

| Parameter name              | Type                 | Is it required | Description                                                                                                                                                                             |
| --------------------------- | -------------------- | -------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| type                        | string               | Required       | Component type, values include: HEADER, BODY, FOOTER, BUTTONS                                                                                                                           |
| format                      | string               | Required/None  | This item is only present and required when type=HEADER, but not when type!=HEADER. <br>Describes the type of content in HEADER. The value range includes: TEXT, DOCUMENT, IMAGE, VIDEO |
| text                        | string               | Required/None  | When type= HEADER and format=text, it is a required item; when type=BODY, it is a required item; when type=FOOTER, it is a required item; when type=BUTTONS, there is no item.          |
| example                     | object               | required/none  | Variable example, it is required when variables are configured in the HEADER or BODY content. Otherwise, there is no item.                                                              |
| buttons                     | array[button object] | Required/None  | This item is required only when type=BUTTONS, otherwise there is no item.                                                                                                               |
| add_security_recommendation | boolean              | Required/None  | Add security recommendation Optional if authentication template type = BODY Values ​​are true/false.                                                                                    |
| code_expiration_minutes     | integer              | Required/None  | Verification code expiration time Optional when authentication template type = FOOTER The value range is 1-90.                                                                          |
| cards                       | array[card object]   | Required/None  | Only type=CAROUSEL is required, carousel template card.                                                                                                                                 |

- card object parameters:

| Parameter name | Type                    | Is it required | Description                                                                         |
| -------------- | ----------------------- | -------------- | ----------------------------------------------------------------------------------- |
| components     | array[component object] | Required/None  | Carousel template component. And the component type value is HEADER, BODY, BUTTONS. |

- example object parameters:

| Parameter name           | Type                 | Is it required | Description                                                                                                                                                                                                                                                                                                                                                                                |
| ------------------------ | -------------------- | -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| header_handle            | string               | Required/None  | When format=DOCUMENT or format=IMAGE or format=VIDEO in HEADER, choose one from custom_header_handle_url, otherwise there is no item. If it exists at the same time as custom_header_handle_url, custom_header_handle_url shall prevail. [Upload file template example to obtain header_handle value](https://github.com/nxtele/http-api-document-en/wiki/WhatsApp-API-uploadTemplateFile) |
| custom_header_handle_url | string               | Required/None  | When format=DOCUMENT or format=IMAGE or format=VIDEO in HEADER, choose one from header_handle, otherwise there is no item. The sample media url is recommended to be less than 1M, otherwise it will time out. If it exists at the same time as header_handle, custom_header_handle_url shall prevail.                                                                                     |
| header_text              | array[string]        | Required/None  | This item is required when format=TEXT in HEADER, otherwise there is no item                                                                                                                                                                                                                                                                                                               |
| body_text                | array[array[string]] | Required/None  | Required when variables are configured in the BODY content text. Depending on the variable configuration, there may be 1 or more values in the array. This item does not exist when no variables are configured in the BODY content text.                                                                                                                                                  |

- button object parameters:

| Parameter name  | type          | whether required | description                                                                                                                                                                                                                                                                         |
| --------------- | ------------- | ---------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| type            | string        | Required/None    | Button type, including QUICK_REPLY, URL, PHONE_NUMBER,COPY_CODE, FLOW. <br>1. QUICK_REPLY is the quick reply button;<br>2. URL is the call-to-action url button;<br>3. PHONE_NUMBER is the call-to-action phone_number button;<br> 4. COPY_CODE copy optimization code <br> 5. FLOW |
| text            | string        | required         | display text of button                                                                                                                                                                                                                                                              |
| url             | string        | Required/None    | The URL configured on the call-to-action button, required only when type=URL. If it is a dynamic URL, you need to bring the suffix variable {{1}}.                                                                                                                                  |
| phone_number    | string        | required/none    | The phone number configured on the call-to-action button, required only when type= PHONE_NUMBER                                                                                                                                                                                     |
| example         | array[string] | Required/None    | Required/None                                                                                                                                                                                                                                                                       | type=URL, and it is a required item when it is a dynamic URL, for example: https://www.baidu.com/user <br> type=COPY_CODE, it is a required item, and the type is String |
| otp_type        | string        | Required/None    | Verification code button type Fixed value ONE_TAP or COPY_CODE; ONE_TAP means one-click filling COPY_CODE means copy verification code                                                                                                                                              |
| autofill_text   | string        | required/none    | Autofill button text, the copy displayed on the button, required only when otp_type = ONE_TAP                                                                                                                                                                                       |
| package_name    | string        | required/none    | Android package name, required only when otp_type = ONE_TAP                                                                                                                                                                                                                         |
| signature_hash  | string        | required/none    | apply hash, required only when otp_type = ONE_TAP                                                                                                                                                                                                                                   |
| flow_id         | string        | Required/None    | Valid when type =Flow, the unique identifier of the flow provided by WhatsApp. Process must be published                                                                                                                                                                            |
| flow_action     | string        | required/none    | has value when type =Flow, navigate or data_exchange Default: navigate                                                                                                                                                                                                              |
| navigate_screen | string        | Required/None    | Value when type =Flow, this is required only when flow_action is navigate. The first screen of the process.                                                                                                                                                                         |

- optimization_spec object parameters:

| Parameter name                   | type    | whether required | description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| -------------------------------- | ------- | ---------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| bid_amount                       | Integer | Required         | Maximum price per 1,000 message deliveries                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| bid_strategy                     | string  | required         | fixed value LOWEST_COST_WITH_BID_CAP                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| bid_country_multiplier_overrides | Object  | Optional         | Destination country map to bid multiplier, set in optimization_spec. The keys are ISO 3166-1 alpha-2 country codes; each value is a multiplier applied to the bid_amount sent to that country. Countries not listed use 1.0x (unmodified bid_amount). There is a limit of 50 entries on bid_country_multiplier_overrides. Each adjustment factor must be greater than 0 and can be at most 10. The key must be a valid ISO 3166-1 alpha-2 country code (e.g. MX, IN, BR). Example values { "IN": 1.2, "MX": 0.8 } |

## Request example

body(application/json) parameters:

```json
{
  "appkey": "8exxxs",
  "messaging_product": "whatsapp",
  "business_phone": "185xxx99",
  "template_id": "15125xxxx5168",
  "category": "MARKETING",
  "components": [
    {
      "type": "BODY",
      "text": "Your code is {{1}}.",
      "example": {
        "body_text": [["10086"]]
      }
    }
  ]
}
```

- Update template and update bidding message configuration

```json
{
  "messaging_product": "whatsapp",
  "appkey": "xxx",
  "business_phone": "xxx",
  "template_id": "181923977xxx16403",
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
  "optimization_spec": {
    "bid_amount": 96000,
    "bid_strategy": "LOWEST_COST_WITH_BID_CAP"
  }
}
```

- Update template only updates bidding message configuration

1. You can update the optimization_spec for a template that had a maximum price set when it was originally created. The same parameters apply.
   You cannot add optimization_spec to an existing template that was created without a maximum price set. You must create a new template containing optimization_spec. Up to 100 edits per hour, up to 2,400 edits per day
2. Remove the maximum bid: Once the maximum bid is set, it cannot be removed. To be billed at the platform's quoted rate, create a new template without a maximum bid

```json
{
  "messaging_product": "whatsapp",
  "appkey": "xxx",
  "business_phone": "xxx",
  "template_id": "1819239772816403",
  "optimization_spec": {
    "bid_amount": 95000,
    "bid_strategy": "LOWEST_COST_WITH_BID_CAP"
  }
}
```

```json
{
  "messaging_product": "whatsapp",
  "appkey": "xxx",
  "business_phone": "xxx",
  "template_id": "1819239772816403",
  "optimization_spec": {
    "bid_amount": 95000,
    "bid_strategy": "LOWEST_COST_WITH_BID_CAP",
    "bid_country_multiplier_overrides": { "IN": 1.4, "MX": 0.9 }
  }
}
```

## Response parameters

| Parameter name | Type       | Description                |
| -------------- | ---------- | -------------------------- |
| code           | Integer    | result encoding            |
| data           | JsonObject | request result             |
| message        | String     | request result description |

- data JsonObject parameters:

| Parameter name | Type    | Description    |
| -------------- | ------- | -------------- |
| success        | Boolean | Modify results |

## Response example

### Success Example

```json
{
  "code": 0,
  "data": {
    "success": true
  },
  "message": "Request successful"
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
