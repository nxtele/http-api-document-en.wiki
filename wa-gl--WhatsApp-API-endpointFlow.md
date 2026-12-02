# WhatsApp Flows Endpoint Development Guide

This article is intended for customers who need to develop WhatsApp Flows Endpoint by themselves, explaining endpoint deployment, key configuration, request decryption, action processing, response encryption and joint debugging requirements.

> The Flow endpoint is not an ordinary business API: both requests and responses use encrypted data. The successful response must be **original Base64 text** and cannot be wrapped into a unified response structure such as `{ "code": 0, "data": ... }`.

## 1. Access overview

```text
WhatsApp client
  → POST HTTPS Flow Endpoint (encrypted_flow_data/encrypted_aes_key/initial_vector)
  → Endpoint: RSA decrypts AES key → AES-GCM decrypts Payload → Execute business action
  ← Endpoint: AES-GCM encrypted response JSON → Base64 plain text
WhatsApp client
```

Two configurations need to be completed before access:

1. Generate a pair of RSA keys; upload the **public key** to the corresponding WhatsApp phone number; the private key is only saved on the server.
2. Fill in the HTTPS Endpoint URL accessible from the public network on the Meta Flow configuration page.

Endpoint must support `POST`, have valid TLS/SSL certificates, respond promptly, and allow access to Meta requests.

## 2. Upload the public key

The public key must be in PEM format, for example:

```text
-----BEGIN PUBLIC KEY-----
<Base64 public key content>
-----END PUBLIC KEY-----
```

When uploading the business public key API through Nxcloud, pass in the number (with country code) and `business_public_key`. For authentication, request headers and response formats, please refer to the "WhatsApp-API-uploadPublicKey" document delivered with the interface information.

Please keep the private key paired with the uploaded public key. Flow requests cannot be decrypted when the private key is incorrect, the private key is not loaded, or the public and private keys do not match.

## 3. Private key security configuration

The private key must be **PKCS#8 PEM**. Please only write to the key management system, environment variables, or restricted configuration center of your deployment environment; do not commit to the code base, do not put in the front end, and do not log to the log.

## 4. HTTP request and response conventions

### 4.1 Request body

When Meta calls the endpoint, the request body is JSON:

```json
{
  "encrypted_flow_data": "<Base64 AES-GCM ciphertext>",
  "encrypted_aes_key": "<Base64 RSA-OAEP ciphertext>",
  "initial_vector": "<Base64 12-byte IV>"
}
```

Field description:

| Field                 | Description                                               |
| --------------------- | --------------------------------------------------------- |
| `encrypted_flow_data` | Request payload encrypted using AES-GCM.                  |
| `encrypted_aes_key`   | AES key encrypted using the business public key RSA-OAEP. |
| `initial_vector`      | AES-GCM initial vector (IV).                              |

### 4.2 Successful response

To be successful, the following must be true:

- HTTP status code is `200`;
- `Content-Type` is `text/plain; charset=UTF-8`;
- Body is the encrypted **Base64 string itself**;
- Does not return a unified Result, JSON outer object, or extra debugging text.

### 4.3 Failure response

When the request cannot be decrypted, the key is not available, or ciphertext verification fails:

- Return HTTP `421`;
- Body remains empty or plain text error description;
- Does not return a unified business response object;
- The log only records security information, such as exception type, action name, page name, and field number, and never records private keys, AES keys, IVs, ciphertext, or plaintext payloads.

## 5. Encryption and decryption rules

### 5.1 Decryption request

1. Base64 decoding `encrypted_aes_key`.
2. Use the private key to decrypt according to `RSA/ECB/OAEPWithSHA-256AndMGF1Padding`, and the MGF1 algorithm is explicitly specified as `SHA-256` to obtain the AES key.
3. Base64 decoding `initial_vector` and `encrypted_flow_data`.
4. Use `AES/GCM/NoPadding`, the previous AES key and IV to decrypt `encrypted_flow_data` to obtain UTF-8 JSON Payload.

### 5.2 Encrypted response

1. Business logic generates response JSON.
2. Copy the request IV and XOR each byte with `0xFF` to get the response IV.
3. Encrypt the response JSON using the same AES key, response IV, and `AES/GCM/NoPadding`.
4. Base64 encode the ciphertext and write it directly into the HTTP response Body.

> The response IV cannot be directly multiplexed with the request IV; it must be XORed with `0xFF` on a byte-by-byte basis.

## 6. Java reference implementation

The following code shows the core implementation. For production projects, it is recommended to put key reading, encryption processing and business routing into independent components.

```java
private static final String RSA_CIPHER = "RSA/ECB/OAEPWithSHA-256AndMGF1Padding";
private static final String AES_CIPHER = "AES/GCM/NoPadding";

public String handle(Map<String, String> body, PrivateKey privateKey) throws Exception {
    byte[] aesKey = decryptAesKey(Base64.getDecoder().decode(body.get("encrypted_aes_key")), privateKey);
    byte[] requestIv = Base64.getDecoder().decode(body.get("initial_vector"));
    byte[] encryptedPayload = Base64.getDecoder().decode(body.get("encrypted_flow_data"));

    String requestJson = decryptFlowData(encryptedPayload, aesKey, requestIv);
    Map<String, Object> request = parseJsonToMap(requestJson);

    Map<String, Object> response = routeAction(request);
    return encryptResponse(toJson(response), aesKey, requestIv);
}

private byte[] decryptAesKey(byte[] encryptedAesKey, PrivateKey privateKey) throws Exception {
    Cipher cipher = Cipher.getInstance(RSA_CIPHER);
    cipher.init(Cipher.DECRYPT_MODE, privateKey, new OAEPParameterSpec(
            "SHA-256", "MGF1", MGF1ParameterSpec.SHA256, PSource.PSpecified.DEFAULT));
    return cipher.doFinal(encryptedAesKey);
}

private String decryptFlowData(byte[] encryptedData, byte[] aesKey, byte[] iv) throws Exception {
    Cipher cipher = Cipher.getInstance(AES_CIPHER);
    cipher.init(Cipher.DECRYPT_MODE, new SecretKeySpec(aesKey, "AES"), new GCMParameterSpec(128, iv));
    return new String(cipher.doFinal(encryptedData), StandardCharsets.UTF_8);
}

private String encryptResponse(String responseJson, byte[] aesKey, byte[] requestIv) throws Exception {
    byte[] responseIv = requestIv.clone();
    for (int i = 0; i < responseIv.length; i++) {
        responseIv[i] = (byte) (responseIv[i] ^ 0xFF);
    }
    Cipher cipher = Cipher.getInstance(AES_CIPHER);
    cipher.init(Cipher.ENCRYPT_MODE, new SecretKeySpec(aesKey, "AES"), new GCMParameterSpec(128, responseIv));
    return Base64.getEncoder().encodeToString(cipher.doFinal(responseJson.getBytes(StandardCharsets.UTF_8)));
}
```

Controller example:

```java
@PostMapping(value = "/flows/endpoint", produces = MediaType.TEXT_PLAIN_VALUE)
public ResponseEntity<String> endpoint(@RequestBody Map<String, String> body) {
    try {
        String encryptedResponse = flowEndpointService.handle(body, privateKeyProvider.get());
        return ResponseEntity.ok()
                .contentType(new MediaType("text", "plain", StandardCharsets.UTF_8))
                .body(encryptedResponse);
    } catch (Exception e) {
        log.warn("WhatsApp Flow endpoint failed, errorType={}", e.getClass().getSimpleName());
        return ResponseEntity.status(421).build();
    }
}
```

## 7. Action processing

The decrypted payload usually contains:

```json
{
  "version": "3.0",
  "action": "data_exchange",
  "screen": "LOAN",
  "flow_token": "<Association ID provided by the caller>",
  "data": {}
}
```

| Action          | Processing method                                                                                                                | Respond to requests                                                              |
| --------------- | -------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| `ping`          | Health check.                                                                                                                    | `{"data":{"status":"active"}}`                                                   |
| `INIT`          | Initialize the first dynamic page; query and return all the data required for the first screen.                                  | Returns `screen` and corresponding `data`.                                       |
| `data_exchange` | Triggered after the user selects, inputs or clicks submit; verifies input parameters, queries data and determines the next page. | Return target `screen` and corresponding `data`.                                 |
| `BACK`          | The user returns to the previous page.                                                                                           | Returns the `screen` that allows fallback and the `data` required for rendering. |
| `error` data    | When the client reports a form or Flow error, confirm or return to the current page according to the business policy.            | Do not log raw data.                                                             |

### 7.1 `ping` example

```json
{
  "data": {
    "status": "active"
  }
}
```

### 7.2 `INIT` example

If the first screen is `LOAN` and JSON uses `${data.amount}`, `${data.tenure}`, the endpoint must return the complete data:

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
    "selected_amount": "amount1",
    "selected_tenure": "months24",
    "emi": "30,000",
    "rate": "9% pa"
  }
}
```

`__example__` in Flow JSON is only used for preview and will not automatically become dynamic data in the mobile client. Any control that uses `${data.xxx}` must provide a field with the same name and consistent type from the endpoint or `flow_action_data` that sends the message.

### 7.3 `data_exchange` routing example

```java
private Map<String, Object> routeAction(Map<String, Object> request) {
    String action = (String) request.get("action");
    if ("ping".equals(action)) {
        return Map.of("data", Map.of("status", "active"));
    }
    if ("INIT".equals(action)) {
        return loanInitResponse();
    }
    if ("data_exchange".equals(action) && "LOAN".equals(request.get("screen"))) {
        Map<String, Object> data = requestData(request);
        validateLoan(data);
        return detailsResponse(data);
    }
    if ("BACK".equals(action)) {
        return screenResponse("LOAN", loanData());
    }
    return Map.of("data", Map.of("acknowledged", true));
}
```

### 7.4 End Flow and keep `flow_token`

When completing Flow, it is recommended to return the `flow_token` in the request as it is for the business system to associate sessions, orders or customers:

```json
{
  "screen": "SUCCESS",
  "data": {
    "extension_message_response": {
      "params": {
        "flow_token": "<original flow_token>",
        "customer_id": "customer-123",
        "result": "success"
      }
    }
  }
}
```

Do not trust the business permissions in `flow_token`; its signature, validity period and number association should be verified on the server side.

## 8. Template startup method: `navigate` and `data_exchange`

How the template Flow button is started directly affects whether the endpoint receives `INIT`:

| Template button startup mode      | Whether to call `INIT` when opening Flow | Initial dynamic data source                                 |
| --------------------------------- | ---------------------------------------- | ----------------------------------------------------------- |
| Predefined page (`navigate`)      | No                                       | `flow_action_data` passed in when sending template message. |
| Network Request (`data_exchange`) | Yes                                      | Endpoint's encrypted response to `INIT`.                    |

If the home screen drop-down list, price or user information needs to be obtained from the backend in real time, "**Network Request**" should be selected on the template creation page. If "Predefined page" is selected, `INIT` will not be called on open even if the Endpoint is correctly implemented; in this case the complete `flow_action_data` must be sent with the message.

## 9. Security and logging requirements

- Do not output the private key, full text of the public key, AES key, IV, ciphertext, plaintext payload, mobile phone number, ID card or password.
- Can be safely recorded: `action`, `screen`, exception type, response status, number of field names, ciphertext length, Trace ID.
- After the private key is rotated, the new public key must be uploaded to Meta and the paired private key must be replaced simultaneously on the server.
- Perform business verification on `flow_token`, user input and option ID; do not rely solely on the client to pass values.
- Limit Endpoint's timeout, concurrency, and retries to avoid external requests from depleting business resources.

Security log example:

```text
INFO WhatsApp Flow endpoint request, encrypted_flow_data=[redacted,length=512]
WARN WhatsApp Flow endpoint failed, action=INIT, screen=LOAN, errorType=AEADBadTagException
```

## 10. Checklist

1. The public key has been uploaded successfully, and the query result status is `VALID`.
2. Pair the deployment environment private key with the uploaded public key in PKCS#8 format.
3. Endpoint uses the public HTTPS address and returns HTTP 200 and original Base64 text.
4. The Meta endpoint health check passes, and the decrypted response from `ping` is `{"data":{"status":"active"}}`.
5. The `screen` of the `INIT` response exists in the `routing_model` of Flow, and the `data` field is consistent with the Flow JSON type.
6. All `${data.xxx}` are provided by `INIT`, `data_exchange` or `flow_action_data`.
7. When the template button uses "Network Request", check the log to confirm receipt of `INIT`; when using "Predefined Page", check whether `flow_action_data` is provided in the send request.
8. Use the real WhatsApp mobile version to complete the opening, selection, rollback, submission and completion of the postback test.

## 11. FAQ

| Phenomenon                                               | Common causes                                                                                                                  | Solutions                                                                              |
| -------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------- |
| Meta health check returns 421                            | The private key does not exist, is in the wrong format, the public and private keys do not match, or AES-GCM decryption fails. | Verify deployment configuration, key pairs, and RSA-OAEP parameters.                   |
| Returns `{"code":0,"data":"..."}` and prompts non-Base64 | Added unified response packaging to the encrypted response.                                                                    | Returns only the Base64 ciphertext itself.                                             |
| The page opens but the drop-down options are empty       | `${data.xxx}` is not provided in the actual startup path.                                                                      | `data_exchange` template handles `INIT`; `navigate` template sends `flow_action_data`. |
| Endpoint did not receive `INIT`                          | The template button uses "predefined page (navigate)".                                                                         | Select "Network Request (data_exchange)" for the new template.                         |
| Decrypted response not as expected                       | Response IV not handled as `requestIV XOR 0xFF`, or `screen/data` does not match.                                              | Implemented as per Section 5 and checked against Flow JSON fields.                     |
