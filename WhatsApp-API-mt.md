# Send whatsapp message
Initiate WhatsApp number message sending service through API.
- URL：`https://api2.nxcloud.com/api/wa/mt`
- Method：`POST`
- Content-Type：`applicatin/json`
- Authentication required：`yes`

## Api Auth

For authentication rules, please refer to the address: API interface calling convention：[API signatures](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics)

## Paremeters

### headers

| **name** | **type** | **optional** | **example**               | **memo**                                                 |
| ------------ | ------------ | ------------ | -------------------------------- | ------------------------------------------------------------ |
| accessKey    | String       | yes           | fme2na3kdi3ki                    | your app id from nxcloud.com                                                 |
| ts           | String       | yes           | 1655710885431                    | The timestamp of the current request (in milliseconds), the NXCLOUD server allows the client to request a maximum time error of 60 seconds |
| bizType      | String       | yes           | 2                                | WhatsApp business type, please set to 2                      |
| action       | String       | yes           | mt                               | WhatsApp business operation, please set to mt                     |
| sign         | String       | yes           | 6e9506557d1f289501d333ee2c365826 | API sign，[How to sign](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics) |

### body：

Name | Type | Required | Example | Memo
-- | -- | -- | -- | --
appkey | String | yes | pem28kje | application appkey 
business_phone | String | yes | 86158xxxx1795 | From which WhatsApp business number, need country code. E.g. 62158xxxx1795
messaging_product | String | yes | whatsapp | The channel for sending messages. When it is used to send WhatsApp messages, the value must be "whatsapp"
recipient_type | String | yes | individual | Message receiver type, when it is used to send WhatsApp messages, the value must be "individual
to | String | yes | 86158xxxx1795 | The WhatsApp number of the recipient of the message, including the country code. Such as 86158xxxx1795
type | String | yes | text | Supporting following: <br> 1. text <br> 2. image <br> 3. video <br> 4. audio <br> 5. document <br> 6. location <br> 7. sticker <br> 8. template <br>

#### Message Types

1. Text：

Name | Type | Required | Example | Memo
-- | -- | -- | -- | --
text | JsonObject| no | [Example](#Text-Message) | Text message content, type=text is required

- text object parameters：

Name | Type | Required | Example | Memo
-- | -- | -- | -- | --
body | String | yes | - | Text message body, which can contain URL or formatted flags. Formatting marks are described as follows: Bold: text that needs to be bold, such as Your total is $10.50. Italic: text that needs to be italic, such as Your total is $10.50. Strike: text that needs to be lined, such as Your total is $10.50.
preview_url | boolean | no | - | Whether preview url，` true or false. URL needs start with http:// or https://, only domain name supported, pure ip address not support. URL preview will be in whatsapp app`

***

2. Image：

Name | Type | Required | Example | Memo
-- | -- | -- | -- | --
image | JsonObject| no | [Example](#Image-Message)  |  Image message content, type=image is required

- image object

Name | Type | Required | Example | Memo
-- | -- | -- | -- | --
link | String | either this or id | - |  Image URL link. Must be HTTP/HTTPS URLs.。
id | String | either this or link| - | The storage ID of the image, obtained after uploading the file through the Media interface.
caption | String | no | - | Image description

***

3. Video Message

Name | Type | Required | Example | Memo
-- | -- | -- | -- | --
link | String | Yes if `type=video` | [Examples](#Video-Message)  | 

- video object

Name | Type | Required | Example | Memo
-- | -- | -- | -- | --
link | String | either this or id | - | HTTP/HTTPS URLs
id | String | either this or link | - | Video file ID, get via media upload api
caption | String | no | - | Video description

***

4. Audio

Name | Type | Required | Example | Memo
-- | -- | -- | -- | --
link  | String | either this or id  | -  | The URL link to the video file. Must be HTTP/HTTPS URLs.
id | String | either this or link | - | The storage ID of the video file, obtained after uploading the file through the Media interface.
caption | String | no | - | Video description

- audio object

Name | Type | Required | Example | Memo
-- | -- | -- | -- | --
link | String | either this or id | - |  HTTP/HTTPS URLs
id | String | either this or link| - | Audio file id, get via media upload api

***

5. Document Message

Name | Type | Required | Example | Memo
-- | -- | -- | -- | --
document | JsonObject| Yes if `type=document` | [Example](#Document-Message)  | 

- document object

Name | Type | Required | Example | Memo
-- | -- | -- | -- | --
link | String | either this or id | - | HTTP/HTTPS URLs
id | String | either this or link | - | Document file id, get via media upload api
filename | String | N | - | Document name

***

6. Location Message

Name | Type | Required | Example | Memo
-- | -- | -- | -- | --
location | JsonObject| yes if `type=location` | [Example](#Location-Message)  | 

- location object

Name | Type | Required | Example | Memo
-- | -- | -- | -- | --
longitude | Double | Y | - | 
latitude | Double | Y | - | 
name | String | N | - | name
address | String | N | - | detail

7. Sticker Message：

Name | Type | Required | Example | Memo
-- | -- | -- | -- | --
sticker | JsonObject| Yes if `type=sticker` | [Example](#Sticker-Message)  | 

- sticker object

Name | Type | Required | Example | Memo
-- | -- | -- | -- | --
link | String | either this or id | - | HTTP/HTTPS URLs
id | String | either this or link | - | Sticker file id, get via media upload api

***

8. Template Message

Name | Type | Required | Example | Memo
-- | -- | -- | -- | --
template | JsonObject| Yes if `type=template` | [Example](#Template-Message)  | 

- template object

Name | Type | Required | Example | Memo
-- | -- | -- | -- | --
name | String | Y | - | 
language | JsonObject | Y | - | 
components | array[component JsonObject] | N | - | 

- language object

Name | Type | Required | Example | Memo
-- | -- | -- | -- | --
code | String | Y | - | language code [All languages](#template-language)。
policy | String | Y | - | must be: `deterministic`

- component object

Name | Type | Required | Example | Memo
-- | -- | -- | -- | --
type | String | Y | - | Component type, could be: header，body，button <br> 1）when type=header, set template header parameters <br>2）when type=body setting template content parameters; <br>3）when type=button, setting template buttion parameters
sub_type | String | yes if `type=button` | - | Button type: url, quick_reply
index | String | yes if `type=button` | - | index of button, 0-2。
parameters | array[parameter JsonObject] | N | - | 

- parameter object

Name | Type | Required | Example | Memo
-- | -- | -- | -- | --
type | String | Y | - | <br>1）When component object, type=header, shoule be: text，image，video，document；<br>2）When component object, type=body, shoule be text； <br>3）When component object type=button and sub_type=url, shoule be: text；When component object  type=button and sub_type= quick_reply, shoule be payload
text | String | Yes if `type= text` | - | Text content
payload | String | Yes if `type= payload` | - | refer to video 
image | JsonObject | Yes if `type= image` | - | image object
video | JsonObject | Yes if `type= video` | - | video object
document | JsonObject | Yes if `type= document` | - | document object

## Request Example

### Text Message
body（application/json）
```json
{
    "appkey": "f543ertg",
    "business_phone": "185xxxx8399",
    "messaging_product": "whatsapp",
    "recipient_type": "individual",
    "to": "86136xxxx9759",
    "type": "text",
    "text": {
        "body": "text-message-content",
        "preview_url": false
    }
}
```

### Image Message
body（application/json）
```json
{
    "appkey": "f543ertg",
    "business_phone": "185xxxx8399",
    "messaging_product": "whatsapp",
    "recipient_type": "individual",
    "to": "86136xxxx9759",
    "type": "image",
    "image": {
        "id": "5867096a-a9be-4a56-94d6-89377623b4ac",
        "caption":"image test"
    }
}
```

### Video Message
body（application/json） 
```json
{
    "appkey": "f543ertg",
    "business_phone": "185xxxx8399",
    "messaging_product": "whatsapp",
    "recipient_type": "individual",
    "to": "86136xxxx9759",
    "type": "video",
    "video": {
        "id": "5867096a-a9be-4a56-94d6-89377623b4ac",
        "caption":"video test"
    }
}
```

### Audio Message
body（application/json）
```json
{
    "appkey": "f543ertg",
    "business_phone": "185xxxx8399",
    "messaging_product": "whatsapp",
    "recipient_type": "individual",
    "to": "86136xxxx9759",
    "type": "audio",
    "audio": {
        "id": "a51ca059-e12e-4838-b28b-d471773efb71"
    }
}
```

### Document Message
body（application/json） 
```json
{
    "appkey": "f543ertg",
    "business_phone": "185xxxx8399",
    "messaging_product": "whatsapp",
    "recipient_type": "individual",
    "to": "86136xxxx9759",
    "type": "document",
    "document": {
        "id": "5867096a-a9be-4a56-94d6-89377623b4ac",
        "filename":"document-test"
    }
}
```

### Sticker Message 
body（application/json） Parameters
```json
{
    "appkey": "f543ertg",
    "business_phone": "185xxxx8399",
    "messaging_product": "whatsapp",
    "recipient_type": "individual",
    "to": "86136xxxx9759",
    "type": "sticker",
    "sticker": {
        "id": "5867096a-a9be-4a56-94d6-89377623b4ac"
    }
}
```

### Location Message
body（application/json） parameters：
```json
{
    "appkey": "f543ertg",
    "business_phone": "185xxxx8399",
    "messaging_product": "whatsapp",
    "recipient_type": "individual",
    "to": "86136xxxx9759",
    "type": "location",
    "location": {
        "latitude": "22.550802897696343",
        "longitude": "113.93844723701477",
        "name": "xxxx",
        "address": "yyyy"
    }
}
```
### Template Message
- Template Parameter（Parameter Template Message）

body (application/json) Parameters:
```json
{
    "appkey": "f543ertg",
    "business_phone": "185xxxx8399",
    "messaging_product": "whatsapp",
    "recipient_type": "individual",
    "to": "86136xxxx9759",
    "type": "template",
    "template": {
		"name": "text_template",
		"language": {
			"code": "en_US",
			"policy": "deterministic"
		},
		"components": [
			{
				"type": "body",
				"parameters": [
					{
						"type": "text",
						"text": "David"
					},
					{
						"type": "text",
						"text": "B520"
					}
				]
			}
		]
	}
}
```

- Template Message

body（application/json） Parameters：
```json
{
    "appkey": "f543ertg",
    "business_phone": "185xxxx8399",
    "messaging_product": "whatsapp",
    "recipient_type": "individual",
    "to": "86136xxxx9759",
    "type": "template",
    "template": {
		"name": "tempalte_media_button_1",
		"language": {
			"code": "en_US",
			"policy": "deterministic"
		},
		"components": [
			{
				"type": "body",
				"parameters": [
					{
						"type": "text",
						"text": "David"
					}
				]
			},
			{
				"type": "header",
				"parameters": [
					{
						"type": "image",
						"image":{
							"link": "http://www.yjz8.cn/xx/1.png"
						}
					}
				]
			},
			{
				"type": "button",
				"sub_type": "url",
				"index": "0",
				"parameters": [
					{
						"type": "text",
						"text": "a"
					}
				]
			}
		]
	}
}
```

- Template Message( quick reply message)

body (application/json) Parameters:
```json
{
    "appkey": "f543ertg",
    "business_phone": "185xxxx8399",
    "messaging_product": "whatsapp",
    "recipient_type": "individual",
    "to": "86136xxxx9759",
    "type": "template",
    "template": {
		"name": "xy_button_tempalte",
		"language": {
			"code": "en_US",
			"policy": "deterministic"
		},
		"components": [
			{
				"type": "header",
				"parameters": [
					{
						"type": "text",
						"text": "header"
					}
				]
			},
			{
				"type": "button",
				"sub_type": "quick_reply",
				"index": "0",
				"parameters": [
					{
						"type": "payload",
						"payload": "text1"
					}
				]
			},
			{
				"type": "button",
				"sub_type": "quick_reply",
				"index": "1",
				"parameters": [
					{
						"type": "payload",
						"payload": "text2"
					}
				]
			},
			{
				"type": "button",
				"sub_type": "quick_reply",
				"index": "2",
				"parameters": [
					{
						"type": "payload",
						"payload": "text3"
					}
				]
			}
		]
	}
}
```

## Response parameter

Name | Type | Memo
-- | -- | --
code | Integer | integer code
data | JsonObject | response object
message | String | result text

- data object：

Name | Type | Memo
-- | -- | --
messaging_product | String | product type
messages | array[message JsonObject] | message object

- message object：

Name | Type | Memo
-- | -- | --
id | String | unique ID

## Response Example

### Success Example
```json
{
    "code": 0,
    "data": {
        "messaging_product": "whatsapp",
        "messages": [
            {
                "id": "gBGHhhdgYFCBnwIJ6QRYvhwQk7Nc"
            }
        ]
    },
    "message": "Success"
}
```

### Failed Example
```json
{
    "code": -1,
    "message": "Failed",
    "data": null
}
```

## Response code

code | message | memo
-- | -- | --
0 | success | 
-1 | fail | please contact noc
1000~100X | invalid sign | please check api sign
9000 | invalid parameters | Missing parameters
9001 | system error | please contact noc
9002 | wrong business phone number | please check the business wa number
9003 | app not available | please contact sales
9004 | no price | please contact sales
9005 | no credit | please contact sales
9006 | whatsapp not bind to any app| please contact noc

## Template Language

Language | Code |   | Language | Code |   | Language | Code
-- | -- | -- | -- | -- | -- | -- | --
Afrikaans | af |   | Greek | el |   | Portuguese (BR) | pt_BR
Albanian | sq |   | Gujarati | gu |   | Portuguese (POR) | pt_PT
Arabic | ar |   | Hebrew | he |   | Punjabi | pa
Azerbaijani | az |   | Hindi | hi |   | Romanian | ro
Bengali | bn |   | Hungarian | hu |   | Russian | ru
Bulgarian | bg |   | Indonesian | id |   | Serbian | sr
Catalan | ca |   | Irish | ga |   | Slovak | sk
Chinese (CHN) | zh_CN |   | Italian | it |   | Slovenian | sl
Chinese (HKG) | zh_HK |   | Japanese | ja |   | Spanish | es
Chinese (TAI) | zh_TW |   | Kannada | kn |   | Spanish (ARG) | es_AR
Croatian | hr |   | Kazakh | kk |   | Spanish (SPA) | es_ES
Czech | cs |   | Korean | ko |   | Spanish (MEX) | es_MX
Danish | da |   | Lao | lo |   | Swahili | sw
Dutch | nl |   | Latvian | lv |   | Swedish | sv
English | en |   | Lithuanian | lt |   | Tamil | ta
English (UK) | en_GB |   | Macedonian | mk |   | Telugu | te
English (US) | en_US |   | Malay | ms |   | Thai | th
Estonian | et |   | Marathi | mr |   | Turkish | tr
Filipino | fil |   | Norwegian | nb |   | Ukrainian | uk
Finnish | fi |   | Persian | fa |   | Urdu | ur
French | fr |   | Polish | pl |   | Uzbek | uz
German | de |   |   |   |   | Vietnamese | vi























































































































































































































































































































































