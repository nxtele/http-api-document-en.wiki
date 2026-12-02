# Email SDK Usage

## Methods

- Initialize the email application: `NxEmailClient(String api, String appKey, String secretKey)`.
- Send an email: `NxEmailClient.send(String from, String to, String templateName)`.

## Parameters

| Parameter    | Type   | Required | Description                                                                        |
| :----------- | :----- | :------- | :--------------------------------------------------------------------------------- |
| appKey       | string | Yes      | Email application appKey.                                                          |
| secretKey    | string | Yes      | Email application secretKey.                                                       |
| from         | string | Yes      | Sender email address; must be a valid email address.                               |
| to           | string | Yes      | Recipient email address; must be a valid email address.                            |
| templateName | string | Yes      | Template name.                                                                     |
| templateData | object | No       | Custom replacement values; include the corresponding placeholders in the template. |
| -- eAddr     | string | No       | Address.                                                                           |
| -- userName  | string | No       | Customer name.                                                                     |
| -- nickName  | string | No       | Customer nickname.                                                                 |
| -- gender    | string | No       | Salutation, such as Mr. or Ms.                                                     |
| -- date      | string | No       | Date and time.                                                                     |
| -- mobile    | string | No       | Phone number.                                                                      |
| -- vCode     | string | No       | Verification code.                                                                 |

## Code Example

```java
public static void testEmail() {     // Send an email.
    NxEmailClient nxEmailClient = new NxEmailClient("http://dapi.nxtele.com/api/email/otp",
            "appKey", "secretKey");
    Map<String, String> data = new HashMap<>();
    data.put("vCode", "666666");
    nxEmailClient.param("templateData", data);
    // Supply templateData for template placeholder replacement.
    Map<String, String> result = null;
    try {
        result = nxEmailClient.send("xxxxxxx@demo.xyz", "xxxxxxxx@qq.com", "template1");
    } catch (Exception e) {
        e.printStackTrace();
    }
}
```

Example return value:

```json
{
  "msg": "Request successful",
  "result": "e7b3082a46cf4959a3bc10f5d101d1cc",
  "code": 0
}
```
