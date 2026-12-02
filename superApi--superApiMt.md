# Super API Multichannel Message Sending

Send messages across multiple channels through the API ([currently supported channels: SMS, VIBER](#message-types-supported-by-channel))

- URL:`https://api.nxcloud.com/v1/message/mt`
- Method:`POST`
- Content-Type:`application/json`
- Authentication required: `Yes`

## Authentication

For authentication rules, see [API calling conventions](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics)

## Request parameters

### Header parameters:

| **Parameter** | **Type** | **Required** | **Example**                      | **Description**                                                                                                       |
| ------------- | -------- | ------------ | -------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| accessKey     | String   | Yes          | fme2na3kdi3ki                    | User identity key                                                                                                     |
| ts            | String   | Yes          | 1655710885431                    | Current timestamp in milliseconds; the server accepts at most 60 seconds of clock difference                          |
| bizType       | String   | Yes          | 8                                | Super API business type; fixed value `8`                                                                              |
| action        | String   | Yes          | mt                               | Super API action; fixed value `mt`                                                                                    |
| sign          | String   | Yes          | 6e9506557d1f289501d333ee2c365826 | API request signature; see [signature algorithm](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics) |

### Body parameters:

| Parameter | Type       | Required | Example                                   | Description                                                                                                                                            |
| --------- | ---------- | -------- | ----------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| appkey    | String     | Yes      | pem28kje                                  | Application appkey                                                                                                                                     |
| phones    | Array      | Yes      | ['86158xxxx1795','86158xxxx1796']         | Recipient numbers including country code, for example `86158xxxx1795` (up to 2,000 numbers per batch)                                                  |
| message   | JsonObject | Yes      | [See request examples](#request-examples) | Supported message types:<br> 1. `Text` Text message<br> 2. `Media` Media message<br> 3. `Choice` Button choice message<br> 4. `Card` Card message <br> |
| webhook   | String     | No       | https://xxxx.com                          | Customer callback URL                                                                                                                                  |
| priority  | Array      | No       | ['SMS','VIBER']                           | Channel priority. If omitted, messages are sent over all enabled channels. If specified, channels are tried in order until one succeeds.               |

#### Message types

| Parameter | Type       | Required | Example | Description                                                        |
| --------- | ---------- | -------- | ------- | ------------------------------------------------------------------ |
| message   | JsonObject | Yes      |         | Message object; choose exactly one of Text, Media, Choice, or Card |

- message object parameters:

| Parameter                                  | Type       | Required | Example                                                                                                                                                                                                                                                              | Description                          |
| ------------------------------------------ | ---------- | -------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------ |
| [textMessage](#textmessage-parameters)     | JsonObject | No       | [See Text request example](#text-request-example)                                                                                                                                                                                                                    | Text message containing text content |
| [mediaMessage](#mediamessage-parameters)   | JsonObject | No       | [See Media image request example](#media-request-example-image) <br>[See Media video request example](#media-request-example-video) <br>[See Media file request example](#media-request-example-file) <br>                                                           | Media message                        |
| [choiceMessage](#choicemessage-parameters) | JsonObject | No       | [See Choice request example](#choice-request-example)                                                                                                                                                                                                                | Button choice message                |
| [cardMessage](#cardmessage-parameters)     | JsonObject | No       | [See Card title/image/button request example](#card-request-example-title-image-and-button)<br> [See Card title/image request example](#card-request-example-title-and-image)<br>[See Card title/button request example](#card-request-example-title-and-button)<br> | Card message                         |

<a id="textmessage-parameters"></a>

- #### textMessage parameters:

| Parameter | Type   | Required | Example                   | Description          |
| --------- | ------ | -------- | ------------------------- | -------------------- |
| text      | String | Yes      | Greetings from Super API. | Text message content |

---

<a id="mediamessage-parameters"></a>

- #### mediaMessage parameters:

| Parameter                   | Type       | Required | Example | Description  |
| --------------------------- | ---------- | -------- | ------- | ------------ |
| [image](#image-parameters)  | JsonObject | No       | -       | Image object |
| [video ](#video-parameters) | JsonObject | No       | -       | Video object |
| [file](#file-parameters)    | JsonObject | No       | -       | File object  |

<a id="image-parameters"></a>

- #### image parameters:

| Parameter | Type   | Required | Example | Description |
| --------- | ------ | -------- | ------- | ----------- |
| url       | String | Yes      | -       | Image URL   |

<a id="video-parameters"></a>

- #### video parameters:

| Parameter    | Type   | Required | Example | Description                               |
| ------------ | ------ | -------- | ------- | ----------------------------------------- |
| url          | String | Yes      | -       | Video URL                                 |
| thumbnailUrl | String | Yes      | -       | Thumbnail URL                             |
| videoSize    | String | Yes      | -       | Video size in bytes (maximum 200 MB)      |
| duration     | String | Yes      | -       | Video duration in seconds (maximum 600 s) |

<a id="file-parameters"></a>

- #### file parameters:

| Parameter | Type   | Required | Example | Description                  |
| --------- | ------ | -------- | ------- | ---------------------------- |
| fileName  | String | Yes      | -       | File name                    |
| url       | String | Yes      | -       | File URL                     |
| fileType  | String | Yes      | -       | [File type](#file-type-list) |

---

<a id="choicemessage-parameters"></a>

- #### choiceMessage parameters:

| Parameter                              | Type       | Required | Example | Description                                       |
| -------------------------------------- | ---------- | -------- | ------- | ------------------------------------------------- |
| [textMessage](#textmessage-parameters) | JsonObject | Yes      | -       | Text object containing the title                  |
| [choices](#choices-parameters)         | JsonObject | Yes      | -       | Choice object containing the button label and URL |

<a id="choices-parameters"></a>

- #### choices parameters:

| Parameter                              | Type       | Required | Example | Description        |
| -------------------------------------- | ---------- | -------- | ------- | ------------------ |
| [textMessage](#textmessage-parameters) | JsonObject | Yes      | -       | Button text object |
| [urlMessage ](#urlmessage-parameters)  | JsonObject | Yes      | -       | Button URL object  |

<a id="urlmessage-parameters"></a>

- #### urlMessage parameters:

| Parameter | Type   | Required | Example | Description |
| --------- | ------ | -------- | ------- | ----------- |
| url       | String | Yes      | -       | Button URL  |

---

<a id="cardmessage-parameters"></a>

- #### cardMessage parameters:

| Parameter                                 | Type       | Required | Example | Description                                       |
| ----------------------------------------- | ---------- | -------- | ------- | ------------------------------------------------- |
| title                                     | String     | Yes      | -       | Card title                                        |
| [mediaMessage ](#mediamessage-parameters) | JsonObject | No       | -       | Image object                                      |
| [choices](#choices-parameters)            | JsonObject | No       | -       | Choice object containing the button label and URL |

---

## Request examples

### Text request example

Body (`application/json`) parameters:

```json
{
  "appkey": "bFzEXXAx",
  "phones": ["8529XXX7630", "8529XXX7631"],
  "message": {
    "textMessage": {
      "text": "Greetings from Super API."
    }
  }
}
```

### Media request example: image

Body (`application/json`) parameters:

```json
{
  "appkey": "SUhYXXR1",
  "phones": ["7916XXXX730"],
  "message": {
    "mediaMessage": {
      "image": {
        "url": "https://***.jpeg"
      }
    }
  }
}
```

### Media request example: video

Body (`application/json`) parameters:

```json
{
  "appkey": "SUXXX9R1",
  "phones": ["79162xxx730"],
  "message": {
    "mediaMessage": {
      "video": {
        "url": "https://xxxx.com/Happy%20Cow.mp4",
        "thumbnailUrl": "https://xxxx.jpg",
        "videoSize": "10",
        "duration": "10"
      }
    }
  }
}
```

### Media request example: file

Body (`application/json`) parameters:

```json
{
  "appkey": "SUXXX9R1",
  "phones": ["7916xxx9730"],
  "message": {
    "mediaMessage": {
      "file": {
        "fileName": "File name",
        "url": "https://xxxx.pdf",
        "fileType": "pdf"
      }
    }
  },
  "priority": ["VIBER", "SMS"]
}
```

### Choice request example

Body (`application/json`) parameters:

```json
{
  "appkey": "SUXXX9R1",
  "phones": ["791XXX9730"],
  "message": {
    "choiceMessage": {
      "textMessage": {
        "text": "Button title"
      },
      "choices": [
        {
          "textMessage": {
            "text": "Button label"
          },
          "urlMessage": {
            "url": "http://xxxx.com"
          }
        }
      ]
    }
  },
  "priority": ["VIBER", "SMS"]
}
```

### Card request example: title, image, and button

Body (`application/json`) parameters:

```json
{
  "appkey": "SUXXX9R1",
  "phones": ["7916XXX9730"],
  "message": {
    "cardMessage": {
      "title": "Card",
      "mediaMessage": {
        "image": {
          "url": "https://XXXX.jpg"
        }
      },
      "choices": [
        {
          "textMessage": {
            "text": "Button"
          },
          "urlMessage": {
            "url": "https://xxxx.com"
          }
        }
      ]
    }
  },
  "priority": ["VIBER", "SMS"]
}
```

### Card request example: title and image

Body (`application/json`) parameters:

```json
{
  "appkey": "SUhXXXR1",
  "phones": ["7916XXX9730"],
  "message": {
    "cardMessage": {
      "title": "Card",
      "mediaMessage": {
        "image": {
          "url": "https://XXXX.jpg"
        }
      }
    }
  },
  "priority": ["VIBER", "SMS"]
}
```

### Card request example: title and button

Body (`application/json`) parameters:

```json
{
  "appkey": "SUhXXX9R1",
  "phones": ["79162XXX730"],
  "message": {
    "cardMessage": {
      "title": "Card",
      "choices": [
        {
          "textMessage": {
            "text": "Button"
          },
          "urlMessage": {
            "url": "https://xxxx.jpg"
          }
        }
      ]
    }
  },
  "priority": ["VIBER", "SMS"]
}
```

## Response parameters

| Parameter | Type       | Description                    |
| --------- | ---------- | ------------------------------ |
| code      | Integer    | [Result code](#response-codes) |
| data      | JsonObject | Request result                 |
| message   | String     | Request result description     |
| traceId   | String     | Trace ID                       |

- data object parameters:

| Parameter     | Type       | Description    |
| ------------- | ---------- | -------------- |
| requestId     | String     | Message ID     |
| channelStatus | JsonObject | Channel status |

- channelStatus object parameters:

| Parameter | Type       | Description  |
| --------- | ---------- | ------------ |
| sms       | JsonObject | SMS object   |
| viber     | JsonObject | Viber object |

- sms object parameters:

| Parameter | Type    | Description                                                                                 |
| --------- | ------- | ------------------------------------------------------------------------------------------- |
| code      | Integer | [SMS response codes](https://github.com/nxtele/http-api-document-en/wiki/Sending-SMS#xymsm) |
| message   | String  | SMS response message                                                                        |

- viber object parameters:

| Parameter | Type    | Description                                                                                           |
| --------- | ------- | ----------------------------------------------------------------------------------------------------- |
| code      | Integer | [Viber response codes](https://github.com/nxtele/http-api-document-en/wiki/viber--Viber-API-mt#xymsm) |
| message   | String  | Viber response message                                                                                |

## Response examples

### Success example

```json
{
  "code": 0,
  "message": "Success",
  "data": {
    "requestId": "ec6fceb05c1843bd9e4c3bc81e69ed74",
    "channelStatus": {
      "sms": {
        "code": 0,
        "message": "Success"
      },
      "viber": {
        "code": 0,
        "message": "Success"
      }
    }
  }
}
```

### Failure example

```json
{
  "code": -1,
  "message": "Failure"
}
```

## Response codes

| code      | message                                             | Resolution                                                                                                               |
| --------- | --------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| 0         | Success                                             |
| -1        | Failure                                             | Contact technical support to diagnose the problem                                                                        |
| 1000~100X | Authentication failed                               | See the API authentication section                                                                                       |
| 1100      | Customer does not exist / Status is unavailable     | Account status is abnormal; contact your account representative                                                          |
| 1102      | Insufficient balance                                | Balance is insufficient; contact your account representative to add funds                                                |
| 9000      | Request parameter error                             | Required parameters are missing; check the request                                                                       |
| 9002      | Phone number error                                  | Invalid number; check the number                                                                                         |
| 9003      | Customer APP does not exist / Status is unavailable | Application status is abnormal; contact your account representative about creation or disabling of the cloud application |
| 9010      | Rate limit exceeded                                 | Per-second request limit exceeded                                                                                        |
| 9999      | Unknown error                                       | Contact technical support to diagnose the problem                                                                        |
| 14001     | channel is not opened                               | Channel is not enabled                                                                                                   |
| 14002     | Message is not supported                            | Message type is not supported                                                                                            |
| 14003     | Send error                                          | Sending failed                                                                                                           |

## Appendix

## File type list

| File Type   | File Formats                                                  | Max File Size |
| ----------- | ------------------------------------------------------------- | ------------- |
| Documents   | .doc, .docx, .rtf, .dot, .dotx, .odt ,odf, .fodt, .txt, .info | 200MB         |
| PDF         | .pdf, .xps, .pdax, .eps                                       | 200MB         |
| Spreadsheet | .xls, .xlsx, .ods, .fods, .csv, .xlsm, .xltx                  | 200MB         |

Description:`For a `.doc`file, set`fileType`to`doc`; for a `.xls`file, set`fileType`to`xls``

## Message types supported by channel

| Channel | Text | Media | Choice | Card |
| ------- | ---- | ----- | ------ | ---- |
| SMS     | √    |
| Viber   | √    | √     | √      | √    |
