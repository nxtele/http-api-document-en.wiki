# Upload Media File
Upload Media API
- URL：`https://api2.nxcloud.com/api/wa/uploadMedia`
- Method：`POST`
- Content-Type：`multipart/form-data`
- Need Basic Auth：`Yes`

## Basic Auth
Please refer to：[API signatures](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics)

## Parameters
### header：

| **Name** | **Type** | **Required** | **Example**               | **Memo**                                                 |
| ------------ | ------------ | ------------ | -------------------------------- | ------------------------------------------------------------ |
| accessKey    | String       | Y           | fme2na3kdi3ki                    | Nxcloud WA app id                                                 |
| ts           | String       | Y           | 1655710885431                    | Current Timestamp, 60 seconds with in standard time |
| bizType      | String       | Y           | 2                                | Please set to `2`                      |
| action       | String       | Y           | uploadMedia                               | Please set to `uploadMedia`                     |
| sign         | String       | Y           | 6e9506557d1f289501d333ee2c365826 | Please check [API signatures](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics) |

### body

name | type | required | example | memo
-- | -- | -- | -- | --
business_phone | String | Y | 86158xxxx1795 | whatsapp business phone number, starts with country code. E.g. 46158xxxx1795
messaging_product | String | Y | whatsapp | Shoule be `whatsapp`
file | file | Y | - | Media file
type | String | Y | [Media File Type](#Media File Type) | Media file type

## Request Example
body（multipart/form-data） parameters
```
messaging_product = whatsapp
business_phone = 18506008399
type = image/jpeg
file = 

```

## Response Parameters

name | type | memo
-- | -- | --
code | Integer | result code
data | JsonObject | response object
message | String | result description text

- data object parameters：

name | type | memo
-- | -- | --
id | String | auto generated unique ID

## Response Example
### Success Example
```json
{
    "code": 0,
    "data": {
        "id": "a75c6d9b-a7c8-4f41-8f61-94548e92cbee"
    },
    "message": "Request Success"
}
```

### Fail Exmaple
```json
{
    "code": -1,
    "message": "Request Fail",
    "data": null
}
```

## Response Code

code | message | memo
-- | -- | --
0 | success | 
-1 | fail | please contact noc
1000~100X | api auth fail | refer to api auth basic
9000 | parameters fail | missing required parameters
9001 | system error | please contact noc
9002 | business whatsapp number error | please check your business phone number
9006 | business number not bind to app | please contact noc to bind your business number

## Media File Type
media type | support format| max size
-- | -- | --
image | image/jpeg, image/png<br> * Images must be 8-bit, RGB or RGBA | 5MB
audio | audio/aac, audio/mp4, audio/mpeg, audio/amr, audio/ogg (only opus codecs, base audio/ogg is not supported) | 16MB
video | video/mp4, video/3gp<br> *only H.264 video codec and AAC audio codec is supported.<br> *support videos with a single audio stream or no audio stream. | 16MB
document | text/plain, application/pdf, application/vnd.ms-powerpoint, application/msword, application/vnd.ms-excel, application/vnd.openxmlformats-officedocument.wordprocessingml.document,application/vnd.openxmlformats-officedocument.presentationml.presentation,application/vnd.openxmlformats-officedocument.spreadsheetml.sheet | 100MB
sticker | image/webp | 100KB


