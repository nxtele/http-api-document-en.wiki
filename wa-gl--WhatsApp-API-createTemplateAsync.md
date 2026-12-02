# Create message template asynchronously

Create a new message template for a specified single number under the WhatsApp app. <br>
It should be noted that if you use a rich media interactive template when creating a template, you need to submit a rich media sample file at the same time. The rich media sample file is uploaded through the "Template Sample Media Upload" API interface.

- URL: `https://api2.nxcloud.com/api/wa/createTemplateAsync`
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
| action             | String   | Yes          | createTemplate    | WhatsApp business operation, taking the fixed value "createTemplate"                                                                        |
| sign               | String   | Yes          | 6e95xxx826        | API input parameter signature, [signature algorithm](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics)                   |

### body parameters:

| Parameter name           | Type                    | Required | Sample value | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| ------------------------ | ----------------------- | -------- | ------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| appkey                   | String                  | Yes      |              | appkey of Niu Xinyun WhatsApp application                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| **business_phone**       | String                  | Yes      | 86158xxx1795 | Merchant’s WhatsApp number list, need to include country code, such as 185xxx99                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| messaging_product        | String                  | Yes      | whatsapp     | The channel for sending messages. When applied to sending WhatsApp messages, the value must be "whatsapp"                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| category                 | String                  | Yes      | MARKETING    | Template type <br>Enumeration values: <br>"MARKETING" : "Includes promotions or offers, information updates or messages that invite customers to respond/take action. Any purpose that does not meet the utility or authentication purpose is marketing",<br>"UTILITY" : "Facilitate a specific agreed request or transaction, or provide the customer with the latest information related to an ongoing transaction, including after-sales notifications and periodic billing",<br>"AUTHENTICATION" : "Enables merchants to use one-time passwords to verify user identities, which may appear in multiple steps of the login process (such as account authentication, account retrieval, integrity challenges)" |
| language                 | String                  | Yes      | zh_CN        | Language encoding, such as zh_CN                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| name                     | String                  | Yes      |              | Template name                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| message_send_ttl_seconds | int                     | No       |              | Expiration time for template sending.<br>For authentication templates, set this parameter from 30 to 900 seconds (that is, 30 seconds to 15 minutes);<br>For transaction-related templates, set this parameter from 30 to 43200 seconds (30 seconds to 12 hours);<br>For marketing-related templates, set this parameter from 43200 to 12 hours 2592000 seconds (12 hours to 30 days)                                                                                                                                                                                                                                                                                                                             |
| components               | array[component object] | Yes      |              | Template component                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |

- component object parameters:

| Parameter name              | Type                 | Is it required | Description                                                                                                                                                                             |
| --------------------------- | -------------------- | -------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| type                        | string               | Required       | Component type, values include: HEADER, BODY, FOOTER, BUTTONS,CAROUSEL                                                                                                                  |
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
| --------------- | ------------- | ---------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| type            | string        | Required/None    | Button type, including QUICK_REPLY, URL, PHONE_NUMBER,COPY_CODE, FLOW. <br>1. QUICK_REPLY is the quick reply button;<br>2. URL is the call-to-action url button;<br>3. PHONE_NUMBER is the call-to-action phone_number button;<br> 4. COPY_CODE copy optimization code <br> 5. FLOW |
| text            | string        | required         | display text of button                                                                                                                                                                                                                                                              |
| url             | string        | Required/None    | The URL configured on the call-to-action button, required only when type=URL. If it is a dynamic URL, you need to bring the suffix variable {{1}}.                                                                                                                                  |
| phone_number    | string        | required/none    | The phone number configured on the call-to-action button, required only when type= PHONE_NUMBER                                                                                                                                                                                     |
| example         | array[string] | required/none    |
| otp_type        | string        | Required/None    | Verification code button type Fixed value ONE_TAP or COPY_CODE, ZERO_TAP; ONE_TAP means one-click filling COPY_CODE means copy verification code ZERO_TAP means zero-touch verification code                                                                                        |
| autofill_text   | string        | required/none    | autofill button text, the copy displayed on the button,                                                                                                                                                                                                                             |
| supported_apps  | array[string] | required/none    | one or more, up to 5 supported                                                                                                                                                                                                                                                      |
| flow_id         | string        | Required/None    | Valid when type =Flow, the unique identifier of the flow provided by WhatsApp. Process must be published                                                                                                                                                                            |
| flow_action     | string        | required/none    | has value when type =Flow, navigate or data_exchange Default: navigate                                                                                                                                                                                                              |
| navigate_screen | string        | Required/None    | Value when type =Flow, this is required only when flow_action is navigate. The first screen of the process.                                                                                                                                                                         |

- supported_apps object parameter:

| Parameter name | type   | whether required | description           |
| -------------- | ------ | ---------------- | --------------------- |
| package_name   | string | required/none    | Android package name, |
| signature_hash | string | required/none    | apply hash,           |

## Request example

- Normal text template
  body(application/json) parameters:

```json
{
  "appkey": "8eoxxxos",
  "messaging_product": "whatsapp",
  "business_phone": "185xxx99",
  "name": "normal_text",
  "category": "MARKETING",
  "language": "zh_CN",
  "components": [
    {
      "type": "BODY",
      "text": "hello world"
    }
  ]
}
```

- Rich templates
  body(application/json) parameters:

```json
{
  "appkey": "8exxxos",
  "messaging_product": "whatsapp",
  "business_phone": "185xxx99",
  "name": "normal_text3",
  "category": "MARKETING",
  "language": "en_US",
  "components": [
    {
      "type": "HEADER",
      "format": "TEXT",
      "text": "ni{{1}}hao",
      "example": {
        "header_text": ["AA"]
      }
    },
    {
      "type": "BODY",
      "text": "hello{{1}}world{{2}}hahah",
      "example": {
        "body_text": [["BB", "CC"]]
      }
    },
    {
      "type": "FOOTER",
      "text": "I am footer"
    },
    {
      "type": "BUTTONS",
      "buttons": [
        {
          "type": "QUICK_REPLY",
          "text": "I am QR1"
        },
        {
          "type": "QUICK_REPLY",
          "text": "I am QR2"
        }
      ]
    }
  ]
}
```

-Header comes with media template
body(application/json) parameters:

```json
{
  "appkey": "8exxxos",
  "messaging_product": "whatsapp",
  "business_phone": "185xxx99",
  "name": "otp_1",
  "category": "MARKETING",
  "language": "en_US",
  "components": [
    {
      "type": "HEADER",
      "format": "IMAGE",
      "example": {
        "header_handle": "4:ZG93bl93YS5xxxg"
      }
    },
    {
      "type": "BODY",
      "text": "hello{{1}}world{{2}}hahah",
      "example": {
        "body_text": [["BB", "CC"]]
      }
    },
    {
      "type": "FOOTER",
      "text": "I am footer"
    },
    {
      "type": "BUTTONS",
      "buttons": [
        {
          "type": "QUICK_REPLY",
          "text": "I am QR1"
        },
        {
          "type": "QUICK_REPLY",
          "text": "I am QR2"
        }
      ]
    }
  ]
}
```

- Copy optimization code

```json
{
  "appkey": "8exxxs",
  "messaging_product": "whatsapp",
  "business_phone": "185xxx99",
  "category": "MARKETING",
  "name": "mkt_cpoy_code",
  "language": "zh_CN",
  "components": [
    {
      "type": "BODY",
      "text": "hello world"
    },
    {
      "type": "BUTTONS",
      "buttons": [
        {
          "type": "COPY_CODE",
          "example": "250FF"
        }
      ]
    }
  ]
}
```

-Flow

```json
{
  "appkey": "8exxxs",
  "messaging_product": "whatsapp",
  "business_phone": "185xxx99",
  "category": "MARKETING",
  "name": "mkt_flow",
  "language": "zh_CN",
  "components": [
    {
      "type": "BODY",
      "text": "hello world"
    },
    {
      "type": "BUTTONS",
      "buttons": [
        {
          "type": "FLOW",
          "text": "Flow Demo",
          "flow_id": "1090xxxxxx438317",
          "flow_action": "navigate",
          "navigate_screen": "WELCOME_SCREEN"
        }
      ]
    }
  ]
}
```

- Simple MARKETING template
  body(application/json) parameters:

```json
{
  "appkey": "8exxxs",
  "messaging_product": "whatsapp",
  "business_phone": "185xxx99",
  "name": "otp_test",
  "category": "MARKETING",
  "language": "en",
  "components": [
    {
      "type": "BODY",
      "text": "Your code is {{1}}, please do not share with others.",
      "example": {
        "body_text": [["10086"]]
      }
    }
  ]
}
```

- Authentication - copy verification code

```json
{
  "appkey": "8exxxs",
  "messaging_product": "whatsapp",
  "business_phone": "185xxx99",
  "category": "AUTHENTICATION",
  "name": "otp_test_01",
  "language": "zh_CN",
  "components": [
    {
      "type": "BODY",
      "add_security_recommendation": true
    },
    {
      "type": "FOOTER",
      "code_expiration_minutes": 5
    },
    {
      "type": "BUTTONS",
      "buttons": [
        {
          "type": "OTP",
          "otp_type": "COPY_CODE",
          "text": "Copy Code"
        }
      ]
    }
  ]
}
```

- Identity verification - one-click auto-fill

```json
{
  "appkey": "8exxxs",
  "messaging_product": "whatsapp",
  "business_phone": "185xxx99",
  "category": "AUTHENTICATION",
  "name": "otp_test_02",
  "language": "zh_CN",
  "components": [
    {
      "type": "BODY",
      "add_security_recommendation": true
    },
    {
      "type": "FOOTER",
      "code_expiration_minutes": 5
    },
    {
      "type": "BUTTONS",
      "buttons": [
        {
          "type": "OTP",
          "otp_type": "ONE_TAP",
          "text": "Copy Code",
          "autofill_text": "Autofill2",
          "supported_apps": [
            {
              "package_name": "com.example.myapplication",
              "signature_hash": "K8a/AINcGX8"
            },
            {
              "package_name": "com.example.myapplication",
              "signature_hash": "K8a/AINcGX9"
            },
            {
              "package_name": "com.example.myapplication",
              "signature_hash": "K8a/AINcGX0"
            }
          ]
        }
      ]
    }
  ]
}
```

- Zero-touch verification templates

```json
{
  "appkey": "8exxxs",
  "messaging_product": "whatsapp",
  "business_phone": "185xxx99",
  "category": "AUTHENTICATION",
  "name": "otp_test_03",
  "language": "zh_CN",
  "components": [
    {
      "type": "BODY",
      "add_security_recommendation": true
    },
    {
      "type": "FOOTER",
      "code_expiration_minutes": 5
    },
    {
      "type": "BUTTONS",
      "buttons": [
        {
          "type": "OTP",
          "otp_type": "ZERO_TAP",
          "zero_tap_terms_accepted": true,
          "text": "Copy Code",
          "autofill_text": "Autofill",
          "supported_apps": [
            {
              "package_name": "com.example.myapplication",
              "signature_hash": "K8a/AINcGX8"
            },
            {
              "package_name": "com.example.myapplication",
              "signature_hash": "K8a/AINcGX9"
            },
            {
              "package_name": "com.example.myapplication",
              "signature_hash": "K8a/AINcGX0"
            }
          ]
        }
      ]
    }
  ]
}
```

- Carousel template example, corresponding to the carousel template example in the sending API

```json
{
  "appkey": "8exxxs",
  "messaging_product": "whatsapp",
  "business_phone": "185xxx99",
  "name": "carousel_template_media_cards_v1",
  "language": "en_US",
  "category": "marketing",
  "components": [
    {
      "type": "body",
      "text": "Rare succulents for sale! {{1}}, add these unique plants to your collection. Each of these rare succulents are {{2}} if you checkout using code {{3}}. Shop now and add some unique and beautiful plants to your collection!",
      "example": {
        "body_text": [["Pablo", "30%", "30OFF"]]
      }
    },
    {
      "type": "carousel",
      "cards": [
        {
          "components": [
            {
              "type": "header",
              "format": "image",
              "example": {
                "header_handle": [
                  "4:bWtsLmpwZWc=:aW1hZ2UvanBlZw==:--_2A:e:1740735962::"
                ]
              }
            },
            {
              "type": "body",
              "text": "Add a touch of elegance to your collection with the beautiful Aloe 'Blue Elf' succulent. Its deep blue-green leaves have a hint of pink around the edges."
            },
            {
              "type": "buttons",
              "buttons": [
                {
                  "type": "quick_reply",
                  "text": "Send me more like this!"
                },
                {
                  "type": "url",
                  "text": "Shop",
                  "url": "https://www.luckyshrub.com/rare-succulents/{{1}}",
                  "example": ["BLUE_ELF"]
                }
              ]
            }
          ]
        },
        {
          "components": [
            {
              "type": "header",
              "format": "image",
              "example": {
                "header_handle": [
                  "4:bWtsLmpwZWc=:aW1hZ2UvanBlZw==:--_2A:e:1740735962::"
                ]
              }
            },
            {
              "type": "body",
              "text": "The Crassula Buddha's Temple is sure to be a conversation starter with its tiny temple shaped leaves, intricate details, and lacy texture."
            },
            {
              "type": "buttons",
              "buttons": [
                {
                  "type": "quick_reply",
                  "text": "Send me more like this!"
                },
                {
                  "type": "url",
                  "text": "Shop",
                  "url": "https://www.luckyshrub.com/rare-succulents{{1}}",
                  "example": ["BUDDHA"]
                }
              ]
            }
          ]
        },
        {
          "components": [
            {
              "type": "header",
              "format": "image",
              "example": {
                "header_handle": [
                  "4:bWtsLmpwZWc=:aW1hZ2UvanBlZw==:--_2A:e:1740735962::"
                ]
              }
            },
            {
              "type": "body",
              "text": "The Echeveria 'Black Prince' is a stunning succulent, with near-black leaves, adorned with a hint of green around the edges, giving it its striking appearance."
            },
            {
              "type": "buttons",
              "buttons": [
                {
                  "type": "quick_reply",
                  "text": "Send me more like this!"
                },
                {
                  "type": "url",
                  "text": "Shop",
                  "url": "https://www.luckyshrub.com/rare-succulents{{1}}",
                  "example": ["BLACK_PRINCE"]
                }
              ]
            }
          ]
        }
      ]
    }
  ]
}
```

## Response parameters

| Parameter name | Type       | Description                |
| -------------- | ---------- | -------------------------- |
| code           | Integer    | result encoding            |
| data           | JsonObject | request result             |
| message        | String     | request result description |

- data JsonObject parameters:

| Parameter name | Type   | Description                                                                                                                                                                                                                                                                                                             |
| -------------- | ------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| id             | String | template id                                                                                                                                                                                                                                                                                                             |
| status         | String | Generally APPROVED, REJECTED, PENDING<br>Audit status enumeration enumeration value: <br>APPROVED: In use IN_APPEAL: Appeal filed <br>PENDING: Pending REJECTED: Rejected <br>PENDING_DELETION: Pending deletion DELETED: Deleted <br>DISABLED: Unavailable PAUSED: Temporarily disabled LIMIT_EXCEEDED: Limit exceeded |
| category       | String | Enumeration value: MARKETING,UTILITY,AUTHENTICATION                                                                                                                                                                                                                                                                     |

## Response example

### Success Example

```json
{
  "code": 0,
  "data": {
    "requestId": "d167cd24738d4e6094e0319f5a4073f7"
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

### webhook

#### Success callback

```json
{
  "code": 0,
  "message": "Request successful",
  "data": {
    "id": "239686****38311",
    "status": "APPROVED",
    "category": "MARKETING"
  },
  "requestId": "d167cd24738d4e6094e0319f5a4073f7"
}
```

#### Failure callback

```json
{
  "code": -1,
  "message": "Content in this language already exists",
  "data": [],
  "requestId": "d167cd24738d4e6094e0319f5a4073f7"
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

### Supported template languages

| language      | code  |     | language   | code |     | language         | code  |
| ------------- | ----- | --- | ---------- | ---- | --- | ---------------- | ----- |
| Afrikaans     | af    |     | Greek      | el   |     | Portuguese (BR)  | pt_BR |
| Albanian      | sq    |     | Gujarati   | gu   |     | Portuguese (POR) | pt_PT |
| Arabic        | ar    |     | Hebrew     | he   |     | Punjabi          | pa    |
| Azerbaijani   | az    |     | Hindi      | hi   |     | Romanian         | ro    |
| Bengali       | bn    |     | Hungarian  | hu   |     | Russian          | ru    |
| Bulgarian     | bg    |     | Indonesian | id   |     | Serbian          | sr    |
| Catalan       | ca    |     | Irish      | ga   |     | Slovak           | sk    |
| Chinese (CHN) | zh_CN |     | Italian    | it   |     | Slovenian        | sl    |
| Chinese (HKG) | zh_HK |     | Japanese   | ja   |     | Spanish          | es    |
| Chinese (TAI) | zh_TW |     | Kannada    | kn   |     | Spanish (ARG)    | es_AR |
| Croatian      | hr    |     | Kazakh     | kk   |     | Spanish (SPA)    | es_ES |
| Czech         | cs    |     | Korean     | ko   |     | Spanish (MEX)    | es_MX |
| Danish        | da    |     | Lao        | lo   |     | Swahili          | sw    |
| Dutch         | nl    |     | Latvian    | lv   |     | Swedish          | sv    |
| English       | en    |     | Lithuanian | lt   |     | Tamil            | ta    |
| English (UK)  | en_GB |     | Macedonian | mk   |     | Telugu           | te    |
| English (US)  | en_US |     | Malay      | ms   |     | Thai             | th    |
| Estonian      | et    |     | Marathi    | mr   |     | Turkish          | tr    |
| Filipino      | fil   |     | Norwegian  | nb   |     | Ukrainian        | uk    |
| Finnish       | fi    |     | Persian    | fa   |     | Urdu             | ur    |
| French        | fr    |     | Polish     | pl   |     | Uzbek            | uz    |
| German        | de    |     |            |      |     | Vietnamese       | vi    |
