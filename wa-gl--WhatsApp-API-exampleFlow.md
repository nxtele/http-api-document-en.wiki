# Custom endpoint WhatsApp Flow complete access example

This article takes the "Loan Application (Loan)" flow as an example to explain the complete process of creating a flow, uploading a public key, publishing the flow, creating a template and sending a message.

> The `appkey`, phone number, Flow ID, `flow_token`, Endpoint URL and key in this article are placeholder examples. Please replace with your own configuration.

## 1. Access process

```text
Deploy Endpoint → Create Flow → Upload Public Key → Upload Flow JSON → Publish Flow
      → Create a Flow template or send an interactive message → User submits a Flow → Webhook to receive a receipt
```

Please confirm before accessing:

1. Created Nxcloud WhatsApp application and obtained `appkey`.
2. The service number has been activated. The number must contain the country code without `+`, such as `xxx`.
3. An HTTPS Endpoint accessible from the public network has been deployed and supports `POST`.
4. Endpoint has been implemented according to [WhatsApp Flows Endpoint Development Guide](https://github.com/nxtele/http-api-document-en/wiki/wa-gl--WhatsApp-API-endpointFlow) to implement encryption, decryption and `ping`, `INIT`, and `data_exchange` actions.
5. All Nxcloud APIs follow [API interface calling convention](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics).

## 2. Create Flow and bind Endpoint

Call [Create Flow](https://github.com/nxtele/http-api-document-en/wiki/wa-gl--WhatsApp-API-createFlow), the initial state of the new Flow is `DRAFT`.

- URL: `https://api2.nxcloud.com/v1/wa/m/flows/createFlow`
- Method: `POST`
- Content-Type: `application/json`

```json
{
  "appkey": "<YOUR_APPKEY>",
  "messaging_product": "whatsapp",
  "phone": "xxx",
  "name": "loan_flow_endpoint",
  "categories": ["LEAD_GENERATION"],
  "endpoint_uri": "https://example.com/wa/flows/endpoint"
}
```

Save the `data.id` in the successful response, and use the `flow_id` uniformly in subsequent interfaces:

```json
{
  "code": 0,
  "message": "Success",
  "data": {
    "id": "<FLOW_ID>",
    "success": true,
    "validation_errors": []
  },
  "traceId": "<TRACE_ID>"
}
```

## 3. Upload the business public key

The AES key in the Flow request is encrypted by the business public key. Please call [Upload Business Public Key](https://github.com/nxtele/http-api-document-en/wiki/wa-gl--WhatsApp-API-uploadPublicKey) to upload the public key; **Private keys are only saved on the Endpoint server**.

The public key must be in PEM format. Use `\r\n` to represent a newline in JSON:

```json
{
  "appkey": "<YOUR_APPKEY>",
  "messaging_product": "whatsapp",
  "phone": "xxx",
  "business_public_key": "-----BEGIN PUBLIC KEY-----\r\n<BASE64_PUBLIC_KEY>\r\n-----END PUBLIC KEY-----"
}
```

After the upload is completed, the query public key status should be `VALID`. The uploaded public key must be paired with the Endpoint private key; otherwise Endpoint cannot decrypt the request.

## 4. Upload Flow JSON and publish

### 4.1 Upload Flow JSON

Call [Update Flow JSON](https://github.com/nxtele/http-api-document-en/wiki/wa-gl--WhatsApp-API-updateFlowJson) to upload a JSON file.

```bash
curl --location --request POST 'https://api2.nxcloud.com/v1/wa/m/flows/updateFlowJson' \
  --header 'accessKey: <ACCESS_KEY>' \
  --header 'ts: <TIMESTAMP_MS>' \
  --header 'bizType: 2' \
  --header 'action: updateFlowJson' \
  --header 'sign: <SIGN>' \
  --form 'file=@"/path/to/loan-flow.json"' \
  --form 'flow_id=<FLOW_ID>' \
  --form 'messaging_product=whatsapp'
```

`validation_errors` in the return must be empty.

### 4.2 Dynamic field requirements

If Flow JSON uses `${data.amount}` or `${data.tenure}`, data with the same name and type must be provided during actual runtime. `__example__` is only used for Builder preview and cannot automatically become a mobile option.

```json
{
  "screen": "LOAN",
  "data": {
    "amount": [
      { "id": "amount1", "title": "720,000" },
      { "id": "amount2", "title": "320,000" }
    ],
    "tenure": [
      { "id": "months12", "title": "12 months" },
      { "id": "months24", "title": "24 months" }
    ],
    "emi": "30,000",
    "rate": "9% pa",
    "selected_amount": "amount1",
    "selected_tenure": "months24"
  }
}
```

### 4.3 Release Flow

After verification, call [Publish Flow](https://github.com/nxtele/http-api-document-en/wiki/wa-gl--WhatsApp-API-publishFlow):

```json
{
  "appkey": "<YOUR_APPKEY>",
  "flow_id": "<FLOW_ID>",
  "messaging_product": "whatsapp"
}
```

Only when the Flow status is `PUBLISHED` can it be used to produce templates and interactive messages.

## 5. Select startup method

| Startup method   | `flow_action`   | Whether to call Endpoint `INIT` when opening | First screen data source    | Applicable scenarios                                                  |
| ---------------- | --------------- | -------------------------------------------- | --------------------------- | --------------------------------------------------------------------- |
| Predefined pages | `navigate`      | No                                           | Send data in request        | Data is determined before sending                                     |
| Network request  | `data_exchange` | Yes                                          | Endpoint encrypted response | Price, inventory or user information needs to be queried in real time |

> `navigate` does not call Endpoint `INIT`. Therefore, when the first screen option is empty, it usually means that the dynamic field is not provided in the request; please use `data_exchange` when you need real-time data.

## 6. Create Flow template

Call [Create message template asynchronously](https://github.com/nxtele/http-api-document-en/wiki/wa-gl--WhatsApp-API-createTemplateAsync). Only after the template is approved can it actively reach users.

### 6.1 Predefined page template (`navigate`)

`navigate_screen` must be the entry page ID of Flow:

```json
{
  "appkey": "<YOUR_APPKEY>",
  "messaging_product": "whatsapp",
  "business_phone": "xxx",
  "category": "MARKETING",
  "name": "loan_flow_navigate",
  "language": "en",
  "components": [
    { "type": "BODY", "text": "View your loan options" },
    {
      "type": "BUTTONS",
      "buttons": [
        {
          "type": "FLOW",
          "text": "View Flow",
          "flow_id": "<FLOW_ID>",
          "flow_action": "navigate",
          "navigate_screen": "LOAN"
        }
      ]
    }
  ]
}
```

### 6.2 Network request template (`data_exchange`)

Do not pass `navigate_screen`. After the user clicks the template button, WhatsApp will request the Endpoint:

```json
{
  "appkey": "<YOUR_APPKEY>",
  "messaging_product": "whatsapp",
  "business_phone": "xxx",
  "category": "MARKETING",
  "name": "loan_flow_exchange",
  "language": "en",
  "components": [
    { "type": "BODY", "text": "View your loan options" },
    {
      "type": "BUTTONS",
      "buttons": [
        {
          "type": "FLOW",
          "text": "View Flow",
          "flow_id": "<FLOW_ID>",
          "flow_action": "data_exchange"
        }
      ]
    }
  ]
}
```

## 7. Send Flow template message

### 7.1 Send `navigate` template

`flow_action_data` is used to pass in the first screen runtime data, and the fields must be consistent with the `${data.xxx}` of Flow JSON:

```json
{
  "appkey": "<YOUR_APPKEY>",
  "business_phone": "xxx",
  "messaging_product": "whatsapp",
  "recipient_type": "individual",
  "to": "xxx",
  "type": "template",
  "template": {
    "name": "loan_flow_navigate",
    "language": { "policy": "deterministic", "code": "en" },
    "components": [
      {
        "type": "button",
        "sub_type": "flow",
        "index": "0",
        "parameters": [
          {
            "type": "action",
            "action": {
              "flow_token": "<FLOW_TOKEN>",
              "flow_action_data": {
                "amount": [{ "id": "amount1", "title": "720,000" }],
                "tenure": [{ "id": "months12", "title": "12 months" }],
                "emi": "30,000",
                "rate": "9% pa",
                "selected_amount": "amount1",
                "selected_tenure": "months12"
              }
            }
          }
        ]
      }
    ]
  }
}
```

### 7.2 Send `data_exchange` template

Only pass `flow_token`, do not pass `flow_action_data`:

```json
{
  "appkey": "<YOUR_APPKEY>",
  "business_phone": "xxx",
  "messaging_product": "whatsapp",
  "recipient_type": "individual",
  "to": "xxx",
  "type": "template",
  "template": {
    "name": "loan_flow_exchange",
    "language": { "policy": "deterministic", "code": "en" },
    "components": [
      {
        "type": "button",
        "sub_type": "flow",
        "index": "0",
        "parameters": [
          {
            "type": "action",
            "action": { "flow_token": "<FLOW_TOKEN>" }
          }
        ]
      }
    ]
  }
}
```

## 8. Sending interactive flow messages within user sessions

Interactive messages are only available within the WhatsApp user conversation window; please use approved templates outside the window.

### 8.1 Send `navigate` interactive message

`flow_action_payload` can only contain `screen` and `data`. `data` must be a string after serialization of a non-empty JSON object, and fields such as `amount` and `tenure` cannot be placed directly.

```json
{
  "appkey": "<YOUR_APPKEY>",
  "business_phone": "xxx",
  "messaging_product": "whatsapp",
  "recipient_type": "individual",
  "to": "xxx",
  "type": "interactive",
  "interactive": {
    "type": "flow",
    "body": { "text": "Select your loan options" },
    "footer": { "text": "Your brand" },
    "action": {
      "name": "flow",
      "parameters": {
        "flow_message_version": "3",
        "flow_token": "<FLOW_TOKEN>",
        "flow_id": "<FLOW_ID>",
        "flow_cta": "View options",
        "flow_action": "navigate",
        "flow_action_payload": {
          "screen": "LOAN",
          "data": "{\"amount\":[{\"id\":\"amount1\",\"title\":\"720,000\"}],\"tenure\":[{\"id\":\"months12\",\"title\":\"12 months\"}],\"emi\":\"30,000\",\"rate\":\"9% pa\",\"selected_amount\":\"amount1\",\"selected_tenure\":\"months12\"}"
        }
      }
    }
  }
}
```

### 8.2 Send `data_exchange` interactive message

Do not pass `flow_action_payload`:

```json
{
  "appkey": "<YOUR_APPKEY>",
  "business_phone": "xxx",
  "messaging_product": "whatsapp",
  "recipient_type": "individual",
  "to": "xxx",
  "type": "interactive",
  "interactive": {
    "type": "flow",
    "body": { "text": "Select your loan options" },
    "footer": { "text": "Your brand" },
    "action": {
      "name": "flow",
      "parameters": {
        "flow_message_version": "3",
        "flow_token": "<FLOW_TOKEN>",
        "flow_id": "<FLOW_ID>",
        "flow_cta": "View options",
        "flow_action": "data_exchange"
      }
    }
  }
}
```

## 9. Receive Flow submission receipt

After the user completes the flow, the webhook receives `interactive.nfm_reply`. `response_json` is stringified JSON, which should be parsed first and verified with `flow_token` and the business context saved when initiating the message.

```json
{
  "app_id": "10354",
  "business_phone": "xxx",
  "channel": 2,
  "contacts": [
    {
      "parent_user_id": "MX.ENT.xxx",
      "profile": {
        "name": "xxx"
      },
      "user_id": "MX.xxx",
      "wa_id": "xxx"
    }
  ],
  "merchant_phone": "xxx",
  "messages": [
    {
      "context": {
        "from": "xxx",
        "id": "222a0183e4ac40fbaf3d43b9eabe2046",
        "meta_message_id": "wamid.HBgNNTIxNzQ0OTEwNzU2MBUCABEYEkU2QTE4QTdGQ0Q1NkVDMDAxRQA="
      },
      "cost": {
        "cdr_type": 1,
        "currency": "USD",
        "direction": 2,
        "foreign_price": 0,
        "message_id": "wamid.HBgNNTIxNzQ0OTEwNzU2MBUCABIYFDNBMjgwMUNBRTZEMzQxNDNEQUU0AA==",
        "price": 0
      },
      "from": "xxx",
      "from_parent_user_id": "MX.ENT.xxx",
      "from_user_id": "MX.xxx",
      "id": "wamid.HBgNNTIxNzQ0OTEwNzU2MBUCABIYFDNBMjgwMUNBRTZEMzQxNDNEQUU0AA==",
      "interactive": {
        "nfm_reply": {
          "response_json": "{\"flow_token\":\"a7231162178448668cd309893e5b873c\"}",
          "body": "Sent",
          "name": "flow"
        },
        "type": "nfm_reply"
      },
      "timestamp": "1794807708",
      "type": "interactive"
    }
  ],
  "messaging_product": "whatsapp",
  "metadata": {
    "display_phone_number": "xxx",
    "phone_number_id": "xxx"
  },
  "wabaId": "xxx"
}
```

## 10. Checklist

- [ ] Flow status is `PUBLISHED`.
- [ ] The public key is uploaded successfully and matches the Endpoint private key.
- [ ] Endpoint is public network HTTPS, and the health check has passed.
- [ ] Endpoint returns HTTP `200` and original Base64 ciphertext when successful; returns HTTP `421` when decryption fails.
- [ ] Endpoint received `INIT` when `data_exchange` started.
- [ ] When `navigate` is started, the send request already contains all the required fields of `${data.xxx}`.
- [ ] The interactive `navigate`'s `flow_action_payload.data` is a non-empty, stringified JSON.
- [ ] The `screen` returned by the Endpoint exists in the Flow `routing_model`.
- [ ] Webhook can correctly parse `nfm_reply.response_json`.

## 11. Frequently Asked Questions

| Phenomenon                                           | Common causes                                                                                | Solutions                                                                                                  |
| ---------------------------------------------------- | -------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| The page is opened but the drop-down option is empty | `navigate` does not transmit the dynamic data of the first screen.                           | Add `flow_action_data` to the template message; add `flow_action_payload.data` to the interactive message. |
| Endpoint did not receive `INIT`                      | `navigate` was used.                                                                         | Change to `data_exchange`; the template method needs to create and approve the template.                   |
| `Unexpected key "amount" on flow_action_payload`     | Dynamic fields are placed directly under `flow_action_payload`.                              | Use two-layer structure of `screen` and stringified `data`.                                                |
| Meta health check returns 421                        | The private key is missing, has a wrong format, or the public and private keys do not match. | Check if the PKCS#8 private key matches the uploaded public key.                                           |
| Client prompts that the response is not Base64       | Endpoint returned a unified response wrapper or clear text JSON.                             | Endpoint only returns the encrypted Base64 string.                                                         |
