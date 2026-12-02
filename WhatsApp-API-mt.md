# WhatsApp message sending interface

Initiate WhatsApp number messaging service through API

- URL: `https://api2.nxcloud.com/api/wa/mt`
- Method: `POST`
- Content-Type: `application/json`
- Authentication required: `Yes`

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

### body parameters:

| Parameter name           | Type    | Required | Sample value                      | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| ------------------------ | ------- | -------- | --------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| appkey                   | String  | Yes      | pem28kje                          | Apply appkey                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| business_phone           | String  | Yes      | 86158xxxx1795                     | The WhatsApp number of the message sender, which needs to include the country code. Such as 86158xxxx1795                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| messaging_product        | String  | Yes      | whatsapp                          | The channel for sending messages. When applied to sending WhatsApp messages, the value must be "whatsapp"                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| recipient_type           | String  | Yes      | individual                        | Message recipient type. When applied to sending WhatsApp messages, the value must be "individual". When applied to sending WhatsApp group messages, the value must be "group" (and 'to' is used to set the value of the group id)                                                                                                                                                                                                                                                                                                                                                                                                |
| to                       | String  | No       | 86158xxxx1795                     | The WhatsApp number of the message recipient, which needs to include the country code. Such as 86158xxxx1795. You can include to (phone number) or recipient (BSUID or parent BSUID) in the request. If both are included, to (phone number) takes precedence. Or the value is groupId to send a group chat message                                                                                                                                                                                                                                                                                                              |
| recipient                | String  | No       | HK.73374xxx5265                   | BSUID of the message recipient, such as HK.73374xxx5265. You can include to (phone number) or recipient (BSUID or parent BSUID) in the request. If both are included, to (phone number) takes precedence.                                                                                                                                                                                                                                                                                                                                                                                                                        |
| type                     | String  | Yes      | text                              | Supports the sending of the following message types:<br> 1. text text<br> 2. image picture<br> 3. video video<br> 4. audio audio<br> 5. document document<br> 6. location location<br> 7. sticker sticker expression<br> 8. template template<br> 9. interactive interactive message<br> 10. reacticon mood message<br>                                                                                                                                                                                                                                                                                                          |
| cus_message_id           | String  | No       | wamid.HBgLODUyNTUzMTE3MDUVAgARGBI | Custom message id, which will be returned as the message id in the message submission success<br> and message status callbacks. Please keep it globally unique and the length cannot exceed 100 characters.                                                                                                                                                                                                                                                                                                                                                                                                                      |
| dr_webhook               | String  | No       | https://test.com/webhook          | The message status callback will be pushed to this address first. <br>If left blank, it will be pushed to the application webhook. The http status code returned by the webhook interface must be 200                                                                                                                                                                                                                                                                                                                                                                                                                            |
| biz_opaque_callback_data | String  | No       |                                   | Any string to help with tracing. <br>For example, you can pass a message template number in this field to track the customer journey starting with the first message you send. You can then track the return on investment (ROI) of different message template types to find which ones are most effective. <br> This string is included in the statuses object of the Webhooks payload, so it is available to any app that has subscribed to the messages Webhooks field in a WhatsApp Business account. <br> This field will not be processed and will simply be returned as part of the Sent/Delivered/Read message webhooks. |
| category                 | String  | No       | utility                           | Direct Send category: "utility" (only supports text and interactive types); "authentication" (only supports text) is used to trigger Direct Send                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| ttl_seconds              | Integer | No       | 60                                | Direct Send ttl_seconds setting. Default value is 30 days. Settable minimum value: 30s Settable maximum value 43200s (12 hours)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| direct_send_config       | Object  | No       |                                   | Direct Send direct_send_config Set custom template name                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| bid_spec                 | Object  | No       |                                   | Bid messages apply a multiplier when sent to adjust the template-level maximum price for individual messages. This allows you to increase or decrease the maximum price without editing the template.                                                                                                                                                                                                                                                                                                                                                                                                                            |

#### Message type

1. Text message parameters:

| Parameter name | Type       | Required | Sample value                                                    | Description                                                       |
| -------------- | ---------- | -------- | --------------------------------------------------------------- | ----------------------------------------------------------------- |
| context        | JsonObject | No       | [Reference request example](#Reference message request example) | This object contains the previous message ID to which you replied |
| text           | JsonObject | No       | [Reference request example](#Text message request example)      | Text message content, type=text is required                       |

- context object parameters:

| Parameter name | Type   | Required | Sample value | Description |
| -------------- | ------ | -------- | ------------ | ----------- |
| message_id     | String | Yes      | -            | Message ID  |

- text object parameter:

| Parameter name | Type    | Required | Sample value | Description                                                                                                                                                                                                                                                                                                                                                   |
| -------------- | ------- | -------- | ------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| body           | String  | Yes      | -            | Text message body, which can contain URL or formatting identifier. The formatting instructions are as follows: Bold: _Text that needs to be bolded_, such as Your total is _$10.50_. Italic: _Text that needs to be italicized_, such as Your total is _$10.50_. Underline: ~Text that needs to be underlined~, such as Your total is ~$10.50~.               |
| preview_url    | boolean | No       | -            | Whether to enable URL preview, set to true to enable preview, and set to false to disable preview. The URL must start with http:// or https://, followed by the link address information expressed as a domain name (the link address expressed as an IP address is not recognized). URL preview is a message rendering feature supported by WhatsApp client` |

---

2. Picture message parameters:

| Parameter name | Type       | Required | Sample value                                                | Description                                   |
| -------------- | ---------- | -------- | ----------------------------------------------------------- | --------------------------------------------- |
| image          | JsonObject | No       | [Reference request example](#image message request example) | Image message content, type=image is required |

- image object parameters:

| Parameter name | Type   | Required                  | Sample value | Description                                                                                 |
| -------------- | ------ | ------------------------- | ------------ | ------------------------------------------------------------------------------------------- |
| link           | String | No (choose one from id)   | -            | The URL link of the image. Must be HTTP/HTTPS URLs.                                         |
| id             | String | No (choose one from link) | -            | The storage ID of the image, obtained after uploading the file through the Media interface. |
| caption        | String | No                        | -            | Image description, maximum length 1024 characters                                           |

---

3. Video message parameters:

| Parameter name | Type       | Required | Sample value                                                | Description                                   |
| -------------- | ---------- | -------- | ----------------------------------------------------------- | --------------------------------------------- |
| video          | JsonObject | No       | [Reference request example](#Video message request example) | Video message content, type=video is required |

- video object parameters:

| Parameter name | Type   | Required                    | Sample value | Description                                                                                      |
| -------------- | ------ | --------------------------- | ------------ | ------------------------------------------------------------------------------------------------ |
| link           | String | No (choose one from the id) | -            | The URL link of the video file. Must be HTTP/HTTPS URLs.                                         |
| id             | String | No (choose one from link)   | -            | The storage ID of the video file, obtained after uploading the file through the Media interface. |
| caption        | String | No                          | -            | Video description, maximum length 1024 characters                                                |

---

4. Audio message parameters:

| Parameter name | Type       | Required | Sample value                                                | Description                                   |
| -------------- | ---------- | -------- | ----------------------------------------------------------- | --------------------------------------------- |
| audio          | JsonObject | No       | [Reference request example](#Audio message request example) | Audio message content, type=audio is required |

- audio object parameters:

| Parameter name | Type   | Required                    | Sample value | Description                                                                                      |
| -------------- | ------ | --------------------------- | ------------ | ------------------------------------------------------------------------------------------------ |
| link           | String | No (choose one from the id) | -            | The URL link of the audio file. Must be HTTP/HTTPS URLs.                                         |
| id             | String | No (choose one from link)   | -            | The storage ID of the audio file, obtained after uploading the file through the Media interface. |

---

5. Document message parameters:

| Parameter name | Type       | Required | Sample value                                                   | Description                                         |
| -------------- | ---------- | -------- | -------------------------------------------------------------- | --------------------------------------------------- |
| document       | JsonObject | No       | [Reference request example](#Document message request example) | Document message content, type=document is required |

- document object parameters:

| Parameter name | Type   | Required                  | Sample value | Description                                                                                         |
| -------------- | ------ | ------------------------- | ------------ | --------------------------------------------------------------------------------------------------- |
| link           | String | No (choose one from id)   | -            | The URL link of the document file. Must be HTTP/HTTPS URLs.                                         |
| id             | String | No (choose one from link) | -            | The storage ID of the document file, obtained after uploading the file through the Media interface. |
| filename       | String | No                        | -            | Document file name.                                                                                 |

---

6. Location message parameters:

| Parameter name | Type       | Required | Sample value                                                   | Description                                         |
| -------------- | ---------- | -------- | -------------------------------------------------------------- | --------------------------------------------------- |
| location       | JsonObject | No       | [Reference request example](#Location message request example) | Location message content, type=location is required |

- location object parameter:

| Parameter name | Type   | Required | Sample value | Description                                    |
| -------------- | ------ | -------- | ------------ | ---------------------------------------------- |
| longitude      | Double | Yes      | -            | Longitude information.                         |
| latitude       | Double | Yes      | -            | Dimension information.                         |
| name           | String | No       | -            | The name of the location.                      |
| address        | String | No       | -            | Detailed address information for the location. |

7. Sticker emoticon message parameters:

| Parameter name | Type       | Required | Sample value                                                           | Description                                                |
| -------------- | ---------- | -------- | ---------------------------------------------------------------------- | ---------------------------------------------------------- |
| sticker        | JsonObject | No       | [Reference request example](#sticker emoticon message request example) | Sticker emoticon message content, type=sticker is required |

- sticker object parameters:

| Parameter name | Type   | Required                  | Sample value | Description                                                                                                 |
| -------------- | ------ | ------------------------- | ------------ | ----------------------------------------------------------------------------------------------------------- |
| link           | String | No (choose one from id)   | -            | The URL link of the sticker emoticon file. Must be HTTP/HTTPS URLs.                                         |
| id             | String | No (choose one from link) | -            | The storage ID of the sticker emoticon file, obtained after uploading the file through the Media interface. |

---

8. Template message parameters:

| Parameter name | Type       | Required | Sample value                                                   | Description                                         |
| -------------- | ---------- | -------- | -------------------------------------------------------------- | --------------------------------------------------- |
| template       | JsonObject | No       | [Reference request example](#template message request example) | Template message content, type=template is required |

- template object parameters:

| Parameter name | Type                        | Required | Sample value | Description                                                                                                                                                                              |
| -------------- | --------------------------- | -------- | ------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| name           | String                      | Yes      | -            | Template name.                                                                                                                                                                           |
| language       | JsonObject                  | Yes      | -            | Template language setting information.                                                                                                                                                   |
| components     | array[component JsonObject] | No       | -            | The variable and media parameter setting information sequence of the component in the template. If the variable is set in the component, it is required in the case of media parameters. |

- language object parameter:

| Parameter name | Type   | Required | Sample value | Description                                                                |
| -------------- | ------ | -------- | ------------ | -------------------------------------------------------------------------- |
| code           | String | Yes      | -            | Language code, [refer to supported template languages](#templatelanguage). |
| policy         | String | Yes      | -            | Fixed value is deterministic.                                              |

- component object parameters:

| Parameter name | Type                        | Required | Sample value | Description                                                                                                                                                                                                                                                                                                                                                                        |
| -------------- | --------------------------- | -------- | ------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| type           | String                      | Yes      | -            | Component type, which can be header, body, button, carousel <br> 1) When type=header, set the variable information of the template header;<br>2) When type=body, set the variable information of the template content;<br>3) When type=button, set the variable information of the template button;<br>4) When type=carousel, set the carousel template card component information |
| sub_type       | String                      | No       | -            | The type of button created, required when type=button, <br> can be URL, QUICK_REPLY, FLOW, COPY_CODE. <br> This item is not available when type is other types.                                                                                                                                                                                                                    |
| index          | String                      | No       | -            | The position index of the button. It is required only when type=button. It is required only when type=button. The serial number of the button, 0 is the starting value.                                                                                                                                                                                                            |
| parameters     | array[parameter JsonObject] | No       | -            | Component parameter list.                                                                                                                                                                                                                                                                                                                                                          |
| cards          | array[card JsonObject]      | No       | -            | Required when type=carousel.                                                                                                                                                                                                                                                                                                                                                       |

- card object parameters:

| Parameter name | Type                        | Required | Sample value | Description                                                               |
| -------------- | --------------------------- | -------- | ------------ | ------------------------------------------------------------------------- |
| card_index     | int                         | Yes      | -            | Carousel card number                                                      |
| components     | array[component JsonObject] | Yes      | -            | Carousel component, and the component type value is header, body, button. |

- parameter object parameter:

| Parameter name | Type       | Required | Sample value | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| -------------- | ---------- | -------- | ------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| type           | String     | Yes      | -            | Among them:<br>1) When the component object's type=header, it can be text, image, video, document;<br>2) When the component object's type=body, the value is text; <br>3) When the component object's type=button and sub_type=URL, the value is text; <br>4) When the component object's type=button and sub_type= When QUICK_REPLY, the value is payload; <br>4) When the component object's type=button and sub_type=COPY_CODE, the value is coupon_code |
| text           | String     | No       | -            | Required only when type= text, set the text content of the corresponding parameter. This item is not available when type is other types                                                                                                                                                                                                                                                                                                                     |
| payload        | String     | No       | -            | Required only when type= payload, set the payload content of the corresponding parameters, and the payload object definition refers to the video message. This item is not available when type is other types                                                                                                                                                                                                                                               |
| image          | JsonObject | No       | -            | Required only when type= image, set the image content of the corresponding parameter, and the image object definition refers to the image message. This item is not available when type is other types                                                                                                                                                                                                                                                      |
| video          | JsonObject | No       | -            | Required only when type= video, set the video content of the corresponding parameters, and the video object definition refers to the video message. This item is not available when type is other types                                                                                                                                                                                                                                                     |
| document       | JsonObject | No       | -            | Required only when type= document, set the document content of the corresponding parameter, and the document object definition refers to the document message. This item is not available when type is other types                                                                                                                                                                                                                                          |
| coupon_code    | String     | No       | -            | Required only when type= coupon_code, set the payload content of the corresponding parameter, coupon_code object defines the COPY_CODE message. This item is not available when type is other types                                                                                                                                                                                                                                                         |

9. Interactive message parameters:

| Parameter name | Type       | Required | Sample value                                                      | Description                                            |
| -------------- | ---------- | -------- | ----------------------------------------------------------------- | ------------------------------------------------------ |
| interactive    | JsonObject | No       | [Reference request example](#Interactive message request example) | Template message content, type=interactive is required |

- interactive object parameters:

| Parameter name | Type       | Required | Sample value | Description                                                                                                                                                                                                                                                                                                                                         |
| -------------- | ---------- | -------- | ------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| type           | String     | Yes      | -            | Interactive message type, which can be </br>button (quick reply) </br>list (list) </br>catalog_message (catalog) </br>product (product) </br>product_list (product list) </br> cta_url (access URL) </br> flow (form) </br> call_permission_request (call permission application) </br> request_contact_info (request to share contact information) |
| header         | JsonObject | No       | -            | Header; type=product_list required                                                                                                                                                                                                                                                                                                                  |
| body           | JsonObject | no       | -            | body                                                                                                                                                                                                                                                                                                                                                |
| footer         | JsonObject | No       | -            | Footer                                                                                                                                                                                                                                                                                                                                              |
| action         | JsonObject | is       | -            | behavior                                                                                                                                                                                                                                                                                                                                            |

- header object parameter:

| Parameter name | Type   | Required   | Example value | Description                                                                                                                                      |
| -------------- | ------ | ---------- | ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| type           | string | Yes        | -             | The type of header you wish to use. Supported values:<br>text: used for list messages, reply buttons, and multi-item messages.                   |
| text           | string | condition  | -             | The text of the title. The format allows the use of emoticons,<br>Maximum length: 60 characters. If type is set to text, this field is required. |
| image          | object | Conditions | -             | image object only supports link<br>If type is set to image, this field is required.                                                              |
| video          | object | Conditions | -             | video object only supports link<br>If type is set to video, this field is required.                                                              |
| document       | object | Conditions | -             | document object only supports link<br>If type is set to document, this field is required.                                                        |

- body object parameters:

| Parameter name | Type   | Required | Sample value | Description |
| -------------- | ------ | -------- | ------------ | ----------- |
| text           | String | Yes      | -            | Text        |

- footer object parameters:

| Parameter name | Type   | Required | Sample value | Description |
| -------------- | ------ | -------- | ------------ | ----------- |
| text           | String | Yes      | -            | text        |

- action object parameters:

| name                 | type                 | required | description                                                                                                                                                                                                                                                                                                                                                                                                                             |
| -------------------- | -------------------- | -------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| button               | string               | Yes      | Used for list messages. Button content. Cannot be an empty string,<br>and must be unique within the message. Supports emojis. <br>Maximum length: 20 characters.                                                                                                                                                                                                                                                                        |
| buttons              | array of JsonObjects | Yes      | for reply buttons. A button object can contain the following parameters: <br>type (the only supported type is reply, for reply buttons), <br>title (button title. Cannot be an empty string, must be unique within the message. Supports emoticons. Maximum length: 20 characters.) <br>id (unique identifier for the button. This ID will be returned in the webhook when the user clicks the button. Maximum length: 256 characters.) |
| catalog_id           | string               | Yes      | Used for single product messages and multi-product messages. <br>The unique identifier of the Facebook directory linked to your WhatsApp Business account. <br>This ID can be retrieved through Meta Business Manager.                                                                                                                                                                                                                  |
| product_retailer_id  | string               | Yes      | Used for single product messages and multi-product messages. <br>The unique identifier of the product in the catalog.                                                                                                                                                                                                                                                                                                                   |
| sections             | array of JsonObjects | Yes      | Used for list messages and multi-product messages. Array of section objects. <br>Minimum 1, maximum 10.                                                                                                                                                                                                                                                                                                                                 |
| mode                 | string               | optional | Optional options for process messages. The current mode of the process,<br>draft or published. Default: published.                                                                                                                                                                                                                                                                                                                      |
| flow_message_version | string               | Yes      | Required for flow messages. Must be 3.                                                                                                                                                                                                                                                                                                                                                                                                  |
| flow_token           | string               | Yes      | An identifier generated by the business, used as identification.                                                                                                                                                                                                                                                                                                                                                                        |
| flow_id              | string               | is       | the unique identifier of the flow provided by WhatsApp.                                                                                                                                                                                                                                                                                                                                                                                 |
| flow_cta             | string               | Yes      | The text on the CTA button, such as "Signup". <br>Maximum length: 20 characters (excluding emoticons).                                                                                                                                                                                                                                                                                                                                  |
| flow_action          | string               | optional | Optional options for the process message. Use navigate to predefine the first screen of the message. For advanced use cases where the first screen is provided by your endpoint, use data_exchange. <br>Default: navigate.                                                                                                                                                                                                              |
| flow_action_payload  | JsonObject           | Optional | Only required if flow_action is navigate. The <br> object can contain the following parameters: <br>screen (required. The id of the first screen of the process.), <br>data object (optional. The input data of the first screen. Must be a non-null object.)                                                                                                                                                                           |

- section object parameter:

| name          | type                 | required  | sample value | description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| ------------- | -------------------- | --------- | ------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| product_items | array of JsonObjects | Yes       | -            | Used for multi-product messages. Array of objects, minimum 1 product per section, <br>maximum 30 products overall. Each product object contains the following fields:<br>product_retailer_id (String type, required, uniquely identifies the product in the catalog.<br>To obtain this ID, go to [Meta Commerce Manager](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/messages#interactive-object:~:text=go%20to%20the-,Meta%20Commerce%20Manager,-%2C%20select%20your%20account),<br>Select your account and the store you want to use, then click Catalog > Items,<br>Find the item you want to mention. The item ID appears below the item name) |
| rows          | array of JsonObjects | is        | -            | for list messages. A list of objects containing multiple lines. <br>You can have a total of 10 lines in your section. <br>Each line must have a title (maximum length: 24 characters)<br> and an ID (maximum length: 200 characters). <br>You can add a description (maximum length: 72 characters), but this is optional.                                                                                                                                                                                                                                                                                                                                               |
| title         | string               | condition | -            | The title of the option. <br>If the message has multiple options, it must be<br>maximum length: 24 characters.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |

10. reaction message parameters:

| Parameter name | Type       | Required | Sample value                                               | Description                                     |
| -------------- | ---------- | -------- | ---------------------------------------------------------- | ----------------------------------------------- |
| reaction       | JsonObject | No       | [Reference request example](#Mood message request example) | Mood message content, type=reaction is required |

- reaction object parameters:

| Parameter name | Type   | Required | Sample value | Description                                                                                   |
| -------------- | ------ | -------- | ------------ | --------------------------------------------------------------------------------------------- |
| message_id     | String | Yes      | -            | Message reply id, for example: wamid.HBgNODYxMzE2MzczMTQ2NxUCABIYEkVCQkE4NjdGRUE5RDgyQzg0RAA= |
| emoji          | String | Yes      | -            | Expression Example: "❤️"                                                                      |

11. Send interactive-payment messages

[Brazil API](https://github.com/nxtele/http-api-document-en/wiki/whats-app--Send-order-payments-API)

12. Bidding news

- bid_spec object parameters:

| Parameter name             | Type   | Required | Sample value | Description                                                                                                                                                                                                                                                |
| -------------------------- | ------ | -------- | ------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| per_message_bid_multiplier | Double | No       | 1.1          | Not required. Default: 1. Positive multiplier applied to template bid_amount. For example, 1.5 increases the maximum price by 50%; 0.5 decreases the maximum price by 50%; 1 (default) uses the template's original maximum price without any adjustments. |

13. direct_send_config custom template parameter name

- direct_send_config Object parameters:

| Parameter name | Type   | Required | Sample value          | Description |
| -------------- | ------ | -------- | --------------------- | ----------- |
| template_name  | String | Yes      | order_shipment_update | Text        |

## Request example

### Text message request example [via recipient] The following cases are similar

body(application/json) parameters:

```json
{
  "appkey": "f543ertg",
  "business_phone": "185xxxx8399",
  "messaging_product": "whatsapp",
  "recipient_type": "individual",
  "recipient": "HK.733742xxx25265",
  "type": "text",
  "text": {
    "body": "text-message-content",
    "preview_url": false
  }
}
```

### Send request contact information template message through recipient

body(application/json) parameters:

```json
{
  "appkey": "xxx",
  "business_phone": "xxx",
  "messaging_product": "whatsapp",
  "recipient_type": "individual",
  "recipient": "xxx",
  "type": "template",
  "template": {
    "name": "provide_info",
    "language": {
      "policy": "deterministic",
      "code": "en"
    },
    "components": []
  }
}
```

### Text message request example

body(application/json) parameters:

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

### Quote message request example

```json
{
  "appkey": "f543ertg",
  "business_phone": "185xxxx8399",
  "messaging_product": "whatsapp",
  "recipient_type": "individual",
  "to": "86136xxxx9759",
  "type": "text",
  "context": {
    "message_id": "<meta_message_id>"
  },
  "text": {
    "body": "text-message-content",
    "preview_url": false
  }
}
```

### Image message request example

body(application/json) parameters:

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
    "caption": "image test"
  }
}
```

### Video message request example

body(application/json) parameters:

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
    "caption": "video test"
  }
}
```

### Audio message request example

body(application/json) parameters:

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

### Document message request example

body(application/json) parameters:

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
    "filename": "document-test"
  }
}
```

### Example of sticker emoticon message request

body(application/json) parameters:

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

### Custom named parameters

body(application/json) parameters:

```json
{
  "appkey": "xxx",
  "business_phone": "xxx",
  "messaging_product": "whatsapp",
  "recipient_type": "individual",
  "to": "xxx",
  "type": "template",
  "template": {
    "name": "auth_param_next",
    "language": {
      "policy": "deterministic",
      "code": "en"
    },
    "components": [
      {
        "type": "body",
        "parameters": [
          {
            "type": "text",
            "parameter_name": "name",
            "text": "John"
          },
          {
            "type": "text",
            "parameter_name": "week",
            "text": "Thursday"
          }
        ]
      }
    ]
  }
}
```

### Template message request example

- UTILITY template message (notification type)

body(application/json) parameters:

```json
{
  "appkey": "xxxx",
  "business_phone": "1202xxxx388",
  "messaging_product": "whatsapp",
  "recipient_type": "individual",
  "to": "86188xxxxx977",
  "type": "template",
  "template": {
    "name": "wiz_id",
    "language": {
      "code": "id",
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
            "text": "hello world"
          }
        ]
      }
    ]
  }
}
```

- AUTHENTICATION template message (copy verification code message)

body(application/json) parameters:

```json
{
  "appkey": "f54xxxtg",
  "business_phone": "185xxxx8399",
  "messaging_product": "whatsapp",
  "recipient_type": "individual",
  "to": "86136xxxx9759",
  "type": "template",
  "template": {
    "name": "otp_test_02",
    "language": {
      "policy": "deterministic",
      "code": "zh_CN"
    },
    "components": [
      {
        "type": "body",
        "parameters": [
          {
            "type": "text",
            "text": "123456"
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
            "text": "123456"
          }
        ]
      }
    ]
  }
}
```

- MARKETING template message (quick reply to marketing message)

body(application/json) parameters:

```json
{
  "appkey": "aq4xxxfj",
  "business_phone": "120xxxx388",
  "messaging_product": "whatsapp",
  "recipient_type": "individual",
  "to": "86188xxxxx977",
  "type": "template",
  "template": {
    "name": "xy1029a",
    "language": {
      "code": "kk",
      "policy": "deterministic"
    },
    "components": [
      {
        "type": "body",
        "parameters": [
          {
            "type": "text",
            "text": "8:00"
          },
          {
            "type": "text",
            "text": "2023-01-01"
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
      }
    ]
  }
}
```

- Request contact details Template message

```json
{
  "appkey": "xxx",
  "business_phone": "xxx",
  "messaging_product": "whatsapp",
  "recipient_type": "individual",
  "recipient": "CN.736657536200390",
  "type": "template",
  "template": {
    "name": "contact_info",
    "language": {
      "policy": "deterministic",
      "code": "en"
    },
    "components": []
  }
}
```

- Limited time offer news

```json
{
  "appkey": "xxx",
  "business_phone": "xxx",
  "messaging_product": "whatsapp",
  "recipient_type": "individual",
  "to": "xxx",
  "type": "template",
  "template": {
    "name": "limited_time_offer_caribbean_pkg_2023",
    "language": {
      "code": "en_US"
    },
    "components": [
      {
        "type": "body",
        "parameters": [
          {
            "type": "text",
            "text": "Pablo"
          },
          {
            "type": "text",
            "text": "CARIBE25"
          }
        ]
      },
      {
        "type": "limited_time_offer",
        "parameters": [
          {
            "type": "limited_time_offer",
            "limited_time_offer": {
              "expiration_time_ms": 1758876236000
            }
          }
        ]
      },
      {
        "type": "button",
        "sub_type": "copy_code",
        "index": 0,
        "parameters": [
          {
            "type": "coupon_code",
            "coupon_code": "CARIBE25"
          }
        ]
      },
      {
        "type": "button",
        "sub_type": "url",
        "index": 1,
        "parameters": [
          {
            "type": "text",
            "text": "n3mtql"
          }
        ]
      }
    ]
  }
}
```

- Visit URL [dynamic URL] template message

```json
{
  "appkey": "xxx",
  "business_phone": "xxx",
  "messaging_product": "whatsapp",
  "recipient_type": "individual",
  "to": "xxx",
  "type": "template",
  "template": {
    "name": "website_url_demo",
    "language": {
      "policy": "deterministic",
      "code": "en"
    },
    "components": [
      {
        "type": "button",
        "sub_type": "URL",
        "parameters": [
          {
            "type": "text",
            "text": "login"
          }
        ]
      }
    ]
  }
}
```

- Make calls - Template messages

```json
{
  "appkey": "xxx",
  "business_phone": "xxx",
  "messaging_product": "whatsapp",
  "recipient_type": "individual",
  "to": "xxx",
  "type": "template",
  "template": {
    "name": "call_demo",
    "language": {
      "policy": "deterministic",
      "code": "en"
    },
    "components": []
  }
}
```

- Call via Whatsapp - Template

```json
{
  "appkey": "xxx",
  "business_phone": "xxx",
  "messaging_product": "whatsapp",
  "recipient_type": "individual",
  "to": "xxx",
  "type": "template",
  "template": {
    "name": "whatsapp_phone",
    "language": {
      "policy": "deterministic",
      "code": "en"
    },
    "components": [
      {
        "type": "button",
        "sub_type": "voice_call"
      }
    ]
  }
}
```

- MARKETING template message (catalogue)

body(application/json) parameters:

```json
{
  "appkey": "aq4xxxfj",
  "business_phone": "120xxxx388",
  "messaging_product": "whatsapp",
  "recipient_type": "individual",
  "to": "86188xxxxx977",
  "type": "template",
  "template": {
    "name": "xy_test_catalog01",
    "language": {
      "policy": "deterministic",
      "code": "zh_CN"
    },
    "components": [
      {
        "type": "button",
        "sub_type": "CATALOG",
        "index": 0,
        "parameters": [
          {
            "type": "action",
            "action": {
              "thumbnail_product_retailer_id": "jydq8qlspt"
            }
          }
        ]
      }
    ]
  }
}
```

- Send call permission application message-template message

```json
{
  "appkey": "xxx",
  "business_phone": "xxx",
  "messaging_product": "whatsapp",
  "recipient_type": "individual",
  "to": "xxx",
  "type": "template",
  "template": {
    "name": "sample_calling_done_ok",
    "language": {
      "policy": "deterministic",
      "code": "en_US"
    },
    "components": [
      {
        "type": "body",
        "parameters": [
          {
            "type": "text",
            "text": "DT00P4kL"
          }
        ]
      }
    ]
  }
}
```

- MARKETING template message (product)

body(application/json) parameters:

```json
{
  "appkey": "aq4xxxfj",
  "business_phone": "120xxxx388",
  "messaging_product": "whatsapp",
  "recipient_type": "individual",
  "to": "86188xxxxx977",
  "type": "template",
  "template": {
    "name": "mkt_test_glory",
    "language": {
      "policy": "deterministic",
      "code": "zh_CN"
    },
    "components": [
      {
        "type": "button",
        "sub_type": "mpm",
        "index": 0,
        "parameters": [
          {
            "type": "action",
            "action": {
              "thumbnail_product_retailer_id": "3qfw7ouze4",
              "sections": [
                {
                  "title": "Premium Packages",
                  "product_items": [
                    {
                      "product_retailer_id": "3qfw7ouze4"
                    }
                  ]
                }
              ]
            }
          }
        ]
      }
    ]
  }
}
```

- MARKETING template message (flow)

body(application/json) parameters:

```json
{
  "appkey": "aq4xxxfj",
  "business_phone": "120xxxx388",
  "messaging_product": "whatsapp",
  "recipient_type": "individual",
  "to": "86188xxxxx977",
  "type": "template",
  "template": {
    "name": "test_flow_start",
    "language": {
      "policy": "deterministic",
      "code": "zh_CN"
    },
    "components": [
      {
        "type": "header",
        "parameters": [
          {
            "type": "image",
            "image": {
              "id": "1398367154050711"
            }
          }
        ]
      },
      {
        "type": "button",
        "sub_type": "FLOW",
        "index": "0",
        "parameters": [
          {
            "type": "action",
            "action": {
              "flow_token": "FLOW_TOKEN"
            }
          }
        ]
      }
    ]
  }
}
```

### Interactive message request example

- Interactive messages (list)

```json
{
  "appkey": "f54xxxtg",
  "business_phone": "185xxxx8399",
  "messaging_product": "whatsapp",
  "recipient_type": "individual",
  "to": "86136xxxx9759",
  "type": "interactive",
  "interactive": {
    "type": "list",
    "header": {
      "type": "text",
      "text": "What to eat today"
    },
    "body": {
      "text": "Choose your favorite food"
    },
    "footer": {
      "text": "nxcloud"
    },
    "action": {
      "button": "Which of the following instant noodles do you like best?",
      "sections": [
        {
          "title": "Seafood",
          "rows": [
            {
              "id": "1",
              "title": "Seafood noodles",
              "description": "Shrimp and fish noodles"
            }
          ]
        },
        {
          "title": "Beef",
          "rows": [
            {
              "id": "2",
              "title": "Beef Noodles",
              "description": "Braised beef noodles"
            }
          ]
        },
        {
          "title": "Shiitake Mushroom",
          "rows": [
            {
              "id": "3",
              "title": "Chicken",
              "description": "Stewed Chicken Noodles with Mushrooms"
            }
          ]
        },
        {
          "title": "Rou Rou",
          "rows": [
            {
              "id": "4",
              "title": "Sauerkraut noodles",
              "description": "Mei Cai Pork Noodles"
            }
          ]
        },
        {
          "title": "Red Clear Soup",
          "rows": [
            {
              "id": "5",
              "title": "Tomato Egg",
              "description": "Tomato Beef Noodles"
            }
          ]
        }
      ]
    }
  }
}
```

- Interactive messaging (quick replies)

```json
{
  "appkey": "f54xxxtg",
  "business_phone": "185xxxx8399",
  "messaging_product": "whatsapp",
  "recipient_type": "individual",
  "to": "86136xxxx9759",
  "type": "interactive",
  "interactive": {
    "type": "button",
    "body": {
      "text": "If you could live your life over again, would you do it?"
    },
    "action": {
      "buttons": [
        {
          "type": "reply",
          "reply": {
            "id": "1",
            "title": "willing"
          }
        },
        {
          "type": "reply",
          "reply": {
            "id": "2",
            "title": "Unwilling"
          }
        }
      ]
    }
  }
}
```

- Interactive messages (visit URL)

```json
{
  "appkey": "f54xxxtg",
  "business_phone": "185xxxx8399",
  "messaging_product": "whatsapp",
  "recipient_type": "individual",
  "to": "86136xxxx9759",
  "type": "interactive",
  "interactive": {
    "type": "cta_url",
    "header": {
      "type": "image",
      "image": {
        "link": "https://www.nxcloud.com/img/kv_visual_01.a1d1602e.png"
      }
    },
    "body": {
      "text": " Drive international success for your business through our trusted industry leading partners. "
    },
    "footer": {
      "text": "nxcloud"
    },
    "action": {
      "name": "cta_url",
      "parameters": {
        "display_text": "NXCloud",
        "url": "https://www.nxcloud.com"
      }
    }
  }
}
```

- Interactive messages (catalogue)

```json
{
  "appkey": "f54xxxtg",
  "business_phone": "185xxxx8399",
  "messaging_product": "whatsapp",
  "recipient_type": "individual",
  "to": "86136xxxx9759",
  "type": "interactive",
  "interactive": {
    "type": "catalog_message",
    "body": {
      "text": "Thanks for your order! Tell us what address you’d like this order delivered to."
    },
    "action": {
      "name": "catalog_message",
      "parameters": {
        "thumbnail_product_retailer_id": "3qfw7ouze4"
      }
    }
  }
}
```

- Interactive messages (single product)

```json
{
  "appkey": "f54xxxtg",
  "business_phone": "185xxxx8399",
  "messaging_product": "whatsapp",
  "recipient_type": "individual",
  "to": "86136xxxx9759",
  "type": "interactive",
  "interactive": {
    "type": "product",
    "body": {
      "text": "optional body text"
    },
    "footer": {
      "text": "optional footer text"
    },
    "action": {
      "catalog_id": "129002493482066",
      "product_retailer_id": "3qfw7ouze4"
    }
  }
}
```

- Interactive messages (multiple products)

```json
{
  "appkey": "f54xxxtg",
  "business_phone": "185xxxx8399",
  "messaging_product": "whatsapp",
  "recipient_type": "individual",
  "to": "86136xxxx9759",
  "type": "interactive",
  "interactive": {
    "type": "product_list",
    "header": {
      "type": "text",
      "text": "header-content"
    },
    "body": {
      "text": "optional body text"
    },
    "footer": {
      "text": "optional footer text"
    },
    "action": {
      "catalog_id": "129002493482066",
      "product_retailer_id": "3qfw7ouze4",
      "sections": [
        {
          "title": "section-title",
          "product_items": [
            {
              "product_retailer_id": "3qfw7ouze4"
            },
            {
              "product_retailer_id": "cm2i4b15t7"
            }
          ]
        },
        {
          "title": "section-title",
          "product_items": [
            {
              "product_retailer_id": "3qfw7ouze4"
            }
          ]
        }
      ]
    }
  }
}
```

- Interactive messaging (request contact information)

```json
{
  "appkey": "xxx",
  "business_phone": "xxx",
  "messaging_product": "whatsapp",
  "recipient_type": "individual",
  "recipient": "CN.736657536200390",
  "type": "interactive",
  "interactive": {
    "type": "request_contact_info",
    "body": {
      "text": "Please provide your phone number so we can continue our conversation."
    },
    "action": {
      "name": "request_contact_info"
    }
  }
}
```

- Interactive messages (flow)

```json
{
  "appkey": "f54xxxtg",
  "business_phone": "185xxxx8399",
  "messaging_product": "whatsapp",
  "recipient_type": "individual",
  "to": "86136xxxx9759",
  "type": "interactive",
  "interactive": {
    "type": "flow",
    "body": {
      "text": "optional body text"
    },
    "footer": {
      "text": "optional footer text"
    },
    "action": {
      "name": "flow",
      "parameters": {
        "flow_message_version": "3",
        "flow_token": "AQAAAAACS5FpgQ_cAAAAAD0QI3s",
        "flow_id": "7524375840909375",
        "flow_cta": "Submit!",
        "flow_action": "navigate",
        "flow_action_payload": {
          "screen": "QUESTION_ONE",
          "data": {
            "demo": "5"
          }
        }
      }
    }
  }
}
```

### Mood message request example

body(application/json) parameters:

```json
{
  "appkey": "f54xxxtg",
  "business_phone": "185xxxx8399",
  "messaging_product": "whatsapp",
  "recipient_type": "individual",
  "to": "86136xxxx9759",
  "type": "reaction",
  "reaction": {
    "message_id": "<meta_message_id>",
    "emoji": "❤️"
  }
}
```

### Copy discount code message [voucher code] request example

body(application/json) parameters:

```json
{
  "appkey": "8exxxyos",
  "business_phone": "852xxxx3867",
  "messaging_product": "whatsapp",
  "recipient_type": "individual",
  "to": "86136xxxx9759",
  "type": "template",
  "template": {
    "name": "simon_six",
    "language": {
      "code": "en_US",
      "policy": "deterministic"
    },
    "components": [
      {
        "type": "button",
        "sub_type": "COPY_CODE",
        "index": 0,
        "parameters": [
          {
            "type": "coupon_code",
            "coupon_code": "123456"
          }
        ]
      }
    ]
  }
}
```

## Call via Whatsapp - Interactive

```json
{
  "appkey": "xxx",
  "business_phone": "xxx",
  "messaging_product": "whatsapp",
  "recipient_type": "individual",
  "to": "xxx",
  "type": "interactive",
  "interactive": {
    "type": "voice_call",
    "body": {
      "text": "You can call us on WhatsApp now for faster service!"
    },
    "action": {
      "name": "voice_call",
      "parameters": {
        "display_text": "Call on WhatsApp",
        "payload": "payload data"
      }
    }
  }
}
```

- Application for call permission - Interactive messages

```json
{
  "appkey": "h3xOXEVB",
  "business_phone": "6287868572678",
  "messaging_product": "whatsapp",
  "recipient_type": "individual",
  "to": "8613320237446",
  "type": "interactive",
  "interactive": {
    "type": "call_permission_request",
    "action": {
      "name": "call_permission_request"
    },
    "body": {
      "text": "We would like to call you to help support your query on Order No: ON-12853."
    }
  }
}
```

### Location message request example [non-template]

body(application/json) parameters:

```json
{
  "appkey": "xxx",
  "business_phone": "xxx",
  "messaging_product": "whatsapp",
  "recipient_type": "individual",
  "to": "xxx",
  "type": "location",
  "location": {
    "latitude": "22.550802897696343",
    "longitude": "113.93844723701477",
    "name": "Guangdong Shenzhen",
    "address": "Kexing Science Park"
  }
}
```

### Location message request example [template]

body(application/json) parameters:

```json
{
  "appkey": "xxx",
  "business_phone": "xxx",
  "messaging_product": "whatsapp",
  "recipient_type": "individual",
  "to": "xxx",
  "type": "template",
  "template": {
    "name": "location",
    "language": {
      "policy": "deterministic",
      "code": "en"
    },
    "components": [
      {
        "type": "header",
        "parameters": [
          {
            "type": "location",
            "location": {
              "latitude": "37.483307",
              "longitude": "122.148981",
              "name": "Pablo Morales",
              "address": "1 Hacker Way, Menlo Park, CA 94025"
            }
          }
        ]
      }
    ]
  }
}
```

### Send location request [The user clicks the button to obtain the user's location]

body(application/json) parameters:

```json
{
  "appkey": "xxx",
  "business_phone": "xxx",
  "messaging_product": "whatsapp",
  "recipient_type": "individual",
  "to": "xxx",
  "type": "interactive",
  "interactive": {
    "type": "location_request_message",
    "body": {
      "text": "sent location"
    },
    "action": {
      "name": "send_location"
    }
  }
}
```

### Carousel template message request example

body(application/json) parameters:

```json
{
  "appkey": "8exxxyos",
  "business_phone": "852xxxx3867",
  "messaging_product": "whatsapp",
  "recipient_type": "individual",
  "to": "86136xxxx9759",
  "type": "template",
  "template": {
    "name": "carousel_template_media_cards_v1",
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
            "text": "AAAA"
          },
          {
            "type": "text",
            "text": "BBB"
          },
          {
            "type": "text",
            "text": "CCC"
          }
        ]
      },
      {
        "type": "carousel",
        "cards": [
          {
            "components": [
              {
                "type": "header",
                "parameters": [
                  {
                    "type": "image",
                    "image": {
                      "id": "653936870328698"
                    }
                  }
                ]
              },
              {
                "type": "button",
                "index": 0,
                "parameters": [
                  {
                    "type": "payload",
                    "payload": "more-aloes"
                  }
                ],
                "sub_type": "quick_reply"
              },
              {
                "type": "button",
                "index": 1,
                "parameters": [
                  {
                    "type": "text",
                    "text": "blue-elf"
                  }
                ],
                "sub_type": "url"
              }
            ],
            "card_index": 0
          },
          {
            "components": [
              {
                "type": "header",
                "parameters": [
                  {
                    "type": "image",
                    "image": {
                      "id": "1118343899978698"
                    }
                  }
                ]
              },
              {
                "type": "button",
                "index": 0,
                "parameters": [
                  {
                    "type": "payload",
                    "payload": "more-crassulas"
                  }
                ],
                "sub_type": "quick_reply"
              },
              {
                "type": "button",
                "index": 1,
                "parameters": [
                  {
                    "type": "text",
                    "text": "buddhas-temple"
                  }
                ],
                "sub_type": "url"
              }
            ],
            "card_index": 1
          },
          {
            "components": [
              {
                "type": "header",
                "parameters": [
                  {
                    "type": "image",
                    "image": {
                      "id": "608602548800223"
                    }
                  }
                ]
              },
              {
                "type": "button",
                "index": 0,
                "parameters": [
                  {
                    "type": "payload",
                    "payload": "more-echeverias"
                  }
                ],
                "sub_type": "quick_reply"
              },
              {
                "type": "button",
                "index": 1,
                "parameters": [
                  {
                    "type": "text",
                    "text": "black-prince"
                  }
                ],
                "sub_type": "url"
              }
            ],
            "card_index": 2
          }
        ]
      }
    ]
  }
}
```

### Direct send [authentication custom verification code otp content]

```json
{
  "appkey": "xxx",
  "business_phone": "xxx",
  "messaging_product": "whatsapp",
  "recipient_type": "individual",
  "to": "xxx",
  "type": "text",
  "text": {
    "body": "This is you code: 809304,Don't share with anyone else."
  },
  "category": "authentication"
}
```

### Direct send [text plain text]

```json
{
  "appkey": "xxx",
  "business_phone": "xxx",
  "messaging_product": "whatsapp",
  "recipient_type": "individual",
  "to": "xxx",
  "type": "text",
  "text": {
    "body": "Hello, this is your new package. Please kindly check and receive it."
  },
  "category": "utility",
  "ttl_seconds": 600
}
```

### Direct send [text+link]

But link does not support setting the preview_url parameter

```json
{
  "appkey": "xxx",
  "business_phone": "xxx",
  "messaging_product": "whatsapp",
  "recipient_type": "individual",
  "to": "xxx",
  "type": "text",
  "text": {
    "body": "Hello, this is your new package. Please kindly check and receive it.you can click https://xxx.com"
  },
  "category": "utility",
  "ttl_seconds": 600
}
```

### Direct send 【voice_call】

```json
{
  "appkey": "xxx",
  "business_phone": "xxx",
  "messaging_product": "whatsapp",
  "recipient_type": "individual",
  "category": "utility",
  "to": "xxx",
  "type": "interactive",
  "interactive": {
    "action": {
      "name": "voice_call",
      "parameters": {
        "display_text": "Call support",
        "ttl_minutes": 5
      }
    },
    "body": {
      "text": "SIT-DS-CALL-PARAMS-20261021T072107Z: Your requested custom calling button check is ready."
    },
    "type": "voice_call"
  }
}
```

### Direct send [button multiple quick reply buttons]

```json
{
  "appkey": "xxx",
  "business_phone": "xxx",
  "messaging_product": "whatsapp",
  "recipient_type": "individual",
  "category": "utility",
  "to": "xxx",
  "type": "interactive",
  "interactive": {
    "type": "button",
    "body": {
      "text": "If you could live your life over again, would you do it? "
    },
    "header": {
      "type": "image",
      "image": {
        "link": "https://xxx.jpg"
      }
    },
    "action": {
      "buttons": [
        {
          "type": "reply",
          "reply": {
            "id": "1",
            "title": "willing"
          }
        },
        {
          "type": "reply",
          "reply": {
            "id": "2",
            "title": "Unwilling"
          }
        }
      ]
    }
  }
}
```

### Direct send 【cta_url】

```json
{
  "appkey": "xxx",
  "business_phone": "xxx",
  "messaging_product": "whatsapp",
  "recipient_type": "individual",
  "category": "utility",
  "to": "xxx",
  "type": "interactive",
  "interactive": {
    "type": "cta_url",
    "header": {
      "type": "text",
      "text": "header text nxcloud"
    },
    "body": {
      "text": " Drive international success for your business through our trusted industry leading partners. "
    },
    "footer": {
      "text": "nxcloud"
    },
    "action": {
      "name": "cta_url",
      "parameters": {
        "display_text": "NXCloud",
        "url": "https://www.nxcloud.com"
      }
    }
  }
}
```

### Direct send [cta_url] header.image

```json
{
  "appkey": "xxx",
  "business_phone": "xxx",
  "messaging_product": "whatsapp",
  "recipient_type": "individual",
  "category": "utility",
  "to": "xxx",
  "type": "interactive",
  "interactive": {
    "type": "cta_url",
    "header": {
      "type": "image",
      "image": {
        "link": "https://xxx.jpg"
      }
    },
    "body": {
      "text": " Drive international success for your business through our trusted industry leading partners. "
    },
    "footer": {
      "text": "nxcloud"
    },
    "action": {
      "name": "cta_url",
      "parameters": {
        "display_text": "NXCloud",
        "url": "https://www.nxcloud.com"
      }
    }
  }
}
```

### Direct send custom template name

```json
{
  "appkey": "xxx",
  "business_phone": "xxx",
  "messaging_product": "whatsapp",
  "recipient_type": "individual",
  "to": "xxx",
  "type": "text",
  "text": {
    "body": "Hello, this is your new package. Please kindly check and receive it."
  },
  "category": "utility",
  "direct_send_config": {
    "template_name": "order_shipment_update"
  }
}
```

### Bidding message [Dynamic adjustment of maximum bid]

In this example, a multiplier of 1.5 increases the template's bid_amount by 50%. bid_amount is 2000, then the effective maximum price of this message is 3000.

```json
{
  "appkey": "xxx",
  "business_phone": "xxx",
  "messaging_product": "whatsapp",
  "recipient_type": "individual",
  "to": "xxx",
  "type": "template",
  "template": {
    "name": "bid_spec",
    "language": {
      "policy": "deterministic",
      "code": "en"
    },
    "components": []
  },
  "bid_spec": {
    "per_message_bid_multiplier": "1.5"
  }
}
```

### Group chat message

Only supports 1. Text message 2. Media message 3. Text message template 4. Media message template
Unsupported message types: 1. Call 2. Limited time message 3. Identity verification 4. Interactive message

```json
{
  "appkey": "8eoKFyos",
  "business_phone": "85238533859",
  "messaging_product": "whatsapp",
  "recipient_type": "group",
  "to": "Y2FwaV9ncm91cDo4NTIzODUzMzg1OToxMjAzNjM0Mjg3ODMwODUyODMZD",
  "type": "template",
  "template": {
    "name": "chooi_maxis",
    "language": {
      "policy": "deterministic",
      "code": "en"
    },
    "components": []
  }
}
```

## Response parameters

| Parameter name | Type       | Description                |
| -------------- | ---------- | -------------------------- |
| code           | Integer    | result encoding            |
| data           | JsonObject | request result             |
| message        | String     | request result description |

### Sent successfully

- data object parameters:

| Parameter name    | Type                      | Description                |
| ----------------- | ------------------------- | -------------------------- |
| messaging_product | String                    | Communication channel type |
| messages          | array[message JsonObject] | message sequence           |

- message object parameter:

| Parameter name | Type   | Description                       |
| -------------- | ------ | --------------------------------- |
| id             | String | Unique ID generated by the system |

## Response example

### Success Example

```json
{
  "code": 0,
  "message": "Success",
  "data": {
    "messaging_product": "whatsapp",
    "messages": [
      {
        "id": "wamid.18857e85eff8438caea378a54f1e9220"
      }
    ]
  },
  "traceId": "409038383a8a4812a82ccd7e3a6f33b5"
}
```

### Failure example

```json
{
  "code": 9003,
  "message": "Customer APP does not exist / Status is unavailable",
  "traceId": "5598e59e500d4a77b0c298be3ad81644"
}
```

## Response code description

| code      | message                                             | solution                                                                                                                                                       |
| --------- | --------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 0         | Success                                             |
| -1        | Failure                                             | Please contact technical personnel to troubleshoot the problem                                                                                                 |
| 1000~100X | Authentication failed                               | See the API authentication section for details                                                                                                                 |
| 1100      | Customer does not exist / Status is unavailable     | The account status is abnormal, please contact the salesperson to handle the account problem                                                                   |
| 1102      | Insufficient balance                                | The account balance is insufficient, please contact the salesperson to recharge.                                                                               |
| 9000      | Request parameter error                             | The parameter is missing, please check the required parameters                                                                                                 |
| 9001      | System business error                               | System business error, please contact technical personnel to troubleshoot the problem                                                                          |
| 9002      | Phone number error                                  | Illegal number, please check the correctness of the number                                                                                                     |
| 9003      | Customer APP does not exist / Status is unavailable | The application status is abnormal (does not exist/disabled), contact the business personnel to handle the cloud platform application creation/disabling issue |
| 9004      | Destination not enabled on your rate plan.          | The application does not have a corresponding country quotation. Contact the sales personnel to handle the application quotation issue.                        |
| 9017      | App sending frequency exceeded the threshold        | App sending frequency exceeded the threshold                                                                                                                   |
| 10003     | WhatsApp business phone is not bind app             | This WhatsApp number is not bound to the app. Please contact the business personnel to handle the binding operation of the app and mobile phone number.        |
| 10005     | WhatsApp Template does not exist or low quality     | WhatsApp Template does not exist or low quality                                                                                                                |

## Template language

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
| German        | de    |     | Hausa      | ha   |     | Vietnamese       | vi    |
| Malayalam     | ml    |     | Zulu       | zu   |     |                  |
