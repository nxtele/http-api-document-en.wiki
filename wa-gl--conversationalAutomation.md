# Dialogue components (opening remarks and shortcut commands)

Conversational Components are used to enhance the interactive experience between WhatsApp users and business numbers. Currently, they support two types of capabilities:

- Prompts: clickable preset text displayed when chatting with a user for the first time
- Shortcut commands (Commands): commands and instructions visible when the user enters `/` in the conversation

##Presentation form

- This experience may appear differently on different devices

<img width="657" height="333" alt="image" src="https://github.com/user-attachments/assets/b519a040-8963-4488-9ef1-1b88bbe44903" />

## Application scenarios

### Prompts

- An opener is a customizable, tappable text string that appears in a message conversation when you first chat with a user. For example: "Plan a trip" or "Make a fitness plan."
- Opening lines are great for starting service interactions, such as customer support or account services. For example, you can embed a WhatsApp button on your app or website.
- When users tap the button, they will be redirected to the WhatsApp interface where they can choose from a series of customizable prompts on how to interact with your service.
- When the user taps the opener, a standard Message Received webhook is triggered. The prologue string is assigned to the body property in the Payload.

### Shortcut commands (commands)

- A command consists of the command itself and a prompt that tells the user what to expect when the command is used.
- For example, you can define the following command: /imagine - Create images using a text prompt
- When a WhatsApp user types /imagine cars racing on Mars, a message receiving webhook is triggered containing that complete text string (assigned to the body property).
- You can then generate and return an image of racing on Mars.

## Capability limitations

### Prompts

- A single business phone number can be configured with up to `4` opening lines
- Maximum length of each opening line is `80` characters
- No support for emoticons
- If a WhatsApp user taps a universal link with prefilled text (i.e. wa.me link or api.whatsapp.com link), the opener's UI will automatically close.

### Shortcut commands (commands)

- A single business phone number can be configured with up to `30` shortcut commands
- `command_name` up to `32` characters
- `command_description` up to `256` characters
- No support for emoticons

## Function

This API contains 2 interfaces:

```text
// Set up dialogue components-opening remarks and shortcut commands
/api/wa/updateConversationalAutomation

// Get dialogue components-opening remarks and shortcut commands
/api/wa/getConversationalAutomation
```

## Authentication mechanism

For authentication rules, please refer to the address: [API interface calling convention](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics)

## Request parameters

### header parameters

| Parameter name | Type   | Required | Example value                    | Description                                                                                                                     |
| -------------- | ------ | -------- | -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| accessKey      | String | Yes      | fme2na3kdi3ki                    | User ID                                                                                                                         |
| ts             | String | Yes      | 1655710885431                    | The timestamp of the current request (milliseconds), the server allows the client to request a maximum time error of 60 seconds |
| bizType        | String | Yes      | 2                                | WhatsApp business type, fixed value `2`                                                                                         |
| action         | String | Yes      | mt                               | WhatsApp business operation, fixed value `mt`                                                                                   |
| sign           | String | Yes      | 6e9506557d1f289501d333ee2c365826 | API input parameter signature, see the authentication document                                                                  |

---

## Set up dialogue components-opening remarks and shortcut commands

Used to configure prompts (`prompts`) and shortcut commands (`commands`) for the specified merchant WhatsApp number.

### Interface

- URL: `https://api2.nxcloud.com/api/wa/updateConversationalAutomation`
- Method: `POST`
- Content-Type: `application/json`
- Authentication required: `Yes`

### body parameters

| Parameter name                 | Type     | Required | Example value                         | Description                                                                    |
| ------------------------------ | -------- | -------- | ------------------------------------- | ------------------------------------------------------------------------------ |
| appkey                         | String   | Yes      | xxx                                   | Apply appkey                                                                   |
| business_phone                 | String   | Yes      | xxx                                   | Merchant WhatsApp number (requires country code)                               |
| messaging_product              | String   | Yes      | whatsapp                              | Fixed value `whatsapp`                                                         |
| prompts                        | String[] | No       | `["Book a flight","plan a vacation"]` | A list of opening lines, up to `4`, each of which can be up to `80` characters |
| commands                       | Object[] | No       | See request example                   | Shortcut command list, up to `30` items                                        |
| commands[].command_name        | String   | Yes      | tickets                               | Command name, up to `32` characters                                            |
| commands[].command_description | String   | Yes      | Book flight tickets                   | Command description, up to `256` characters                                    |

Description:

- `prompts` and `commands` can be configured as needed, either or both
- Related text does not support emoticons

### Request example

#### Set opening remarks and shortcut commands

```json
{
  "appkey": "xxx",
  "messaging_product": "whatsapp",
  "business_phone": "xxx",
  "prompts": ["Book a flight", "plan a vacation"],
  "commands": [
    {
      "command_name": "tickets",
      "command_description": "Book flight tickets"
    },
    {
      "command_name": "hotel",
      "command_description": "Book hotel"
    }
  ]
}
```

#### Set the opening statement

```json
{
  "appkey": "xxx",
  "messaging_product": "whatsapp",
  "business_phone": "xxx",
  "prompts": ["Book a flight", "plan a vacation"]
}
```

#### Clear opening remarks and shortcut commands

```json
{
  "appkey": "xxx",
  "messaging_product": "whatsapp",
  "business_phone": "xxx",
  "prompts": [],
  "commands": []
}
```

### Response results

| Parameters    | Description                  |
| ------------- | ---------------------------- |
| `code`        | Status code, 0 means success |
| `message`     | response message             |
| `data` object | Return data                  |

#### data object

| Parameters | Description                                                                                                              |
| ---------- | ------------------------------------------------------------------------------------------------------------------------ |
| `success`  | Boolean value. Returns `true` when set successfully                                                                      |
| `error`    | Error object. Returned when downstream verification fails. Common fields include `code`, `message`, `type`, `fbtrace_id` |

### Response example

Success:

```json
{
  "code": 0,
  "data": {
    "success": true
  },
  "message": "success"
}
```

Failure:

```json
{
  "code": 0,
  "data": {
    "error": {
      "code": 100.0,
      "message": "(#100) Param prompts[1] must be at most 80 characters long.",
      "type": "OAuthException",
      "fbtrace_id": "Ar7-8qcpU3GzpuNgrb5TfJW"
    }
  },
  "message": "success"
}
```

---

## Get dialogue components-opening remarks and shortcut commands

Used to query the currently configured opening lines and shortcut commands for a specified merchant’s WhatsApp number.

### Interface

- URL: `https://api2.nxcloud.com/api/wa/getConversationalAutomation`
- Method: `POST`
- Content-Type: `application/json`
- Authentication required: `Yes`

### body parameters

| Parameter name    | Type   | Required | Example value | Description                                      |
| ----------------- | ------ | -------- | ------------- | ------------------------------------------------ |
| appkey            | String | Yes      | xxx           | Apply appkey                                     |
| business_phone    | String | Yes      | xxx           | Merchant WhatsApp number (requires country code) |
| messaging_product | String | Yes      | whatsapp      | Fixed value `whatsapp`                           |

### Request example

```json
{
  "appkey": "xxx",
  "messaging_product": "whatsapp",
  "business_phone": "xxx"
}
```

### Response parameters

| Parameter name | Type    | Description                                           |
| -------------- | ------- | ----------------------------------------------------- |
| code           | Integer | Result encoding                                       |
| data           | Object  | request result (may contain downstream error objects) |
| message        | String  | Request result description                            |

#### data Object

| Parameter name            | Type    | Description                                                  |
| ------------------------- | ------- | ------------------------------------------------------------ |
| id                        | Integer | The downstream ID corresponding to the business phone number |
| conversational_automation | Object  | The currently configured conversational component object     |

#### conversational_automation Object

| Parameter name         | Type                  | Description                                |
| ---------------------- | --------------------- | ------------------------------------------ |
| enable_welcome_message | Boolean               | Whether to enable the welcome message      |
| id                     | Integer               | Dialog component configuration ID          |
| prompts                | Array[String]         | List of currently configured opening lines |
| commands               | Array[command Object] | Currently configured shortcut command list |

#### Command Object

| Parameter name      | Type   | Description         |
| ------------------- | ------ | ------------------- |
| command_name        | String | Command name        |
| command_description | String | Command description |

### Response example

#### Configured dialogue component

```json
{
  "code": 0,
  "data": {
    "conversational_automation": {
      "enable_welcome_message": false,
      "id": "1707588057223674",
      "prompts": ["Book a flight", "plan a vacation"],
      "commands": [
        {
          "command_name": "tickets",
          "command_description": "Book flight tickets"
        },
        {
          "command_name": "hotel",
          "command_description": "Book hotel"
        }
      ]
    },
    "id": "661162737077678"
  },
  "message": "success"
}
```

#### Dialog component not configured

```json
{
  "code": 0,
  "data": {
    "id": "107327795550855"
  },
  "message": "success"
}
```

## Notes on docking

1. `messaging_product` is fixed to `whatsapp`.
2. `prompts` is used to configure opening statements, up to `4`, each of which can be up to `80` characters.
3. `commands` is used to configure shortcut commands, up to `30`; among which `command_name` can be up to `32` characters, and `command_description` can be up to `256` characters.
4. Neither the opening remarks nor the shortcut command text support emoticons.
5. `code == 0` only means that the open platform interface call is successful; if `data.error` exists in the return body, it still needs to be handled according to the downstream error.
6. After the user clicks on the opening statement or enters a shortcut command, it will be called back to the message Webhook in the form of a normal text message.

## Test verification

Once the conversation components are configured, to test them, open the WhatsApp client and start a chat to your business phone number.
For starters, if you currently have a chat conversation with the business phone number, you must first delete the chat conversation:

1. Open the conversation in WhatsApp client.
2. Tap the business phone number's home page.
3. Tap Clear chat > ​​Clear all messages.
4. Delete the chat.
5. Start a new chat conversation with the business.
   You can then send a message to that business phone number to test your opening line.
