# SMS SDK Usage

## Methods

- Initialize an SMS application: `NxSmsClient(String appkey, String secretkey)`.
- Send an SMS: `NxSmsClient.mtsend(String phone, String content, String... args)`.
- Report a conversion: `NxSmsClient.conversion(String messageId, String... args)`.

## Parameters

### Send an SMS

| Parameter         | Required | Type   | Description                                                                                                            |
| ----------------- | -------- | ------ | ---------------------------------------------------------------------------------------------------------------------- |
| `appkey`          | Yes      | string | SMS application appkey.                                                                                                |
| `secretkey`       | Yes      | string | SMS application secretkey.                                                                                             |
| `phone`           | Yes      | string | Destination number (country code + mobile number, for example `8615088888888`); separate multiple numbers with commas. |
| `content`         | Yes      | string | SMS content; URL-encode as UTF-8. Maximum 1,000 characters.                                                            |
| `source_address`  | No       | string | Source address / sender.                                                                                               |
| `task_time`       | No       | string | Scheduled time in `yyyy-MM-dd HH:mm:ss` format (GMT+8).                                                                |
| `short_link`      | No       | string | Short link from the short-link list. Include `#1#` in the SMS content for this value to take effect.                   |
| `sys_messageid`   | No       | string | Custom message ID, 10–50 characters, using `0-9`, `a-z`, `A-Z`, and `-`.                                               |
| `linkVerbose`     | No       | string | Collect recipient click behavior: `1` (collect, default) or `0` (do not collect).                                      |
| `opt_entity_id`   | No       | string | Entity ID required when sending SMS to country code 91.                                                                |
| `opt_template_id` | No       | string | Template ID required when sending SMS to country code 91.                                                              |
| `opt_header_id`   | No       | string | Sender ID required when sending SMS to country code 91.                                                                |

### Report a conversion

| Parameter   | Required | Type   | Description                                                                                               |
| ----------- | -------- | ------ | --------------------------------------------------------------------------------------------------------- |
| `messageid` | Yes      | string | Message ID returned when the SMS was submitted.                                                           |
| `phone`     | No       | string | Mobile number.                                                                                            |
| `status`    | No       | string | `10` indicates a successful conversion; other values indicate no conversion. Do not pass an empty string. |

## Code examples

### Send an SMS

```
public static void testSms() {     // Send an SMS.
        String appkey = "appKey";
        String secretkey = "xxx";

        // This class is not thread-safe. Initialize a new instance for each call.
        NxSmsClient nxSmsClient = new NxSmsClient(appkey, secretkey);

        Map<String, String> result = null;
        try {
            nxSmsClient
                    .param("source_address", "nxcomm") // Sender; do not set this arbitrarily.
//                    .param("country_code", "91")
//                    .param("task_time", "2021-04-02 12:59:59") // Scheduled send.
//                    .param("sys_messageid", "") // Optional custom message ID.
//                    .param("short_link", "") // Short link.
//                    .param("linkVerbose", "") // Track clicks by recipient (may reduce SMS delivery success).
//                    .param("opt_entity_id", "") // India DLT entity ID.
//                    .param("opt_template_id", "") // India DLT template ID.
//                    .param("opt_header_id", "") // India DLT sender ID.
            ;
            result = nxSmsClient.mtsend("620111111111111", "hello this is a test sms");
} catch (Exception e) {
    e.printStackTrace();
}
```

Example response:

```json
{
  "result": "Request successful",
  "messageid": "20d6c660bd664c65bef20026564b0b79",
  "code": "0"
}
```

### Report a conversion

```
public static void testConversion() {     // Report a conversion.
// After the customer enters the verification code and signs in, report the conversion event.
// This class is not thread-safe. Initialize a new instance for each call.
    NxSmsClient nxSmsClient = new NxSmsClient();
    try {
        String conversionResult = nxSmsClient.conversion("102486051e53404484fb92858451e505");
    } catch (Exception e) {
        e.printStackTrace();
    }
}
```

Return value: `success` on success, or `fail` on failure.
