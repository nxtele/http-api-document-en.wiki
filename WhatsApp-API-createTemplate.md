#Create message template
Create a new message template for a specified single number under the WhatsApp app. <br>
It should be noted that if you use a rich media interactive template when creating a template, you need to submit a rich media sample file at the same time. The rich media sample file is uploaded through the "Template Sample Media Upload" API interface.

- URL: `https://api2.nxcloud.com/api/wa/createTemplate`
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

| Parameter name           | Type                     | Required | Sample value | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| ------------------------ | ------------------------ | -------- | ------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| appkey                   | String                   | Yes      |              | appkey of Niu Xinyun WhatsApp application                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| **business_phone**       | String                   | Yes      | 86158xxx1795 | Merchant’s WhatsApp number list, need to include country code, such as 185xxx99                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| messaging_product        | String                   | Yes      | whatsapp     | The channel for sending messages. When applied to sending WhatsApp messages, the value must be "whatsapp"                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| category                 | String                   | Yes      | MARKETING    | Template type <br>Enumeration values: <br>"MARKETING" : "Includes promotions or offers, information updates or messages that invite customers to respond/take action. Any purpose that does not meet the utility or authentication purpose is marketing",<br>"UTILITY" : "Facilitate a specific agreed request or transaction, or provide the customer with the latest information related to an ongoing transaction, including after-sales notifications and periodic billing",<br>"AUTHENTICATION" : "Enables merchants to use one-time passwords to verify user identities, which may appear in multiple steps of the login process (such as account authentication, account retrieval, integrity challenges)" |
| language                 | String                   | Yes      | zh_CN        | Language encoding, such as zh_CN                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| name                     | String                   | Yes      |              | Template name                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| message_send_ttl_seconds | int                      | No       |              | Expiration time for template sending.<br>For authentication templates, set this parameter from 30 to 900 seconds (that is, 30 seconds to 15 minutes);<br>For transaction-related templates, set this parameter from 30 to 43200 seconds (30 seconds to 12 hours);<br>For marketing-related templates, set this parameter from 43200 to 12 hours 2592000 seconds (12 hours to 30 days)                                                                                                                                                                                                                                                                                                                             |
| components               | array[component object]  | Yes      |              | Template component                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| parameter_format         | String                   | No       |              | Variable type POSITIONAL (number)/NAMED (name) If empty, the default is POSITIONAL                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| optimization_spec        | optimization_spec Object | No       |              | Set the maximum price of the bidding message                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |

- component object parameters:

| Parameter name              | Type                 | Is it required | Description                                                                                                                                                                             |
| --------------------------- | -------------------- | -------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| type                        | string               | Required       | Component type, values include: HEADER, BODY, FOOTER, BUTTONS,CAROUSEL,CALL_PERMISSION_REQUEST,REQUEST_CONTACT_INFO                                                                     |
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

| Parameter name  | type          | whether required | description                                                                                                                                                                                                                                                                     |
| --------------- | ------------- | ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| type            | string        | Required/None    | Button type, including QUICK_REPLY, URL, PHONE_NUMBER,COPY_CODE, FLOW. <br>1. QUICK_REPLY is the quick reply button;<br>2. URL is the call-to-action url button;<br>3. PHONE_NUMBER is the call-to-action phone_number button;<br> 4. COPY_CODE Copy discount code <br> 5. FLOW |
| text            | string        | required/none    | display text of button                                                                                                                                                                                                                                                          |
| url             | string        | Required/None    | The URL configured on the call-to-action button, required only when type=URL. If it is a dynamic URL, you need to bring the suffix variable {{1}}.                                                                                                                              |
| phone_number    | string        | required/none    | The phone number configured on the call-to-action button, required only when type= PHONE_NUMBER                                                                                                                                                                                 |
| example         | array[string] | required/none    |
| otp_type        | string        | Required/None    | Verification code button type Fixed value ONE_TAP or COPY_CODE, ZERO_TAP; ONE_TAP means one-click filling COPY_CODE means copy verification code ZERO_TAP means zero-touch verification code                                                                                    |
| supported_apps  | array[string] | required/none    | one or more, up to 5 supported                                                                                                                                                                                                                                                  |
| flow_id         | string        | Required/None    | Valid when type =Flow, the unique identifier of the flow provided by WhatsApp. Process must be published                                                                                                                                                                        |
| flow_action     | string        | required/none    | has value when type =Flow, navigate or data_exchange Default: navigate                                                                                                                                                                                                          |
| navigate_screen | string        | Required/None    | Value when type =Flow, this is required only when flow_action is navigate. The first screen of the process.                                                                                                                                                                     |

- supported_apps object parameter:

| Parameter name | type   | whether required | description           |
| -------------- | ------ | ---------------- | --------------------- |
| package_name   | string | required/none    | Android package name, |
| signature_hash | string | required/none    | apply hash            |

- optimization_spec object parameters:

| Parameter name                   | type    | whether required | description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| -------------------------------- | ------- | ---------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| bid_amount                       | Integer | Required         | Maximum price per 1,000 message deliveries [minimum unit of currency (cents for USD, paisa for INR)]                                                                                                                                                                                                                                                                                                                                                                                                              |
| bid_strategy                     | string  | required         | fixed value LOWEST_COST_WITH_BID_CAP                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| bid_country_multiplier_overrides | Object  | Optional         | Destination country map to bid multiplier, set in optimization_spec. The keys are ISO 3166-1 alpha-2 country codes; each value is a multiplier applied to the bid_amount sent to that country. Countries not listed use 1.0x (unmodified bid_amount). There is a limit of 50 entries on bid_country_multiplier_overrides. Each adjustment factor must be greater than 0 and can be at most 10. The key must be a valid ISO 3166-1 alpha-2 country code (e.g. MX, IN, BR). Example values { "IN": 1.2, "MX": 0.8 } |

bid_amount Example: To set a maximum price per delivery of $0.05:
Convert to cents: $0.05 = 5 cents
Multiply by 1,000: 5 x 1,000 = 5,000

Example
The template has a bid_amount = $0.01 per 1,000 deliveries (the smallest unit of WABA currency) and has the following override rules:
"bid_country_multiplier_overrides": { "IN": 1.2, "MX": 0.8 }
Effective bids depend on where each message is sent:

| Receiving country        | Multiplier applied | Valid bid (per 1,000 messages delivered) |
| ------------------------ | -----------------: | ---------------------------------------: |
| India (IN)               |                1.2 |                       1000 x 1.2 = 1,200 |
| Mexico (MX)              |                0.8 |                         1000 x 0.8 = 800 |
| Brazil (BR) - not listed |      1.0 (default) |                       1000 x 1.0 = 1,000 |

## Request example

- Request the user for their phone number
- To make it easier to request phone numbers from WhatsApp users, there is a new button REQUEST_CONTACT_INFO that can be added to utility and marketing templates.
  If the user taps this button, their virtual contact card and WhatsApp phone number will be shared in the messaging conversation and a Contacts webhook will be triggered containing the user's phone number and virtual contact card (vcard).
  If you use the Contacts feature, their phone number will also be automatically added to your Contacts
  The "Request Contact" button is not customizable, so you don't need to add any other parameter values when sending the template.
  This button cannot be mixed with other buttons, and the fixed value of buttons.text=Share Contact Info
  body(application/json) parameters:

```json
{
  "appkey": "xxx",
  "business_phone": "xxx",
  "messaging_product": "whatsapp",
  "category": "MARKETING",
  "name": "provide_info",
  "language": "en",
  "components": [
    {
      "type": "BODY",
      "text": "Please provide your phone number so we can continue our conversation."
    },
    {
      "type": "BUTTONS",
      "buttons": [
        {
          "type": "REQUEST_CONTACT_INFO"
        }
      ]
    }
  ]
}
```

- Normal text template
  body(application/json) parameters:

```json
{
  "appkey": "xxx",
  "messaging_product": "whatsapp",
  "business_phone": "xxx",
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
  "appkey": "xxx",
  "messaging_product": "whatsapp",
  "business_phone": "xxx",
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
  "appkey": "xxx",
  "messaging_product": "whatsapp",
  "business_phone": "xxx",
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

- Custom named parameters (body)

```json
{
  "appkey": "xxx",
  "messaging_product": "whatsapp",
  "business_phone": "xxx",
  "category": "UTILITY",
  "name": "auth_param_next",
  "language": "en",
  "parameter_format": "NAMED",
  "components": [
    {
      "text": "Hello, my homeie {{name}}, nice to see you again, today is {{week}}, how busy and happy",
      "type": "BODY",
      "example": {
        "body_text_named_params": [
          {
            "param_name": "name",
            "example": "jack"
          },
          {
            "param_name": "week",
            "example": "Monday"
          }
        ]
      }
    }
  ]
}
```

- Custom named parameters (header & body)

```json
{
  "appkey": "xxx",
  "messaging_product": "whatsapp",
  "business_phone": "xxx",
  "category": "UTILITY",
  "name": "xxx",
  "language": "en",
  "parameter_format": "NAMED",
  "components": [
    {
      "text": "Hello, my homeie {{name}}, nice to see you again, today is {{week}}, how busy and happy",
      "type": "BODY",
      "example": {
        "body_text_named_params": [
          {
            "param_name": "name",
            "example": "jack"
          },
          {
            "param_name": "week",
            "example": "Monday"
          }
        ]
      }
    },
    {
      "type": "HEADER",
      "format": "TEXT",
      "text": "Our new sale starts {{sale_start_date}}! and next",
      "example": {
        "header_text_named_params": [
          {
            "param_name": "sale_start_date",
            "example": "December 1st"
          }
        ]
      }
    }
  ]
}
```

- Copy the discount code [coupon code]

```json
{
  "appkey": "xxx",
  "messaging_product": "whatsapp",
  "business_phone": "xxx",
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

- Limited time offer template

```json
{
  "appkey": "xxx",
  "business_phone": "xxx",
  "messaging_product": "whatsapp",
  "name": "limited_time_offer_caribbean_pkg_2023",
  "language": "en_US",
  "category": "MARKETING",
  "components": [
    {
      "type": "limited_time_offer",
      "limited_time_offer": {
        "text": "Expiring offer!",
        "has_expiration": true
      }
    },
    {
      "type": "body",
      "text": "Good news, {{1}}! Use code {{2}} to get 25% off all Caribbean Destination packages!",
      "example": {
        "body_text": [["Pablo", "CARIBE25"]]
      }
    },
    {
      "type": "buttons",
      "buttons": [
        {
          "type": "copy_code",
          "example": "CARIBE25"
        },
        {
          "type": "url",
          "text": "Book now!",
          "url": "https://awesomedestinations.com/offers?code={{1}}",
          "example": ["https://awesomedestinations.com/offers?ref=n3mtql"]
        }
      ]
    }
  ]
}
```

-Flow

```json
{
  "appkey": "xxx",
  "messaging_product": "whatsapp",
  "business_phone": "xxx",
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

- Location header template
  The location header appears at the top of the template as a universal map that can be used to track orders, update shipping information, request rides, locate physical stores, and more. When an app user taps the location header, the user's default Maps app opens and loads the specified location. Send a template message and the system will specify the location.

```json
{
  "appkey": "xxx",
  "messaging_product": "whatsapp",
  "business_phone": "xxx",
  "category": "UTILITY",
  "name": "location",
  "language": "en",
  "components": [
    {
      "text": "Hello,my homeie ,this is my postition",
      "type": "BODY"
    },
    {
      "type": "header",
      "format": "location"
    }
  ]
}
```

- Simple MARKETING template
  body(application/json) parameters:

```json
{
  "appkey": "xxx",
  "messaging_product": "whatsapp",
  "business_phone": "xxx",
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
  "appkey": "xxx",
  "messaging_product": "whatsapp",
  "business_phone": "xxx",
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
          "otp_type": "COPY_CODE"
        }
      ]
    }
  ]
}
```

- Identity verification - one-click auto-fill

```json
{
  "appkey": "xxx",
  "messaging_product": "whatsapp",
  "business_phone": "xxx",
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
  "appkey": "xxx",
  "messaging_product": "whatsapp",
  "business_phone": "xxx",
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
          "supported_apps": [
            {
              "package_name": "com.example.myapplication",
              "signature_hash": "K8a/AINcGX8"
            },
            {
              "package_name": "com.example.myapplication",
              "signature_hash": "K8a/AINcGX9"
            }
          ]
        }
      ]
    }
  ]
}
```

- Create dynamic URLs

```json
{
  "appkey": "xxx",
  "messaging_product": "whatsapp",
  "business_phone": "xxx",
  "name": "website_url_demo",
  "category": "UTILITY",
  "language": "en",
  "components": [
    {
      "type": "body",
      "text": "Hello, this is website url demo."
    },
    {
      "type": "buttons",
      "buttons": [
        {
          "type": "URL",
          "text": "Visit website",
          "url": "https://www.nxcloud.com?data={{1}}",
          "example": ["9090"]
        }
      ]
    }
  ]
}
```

- Create dynamic URLs

```json
{
  "appkey": "xxx",
  "messaging_product": "whatsapp",
  "business_phone": "xxx",
  "name": "website_url_demo",
  "category": "UTILITY",
  "language": "en",
  "components": [
    {
      "type": "body",
      "text": "Hello, this is website url demo."
    },
    {
      "type": "buttons",
      "buttons": [
        {
          "type": "URL",
          "text": "Visit website to me",
          "url": "https://www.nxcloud.com/"
        },
        {
          "type": "URL",
          "text": "Visit website",
          "url": "https://www.nxcloud.com/{{1}}",
          "example": ["login"]
        }
      ]
    }
  ]
}
```

- Make calls [evoke WhatsApp out-of-app calling software]

```json
{
  "appkey": "xxx",
  "messaging_product": "whatsapp",
  "business_phone": "xxx",
  "name": "call_demo",
  "category": "UTILITY",
  "language": "en",
  "components": [
    {
      "type": "body",
      "text": "Hello, this is call me demo."
    },
    {
      "type": "buttons",
      "buttons": [
        {
          "type": "PHONE_NUMBER",
          "text": "call me",
          "phone_number": "13320xxx6"
        }
      ]
    }
  ]
}
```

- Call via Whatsapp [WhatsApp In-App Call]

```json
{
  "appkey": "xxx",
  "messaging_product": "whatsapp",
  "business_phone": "xxx",
  "name": "whatsapp_phone_ttl",
  "category": "MARKETING",
  "language": "en",
  "components": [
    {
      "text": "Hello, this is call by whatsapp demo.",
      "type": "BODY"
    },
    {
      "buttons": [
        {
          "text": "Call on WhatsApp",
          "type": "VOICE_CALL"
        }
      ],
      "type": "BUTTONS"
    }
  ]
}
```

## Call permission application

```json
{
  "appkey": "xxx",
  "messaging_product": "whatsapp",
  "business_phone": "xxx",
  "name": "call_permission",
  "category": "MARKETING",
  "language": "en",
  "components": [
    {
      "text": "Would you like to receive a call from one of our representatives?",
      "type": "BODY"
    },
    {
      "type": "CALL_PERMISSION_REQUEST"
    }
  ]
}
```

- Android deep linking

```json
{
  "components": [
    {
      "type": "BODY",
      "text": "Test app id"
    },
    {
      "buttons": [
        {
          "type": "URL",
          "url": "https://xxx",
          "app_deep_link": {
            "android_deep_link": "website://xxx",
            "meta_app_id": 12345678909234892
          },
          "text": "Learn More"
        }
      ],
      "type": "BUTTONS"
    }
  ],
  "messaging_product": "whatsapp",
  "language": "en",
  "business_phone": "xxx",
  "name": "tuuur",
  "appkey": "xxx",
  "category": "MARKETING"
}
```

- Carousel template example, corresponding to the carousel template example in the sending API

```json
{
  "appkey": "xxx",
  "messaging_product": "whatsapp",
  "business_phone": "xxx",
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

- Bidding message template

1. Set the maximum bid (max-price) when creating the template.
2. When sending messages, you can further refine the maximum bid per message by adding a maximum bid multiplier (per_message_bid_multiplier, optional).
3. Remove the maximum bid: Once the maximum bid is set, it cannot be removed. To be billed at the platform's quoted rate, create a new template without a maximum bid.
   body(application/json) parameters:

```json
{
  "appkey": "xxx",
  "business_phone": "xxx",
  "messaging_product": "whatsapp",
  "category": "MARKETING",
  "name": "bid_spec",
  "language": "en",
  "components": [
    {
      "type": "BODY",
      "text": "what is your answer?"
    },
    {
      "type": "HEADER",
      "text": "this is my question",
      "format": "TEXT"
    },
    {
      "type": "FOOTER",
      "text": "thank you faceback"
    },
    {
      "type": "BUTTONS",
      "buttons": [
        {
          "type": "QUICK_REPLY",
          "text": "happy answer"
        }
      ]
    }
  ],
  "optimization_spec": {
    "bid_amount": 86000,
    "bid_strategy": "LOWEST_COST_WITH_BID_CAP",
    "bid_country_multiplier_overrides": { "IN": 1.2, "MX": 0.8 }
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

| Parameter name | Type   | Description                                                                                                                                                                                                                                                                                                             |
| -------------- | ------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| id             | String | template id                                                                                                                                                                                                                                                                                                             |
| status         | String | Generally APPROVED, REJECTED, PENDING<br>Audit status enumeration enumeration value: <br>APPROVED: In use IN_APPEAL: Appeal filed <br>PENDING: Pending REJECTED: Rejected <br>PENDING_DELETION: Pending deletion DELETED: Deleted <br>DISABLED: Unavailable PAUSED: Temporarily disabled LIMIT_EXCEEDED: Limit exceeded |
| category       | String | Enumeration value: MARKETING,UTILITY,AUTHENTICATION                                                                                                                                                                                                                                                                     |

Template status update event webhook.event. Values can be:
APPROVED — Indicates that the template has been approved and can now be sent in the template message.
ARCHIVED — Indicates that the template is archived because it is no longer used. Archived template reservations will be deleted after 28 days unless unarchived.
UNARCHIVED — Indicates that the template has been unarchived and restored to its previous state.
DELETED — Indicates that the template has been deleted.
DISABLED — Indicates that the template has been disabled due to user feedback.
FLAGGED — Indicates that the template has received negative feedback and is at risk of being banned.
IN_APPEAL — Indicates that the template is in the appeals process.
LIMIT_EXCEEDED — Indicates that the WhatsApp Business business account template has reached its template limit.
LOCKED — Indicates that the template is locked and cannot be edited.
PAUSED — Indicates that the template has been paused.
PENDING — Indicates that the template is undergoing template review.
REINSTATED — Indicates that the template is no longer marked or disabled and can be sent via template messages again.
PENDING_DELETION — Indicates that the template has been deleted via WhatsApp admin tool.
REJECTED — Indicates that the template has been rejected. You can edit a template to resubmit it for template review, or appeal a template that fails review.

## Response example

### Success Example

```json
{
  "code": 0,
  "data": {
    "id": "3160xxxxxxx3536",
    "category": "MARKETING",
    "status": "APPROVED"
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
