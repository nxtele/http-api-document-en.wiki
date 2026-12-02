# Send Viber message

Initiate Viber number messaging service via API

- URL：`https://api2.nxcloud.com/api/viber/mt`
- Method：`POST`
- Content-Type：`application/json`
- Authentication required: `Yes`

## Authentication

For authentication rules, please refer to: [API Interface Call Agreement](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics)

## Request parameters

### Header parameters

| Parameter | **Type** | Required | Example                          | Description                                                                                                                              |
| --------- | -------- | -------- | -------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| accessKey | String   | Yes      | fme2na3kdi3ki                    | User identity key                                                                                                                        |
| ts        | String   | Yes      | 1655710885431                    | The timestamp of the current request (in milliseconds). The Niuxin server allows a maximum time error of 60 seconds for client requests. |
| bizType   | String   | Yes      | 7                                | Viber business type, take the fixed value "7"                                                                                            |
| action    | String   | Yes      | mt                               | Viber business operation, take the fixed value "mt"                                                                                      |
| sign      | String   | Yes      | 6e9506557d1f289501d333ee2c365826 | API input parameter signature, [signature algorithm](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics)                |

### Body parameters:

| Parameter    | Type       | Required | Example                                  | Description                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| ------------ | ---------- | -------- | ---------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| appkey       | String     | Yes      | pem28kje                                 | Application AppKey                                                                                                                                                                                                                                                                                                                                                                                                                              |
| phone        | String     | Yes      | 86158xxxx1795                            | The Viber number of the message recipient, which must include the country code. For example, 86158xxxx1795                                                                                                                                                                                                                                                                                                                                      |
| functionType | String     | Yes      | text                                     | Viber message function types. Messages support sending the following function types:<br> 1. `text` Text<br> 2. `image` Image<br> 3. `text_image` Text + Image<br> 4. `text_image_button` Text + Image + Button<br> 5. `text_button` Text + Button<br> 6. `file` File <br> 7. `video` Video <br> 8. `video_text` Video + Text<br>9. `video_text_button` Video + Text + Button<br>10. `list` Quick Replies<br>11. `carousel` Carousel message<br> |
| messageData  | JsonObject | Yes      | [See Request Example](#request-examples) | Viber Message Body Parameters                                                                                                                                                                                                                                                                                                                                                                                                                   |

#### Message function types

1. text：

- [See text request example](#example-of-a-text-request)
- messageData parameter:

| Parameter      | Type       | Required | Example                              | Description                                                                                                                                                                                                                                        |
| -------------- | ---------- | -------- | ------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| rateType       | String     | Yes      | TransactionalTemplate                | Available billing types (`TransactionalTemplate` (Transactional Template Type)/`Session` (Session Type)/`OtpTemplate` (OTP Template Type)/`Promotional` (Promotional Type))                                                                        |
| text           | String     | No       | Your code is 989724.                 | Text message content (required when the billing type is `Session`/`Promotional`; maximum length: 1000 characters)                                                                                                                                  |
| templateId     | String     | No       | c2cdc028-a48b-4187-bbaf-3aaa137b6e23 | Template ID (required for `TransactionalTemplate` and `OtpTemplate`). For `OtpTemplate`, use an ID from the [OTP template notes](#otp-template-notes).                                                                                             |
| templateParams | JsonObject | No       | {"pin":"123456"}                     | Template parameters. The maximum length of a single parameter value in a transaction template is 125 characters. Only text is allowed, and URLs are not permitted. Parameters are passed according to the definition in the built-in OTP template. |
| templateLang   | String     | No       | en                                   | Template Language (Required when the billing type is `TransactionalTemplate`/`OtpTemplate`) - [See OTP Template Language Instructions](#otp-template-language-notes)                                                                               |

> For transactional templates, please use [`TransactionalTemplate`](#template-notes); for regular text, please use `Promotional`.

---

2. image：

- [See image request example](#example-of-an-image-request)
- messageData parameter:

| Parameter   | Type   | Required | Example             | Description                                                                                                          |
| ----------- | ------ | -------- | ------------------- | -------------------------------------------------------------------------------------------------------------------- |
| rateType    | String | Yes      | Promotional         | Available billing types (`Promotional`/`Session`)                                                                    |
| image       | String | Yes      | https://\*\*\*.jpeg | Image or GIF link                                                                                                    |
| imageFormat | String | No       | gif                 | Image format: `img` (static image)/`gif` (animated GIF). If not specified, it will be processed as `img` by default. |

---

3. text_image：

- [See text_image request example](#text_image-request-example)
- messageData parameter:

| Parameter   | Type   | Required | Example                        | Description                                         |
| ----------- | ------ | -------- | ------------------------------ | --------------------------------------------------- |
| rateType    | String | Yes      | Promotional                    | Available billing types (`Promotional`)             |
| text        | String | Yes      | Your code is 989724.           | Text Message Content                                |
| image       | String | Yes      | https://\*\*\*.jpeg            | Image or GIF link                                   |
| imageFormat | String | No       | gif                            | Image format: `img`/`gif`                           |
| imageAction | String | No       | https://www.example.com/detail | Image click-through link, only HTTP/HTTPS supported |

---

4. text_image_button：

- [See text_image_button request example](#text_image_button-request-example)
- messageData parameter:

| Parameter   | Type   | Required | Example                        | Description                                         |
| ----------- | ------ | -------- | ------------------------------ | --------------------------------------------------- |
| rateType    | String | Yes      | Promotional                    | Available billing types (`Promotional`)             |
| text        | String | Yes      | Your code is 989724.           | Text Message Content                                |
| image       | String | Yes      | https://\*\*\*.jpeg            | Image or GIF link                                   |
| imageFormat | String | No       | img                            | Image format: `img`/`gif`                           |
| imageAction | String | No       | https://www.example.com/detail | Image click-through link, only HTTP/HTTPS supported |
| buttonText  | String | Yes      | Click me                       | Button title.                                       |
| buttonLink  | String | Yes      | `http://www.viber.com`         | Button URL                                          |

> The click links for images and buttons can be configured using `imageAction` and `buttonLink` respectively.

---

5. text_button：

- [See text_button request example](#text_button-request-example)
- messageData parameter:

| Parameter  | Type   | Required | Example                | Description                             |
| ---------- | ------ | -------- | ---------------------- | --------------------------------------- |
| rateType   | String | Yes      | Promotional            | Available billing types (`Promotional`) |
| text       | String | Yes      | Your code is 989724.   | Text Message Content                    |
| buttonText | String | Yes      | Click me               | Button title.                           |
| buttonLink | String | Yes      | `http://www.viber.com` | Button URL                              |

---

6. file：

- [See file request example](#example-of-a-file-request)
- messageData parameter:

| Parameter | Type   | Required | Example            | Description                                                              |
| --------- | ------ | -------- | ------------------ | ------------------------------------------------------------------------ |
| rateType  | String | Yes      | Transactional      | Available billing types (`Transactional`/`Session`)                      |
| fileName  | String | Yes      | fileName.pdf       | File name, maximum length 25 characters                                  |
| fileLink  | String | Yes      | https://\*\*\*.pdf | Link to Files                                                            |
| fileType  | String | Yes      | pdf                | File type ([Refer to the list of supported file types](#file-type-list)) |

---

7. video：

- [See video request example](#video-request-example)
- messageData parameter:

| Parameter | Type   | Required | Example             | Description                                        |
| --------- | ------ | -------- | ------------------- | -------------------------------------------------- |
| rateType  | String | Yes      | Promotional         | Available billing types (`Promotional`)            |
| thumbnail | String | Yes      | https://\*\*\*.jpeg | The video thumbnail                                |
| videoLink | String | Yes      | https://\*\*\*.mp4  | Video links                                        |
| videoSize | Number | Yes      | 1024                | Video file size (in bytes, cannot exceed 200MB)    |
| duration  | Number | Yes      | 10                  | Video duration (unit: seconds, cannot exceed 600s) |

---

8. video_text：

- [See video_text request example](#video--text-request-example)
- messageData parameter:

| Parameter | Type   | Required | Example              | Description                                        |
| --------- | ------ | -------- | -------------------- | -------------------------------------------------- |
| rateType  | String | Yes      | Promotional          | Available billing types (`Promotional`)            |
| thumbnail | String | Yes      | https://\*\*\*.jpeg  | The video thumbnail                                |
| videoLink | String | Yes      | https://\*\*\*.mp4   | Video links                                        |
| videoSize | Number | Yes      | 1024                 | Video file size (in bytes, cannot exceed 200MB)    |
| duration  | Number | Yes      | 10                   | Video duration (unit: seconds, cannot exceed 600s) |
| text      | String | Yes      | Your code is 989724. | Text Message Content                               |

---

9. video_text_button：

- [See video_text_button request example](#video--text--button-request-example)
- messageData parameter:

| Parameter  | Type   | Required | Example                        | Description                                                                                                 |
| ---------- | ------ | -------- | ------------------------------ | ----------------------------------------------------------------------------------------------------------- |
| rateType   | String | Yes      | Promotional                    | Available billing types (`Promotional`)                                                                     |
| thumbnail  | String | Yes      | https://\*\*\*.jpeg            | The video thumbnail                                                                                         |
| videoLink  | String | Yes      | https://\*\*\*.mp4             | Video links                                                                                                 |
| videoSize  | Number | Yes      | 1024                           | Video file size (in bytes, cannot exceed 200MB)                                                             |
| duration   | Number | Yes      | 10                             | Video duration (unit: seconds, cannot exceed 600s)                                                          |
| text       | String | Yes      | Your code is 989724.           | Text Message Content                                                                                        |
| buttonText | String | Yes      | Click me                       | Button title.                                                                                               |
| buttonLink | String | No       | https://www.example.com/detail | Standalone button link, only supports HTTP/HTTPS; if not provided, clicking the button will play the video. |

---

10. list：

- [See List Request Example](#list-request-example)
- messageData parameter:

| Parameter         | Type    | Required | Example                            | Description                                                                           |
| ----------------- | ------- | -------- | ---------------------------------- | ------------------------------------------------------------------------------------- |
| rateType          | String  | Yes      | Session                            | Available billing types (`Transactional`/`Session`)                                   |
| text              | String  | Yes      | Please select a string of numbers. | Q&A text (maximum length 1000 characters)                                             |
| surveyOptions     | List    | Yes      | ["123","456"]                      | Set of optional replies (length 2–10, each option 1–50 characters long)               |
| listMessageUiType | Integer | No       | 2                                  | Display style: `1` Radio Buttons/`2` Buttons; `1` is used by default if not specified |

---

11. carousel：

- [See carousel request example](#carousel-request-example)
- messageData parameter:

| Parameter     | Type   | Required | Example                                                                                      | Description                                                           |
| ------------- | ------ | -------- | -------------------------------------------------------------------------------------------- | --------------------------------------------------------------------- |
| rateType      | String | Yes      | Promotional                                                                                  | Available billing types (`Promotional`)                               |
| text          | String | Yes      | Text Content                                                                                 | Message text (maximum length 1000 characters, recommended length 200) |
| carouselItems | List   | Yes      | [View the CarouselItem object structure of the collection element](#carouselitem-parameters) | Carousel Item Collection (2–5 items)                                  |

---

<a id="carouselitem-parameters"></a>

- #### CarouselItem Parameters:
  | Parameter       | Type   | Required | Example                                            | Description                                                                        |
  | --------------- | ------ | -------- | -------------------------------------------------- | ---------------------------------------------------------------------------------- |
  | title           | String | Yes      | This is the title of a carousel item               | Carousel Item Title (2–38 characters)                                              |
  | imageUrl        | String | Yes      | http://deff.com/qwdqd.png                          | Carousel item display image (image must be png/jpg/jpeg, recommended size 215x185) |
  | primaryButton   | Object | Yes      | [View Button Object Structure](#button-parameters) | Button Primary                                                                     |
  | secondaryButton | Object | No       | [View Button Object Structure](#button-parameters) | Secondary button. This field is not output in the request if not passed.           |

<a id="button-parameters"></a>

- #### Button Parameters:
  | Parameter | Type   | Required | Example                | Description                                                                                    |
  | --------- | ------ | -------- | ---------------------- | ---------------------------------------------------------------------------------------------- |
  | label     | String | Yes      | This is a button copy. | Button text (maximum 10 characters in primaryButton, maximum 12 characters in secondaryButton) |
  | actionUrl | String | Yes      | http://www.xxxx.com    | URL triggered by button                                                                        |

## Request examples

### Example of a text request

Body (`application/json`) parameters:

```json
{
  "appkey": "TexxxP6",
  "phone": "791xxxxx730",
  "functionType": "text",
  "messageData": {
    "rateType": "TransactionalTemplate",
    "templateId": "0aac888f-2ee2-4112-xxx-xxx",
    "templateParams": {
      "pin": "011008"
    },
    "templateLang": "en"
  }
}
```

### Example of an image request

Body (`application/json`) parameters:

```json
{
  "appkey": "TexxxP6",
  "phone": "791xxxxx730",
  "functionType": "image",
  "messageData": {
    "rateType": "Promotional",
    "image": "https://***.gif",
    "imageFormat": "gif"
  }
}
```

### text_image request example

Body (`application/json`) parameters:

```json
{
  "appkey": "TexxxP6",
  "phone": "791xxxxx730",
  "functionType": "text_image",
  "messageData": {
    "rateType": "Promotional",
    "text": "Your code is 989724.",
    "image": "https://***.jpeg",
    "imageAction": "https://www.example.com/detail"
  }
}
```

### text_image_button request example

Body (`application/json`) parameters:

```json
{
  "appkey": "TexxxP6",
  "phone": "791xxxxx730",
  "functionType": "text_image_button",
  "messageData": {
    "rateType": "Promotional",
    "text": "Your code is 989724.",
    "image": "https://***.jpeg",
    "imageFormat": "img",
    "imageAction": "https://www.example.com/detail",
    "buttonText": "Click me",
    "buttonLink": "http://www.viber.com"
  }
}
```

### text_button request example

Body (`application/json`) parameters:

```json
{
  "appkey": "TexxxP6",
  "phone": "791xxxxx730",
  "functionType": "text_button",
  "messageData": {
    "rateType": "Promotional",
    "text": "Your code is 989724.",
    "buttonText": "Click me",
    "buttonLink": "http://www.viber.com"
  }
}
```

### Example of a file request

Body (`application/json`) parameters:

```json
{
  "appkey": "TexxxP6",
  "phone": "791xxxxx730",
  "functionType": "file",
  "messageData": {
    "rateType": "Transactional",
    "fileType": "pdf",
    "fileName": "fileName.pdf",
    "fileLink": "https://***.pdf"
  }
}
```

### Video request example

Body (`application/json`) parameters:

```json
{
  "appkey": "TexxxP6",
  "phone": "791xxxxx730",
  "functionType": "video",
  "messageData": {
    "rateType": "Promotional",
    "thumbnail": "https://***.jpeg",
    "videoSize": 882472,
    "duration": 15,
    "videoLink": "https://***.mp4"
  }
}
```

### Video + text request example

Body (`application/json`) parameters:

```json
{
  "appkey": "TexxxP6",
  "phone": "791xxxxx730",
  "functionType": "video_text",
  "messageData": {
    "rateType": "Promotional",
    "thumbnail": "https://***.jpeg",
    "videoSize": 882472,
    "duration": 15,
    "videoLink": "https://***.mp4",
    "text": "Your code is 989724."
  }
}
```

### Video + text + button request example

Body (`application/json`) parameters:

```json
{
  "appkey": "TexxxP6",
  "phone": "791xxxxx730",
  "functionType": "video_text_button",
  "messageData": {
    "rateType": "Promotional",
    "thumbnail": "https://***.jpeg",
    "videoSize": 882472,
    "duration": 15,
    "videoLink": "https://***.mp4",
    "text": "Your code is 989724.",
    "buttonText": "button text",
    "buttonLink": "https://www.example.com/detail"
  }
}
```

### List request example

Body (`application/json`) parameters:

```json
{
  "appkey": "TexxxP6",
  "phone": "791xxxxx730",
  "functionType": "list",
  "messageData": {
    "rateType": "Session",
    "surveyOptions": ["123", "456"],
    "listMessageUiType": 2,
    "text": "Please select a string of numbers"
  }
}
```

### Carousel request example

Body (`application/json`) parameters:

```json
{
  "appkey": "TexxxP6",
  "phone": "791xxxxx730",
  "functionType": "carousel",
  "messageData": {
    "rateType": "Promotional",
    "text": "Message text",
    "carouselItems": [
      {
        "title": "Title 1",
        "imageUrl": "http://xxxx.png",
        "primaryButton": {
          "label": "Button 1 label",
          "actionUrl": "https://www.xxx.com"
        }
      },
      {
        "title": "Title 2",
        "imageUrl": "https://example.com/images/sum.jpg",
        "primaryButton": {
          "label": "Button 1 label",
          "actionUrl": "https://www.xxx.com"
        },
        "secondaryButton": {
          "label": "Button 2 label",
          "actionUrl": "https://www.xxxx.com/"
        }
      }
    ]
  }
}
```

## Response examples

### Success example

```json
{
  "code": 0,
  "message": "Success",
  "data": {
    "requestId": "b81e8e9fcbbb422a813863e903de94bd"
  },
  "traceId": "77f8709b545f4fee93fd7f098be9df04"
}
```

### Failure example

```json
{
  "code": -1,
  "message": "Failure",
  "traceId": "77f8709b545f4fee93fd7f098be9df04"
}
```

<a name="xymsm"></a>

## Response codes

| code      | message                                             | Resolution                                                                                                |
| --------- | --------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| 0         | Success                                             |
| -1        | Failure                                             | Contact technical support to diagnose the issue.                                                          |
| 1000~100X | Authentication failed                               | See API authentication.                                                                                   |
| 1100      | Customer does not exist / Status is unavailable     | Account status is abnormal; contact your account representative.                                          |
| 1102      | Insufficient balance                                | Balance is insufficient; contact your account representative to add funds.                                |
| 9000      | Request parameter error                             | Parameters are missing or malformed; check the request.                                                   |
| 9001      | System business error                               | System business error; contact technical support.                                                         |
| 9002      | Phone number error                                  | Invalid number; verify the number.                                                                        |
| 9003      | Customer APP does not exist / Status is unavailable | Application status is abnormal; contact your account representative about application setup or disabling. |
| 9004      | Destination not enabled on your rate plan.          | Application rate plan is missing; contact your account representative.                                    |
| 9005      | Missing customer APP routes                         | Application route is missing; contact technical support.                                                  |
| 9011      | Customer APP quotation currency error               | Incorrect rate-plan currency; contact technical support.                                                  |
| 9999      | Unknown error                                       | Contact technical support to diagnose the issue.                                                          |

## Appendix

## Image and GIF notes

1. `imageFormat` can be `img` or `gif`. Specify `gif` explicitly to display GIF animation.
2. `imageAction` sets a separate image click URL; buttons still use `buttonLink`.
3. Use HTTPS URLs with the correct file extension.

## File type list

| File Type   | File Formats                                                  | Max File Size |
| ----------- | ------------------------------------------------------------- | ------------- |
| Documents   | .doc, .docx, .rtf, .dot, .dotx, .odt ,odf, .fodt, .txt, .info | 200MB         |
| PDF         | .pdf, .xps, .pdax, .eps                                       | 200MB         |
| Spreadsheet | .xls, .xlsx, .ods, .fods, .csv, .xlsm, .xltx                  | 200MB         |

For a `.doc` file, set `fileType` to `doc`; for a `.xls` file, set it to `xls`.

## Template notes

1. Create and obtain approval for a [Viber template](https://github.com/nxtele/http-api-document-en/wiki/viber--Viber-template) before sending new transactional text.
2. Set `rateType=TransactionalTemplate` when sending.
3. `templateId` and `templateLang` are required. `templateParams` must match the approved template variables. Each value is limited to 125 characters of text and cannot contain a URL.
4. Use `rateType=Promotional` for ordinary text.

## Session notes

1. Opening a session

- When an end user initiates a conversation, sending a session message opens a 24-hour session window.

2. Session limits

- Without a reply from the end user, you may send at most 10 consecutive session messages.
- A single session may contain up to 60 messages to the user.
- The session ends after 60 messages. If the user replies, sending another session message starts a new session.

3. Session billing

- The first session message that opens a session is billed as `Session`; subsequent `Session` messages in that session are not billed.
- Session messages sent without an open session are billed as `Promotional`.

## OTP template notes

| Template ID | Template parameters (types in parentheses)                       | English template example                                                                                                                                                               |
| ----------- | ---------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1           | pin(String)                                                      | Your code is {{pin}}. Please don't share your code with ANYONE. We'll never call or message you and ask for it.                                                                        |
| 2           | pin(String)                                                      | Your code is {{pin}}. It's valid for 5 minutes. Please don't share your code with ANYONE. We'll never call or message you and ask for it                                               |
| 3           | pin(String)、 businessPlatformName(String)                       | {{business_platform_name}}: Your code is {{pin}}. Please don't share your code with ANYONE. We'll never call or message you and ask for it                                             |
| 4           | pin(String)、codeValidityTime(int)                               | Your code is {{pin}}. It's valid for {{code_validity_time}} minutes. Please don't share your code with ANYONE. We'll never call or message you and ask for it.                         |
| 5           | pin(String)、pinType(String)、codeValidityTime(int)              | Your {{pin_type}} code is {{pin}}. It's valid for {{code_validity_time}} minutes. Please don't share your code with ANYONE. We'll never call or message you and ask for it.            |
| 6           | pin(String)、businessPlatformName(String)、codeValidityTime(int) | Your {{business_platform_name}} code is {{pin}}. It's valid for {{code_validity_time}} hours. Please don't share your code with ANYONE. We'll never call or message you and ask for it |
| 7           | pin(String)、pinType(String)                                     | Your {{pin_type}} code is {{pin}}. Please don't share your code with ANYONE. We'll never call or message you and ask for it                                                            |
| 8           | pin(String)、businessPlatformActionName(String)                  | Your one-time password for {{business_platform_action_name}} is {{pin}}. Please don't share your code with ANYONE. We'll never call or message you and ask for it.                     |
| 9           | pin(String)、businessPlatformName(String)、codeReason(String)    | {{business_platform_name}}: Your code is {{pin}}. You got this code because {{code_reason}}. Please don't share your code with ANYONE. We'll never call or message you and ask for it. |

## OTP template language notes

| Language             | Template language parameter value |
| -------------------- | --------------------------------- |
| Englis               | en                                |
| Arabic               | ar                                |
| Bulgarian            | bg                                |
| Croatian             | hr                                |
| Czech                | cs                                |
| Danish               | da                                |
| German               | de                                |
| Greek                | el                                |
| Spanish              | es                                |
| Finnish              | fi                                |
| French               | fr                                |
| Hebrew               | he                                |
| Burmese              | my                                |
| Hungarian            | hu                                |
| Indonesian           | id                                |
| Italian              | it                                |
| Norwegian            | nb                                |
| Dutch                | nl                                |
| Polish               | pl                                |
| Portuguese(Portugal) | pt                                |
| Portuguese (Brazil)  | br                                |
| Romanian             | ro                                |
| Russian              | ru                                |
| Slovak               | sk                                |
| Serbian              | sr                                |
| Swedish              | sv                                |
| Thai                 | th                                |
| Turkish              | tr                                |
| Ukrainian            | uk                                |
| Vietnamese           | vi                                |
| Persian              | fa                                |
| Belarusian           | be                                |
| Japanese             | ja                                |
