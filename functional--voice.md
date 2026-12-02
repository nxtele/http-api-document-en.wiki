# Voice SDK Usage

## Methods

- Initialize a voice application: `NxVoiceClient(String api, String appkey, String secretkey)`.
- Upload an audio file: `NxVoiceClient.uploadFile(String fileName, String content)`.
- Send a voice group call: `NxVoiceClient.gpsend(String showPhone, String countryCode, String phone, String url)`.
- Send a voice verification code: `NxVoiceClient.versend(String showPhone, String countryCode, String phone, String content, String lang)`.
- Send a voice notification: `NxVoiceClient.notsend(String showPhone, String countryCode, String phone, String content, String lang)`.

## Parameters

### Upload an audio file

| Parameter   | Required | Type   | Description                  |
| ----------- | -------- | ------ | ---------------------------- |
| `appkey`    | Yes      | string | Voice application appkey.    |
| `secretkey` | Yes      | string | Voice application secretkey. |
| `filename`  | Yes      | string | File name.                   |
| `content`   | Yes      | string | Base64-encoded file content. |

### Send a voice group call

| Parameter      | Required | Type   | Description                                                                                                            |
| -------------- | -------- | ------ | ---------------------------------------------------------------------------------------------------------------------- |
| `appkey`       | Yes      | string | Voice application appkey.                                                                                              |
| `secretkey`    | Yes      | string | Voice application secretkey.                                                                                           |
| `phone`        | Yes      | string | Mobile numbers; separate multiple numbers with commas.                                                                 |
| `country_code` | Yes      | string | Country code.                                                                                                          |
| `show_phone`   | Yes      | string | Desired displayed number (enter any number of digits; the number actually displayed may be changed).                   |
| `url`          | Yes      | string | Audio file URL from the console.                                                                                       |
| `task_time`    | No       | string | Scheduled time in `yyyy-MM-dd HH:mm:ss` format.                                                                        |
| `time_zone`    | No       | string | Time zone (`8`, `9`, `10`, etc.). Required when `task_time` is set; otherwise the scheduled time will not take effect. |
| `sched_hangup` | No       | string | Seconds after connection before hanging up; `0` means no limit.                                                        |
| `sms_appkey`   | No       | string | SMS application appkey.                                                                                                |
| `msg_content`  | No       | string | Additional SMS content.                                                                                                |

### Send a voice verification code

| Parameter      | Required | Type   | Description                                                                                                                             |
| -------------- | -------- | ------ | --------------------------------------------------------------------------------------------------------------------------------------- |
| `appkey`       | Yes      | string | Voice application appkey.                                                                                                               |
| `secretkey`    | Yes      | string | Voice application secretkey.                                                                                                            |
| `phone`        | Yes      | string | One mobile number; batch submission is not supported.                                                                                   |
| `country_code` | Yes      | string | Country code.                                                                                                                           |
| `show_phone`   | Yes      | string | Desired displayed number (enter any number of digits; the number actually displayed may be changed).                                    |
| `content`      | Yes      | string | Spoken text. To read out a verification code, separate digits with hyphens, for example `1-2-3-4-5-6`. URL-encode the content as UTF-8. |
| `lang`         | Yes      | string | Language code from the table below, such as `zh` or `en`; pass only the abbreviation.                                                   |

### Send a voice notification

| Parameter      | Required | Type   | Description                                                                                                                             |
| -------------- | -------- | ------ | --------------------------------------------------------------------------------------------------------------------------------------- |
| `appkey`       | Yes      | string | Voice application appkey.                                                                                                               |
| `secretkey`    | Yes      | string | Voice application secretkey.                                                                                                            |
| `phone`        | Yes      | string | Mobile numbers; separate multiple numbers with commas.                                                                                  |
| `country_code` | Yes      | string | Country code.                                                                                                                           |
| `show_phone`   | Yes      | string | Desired displayed number (enter any number of digits; the number actually displayed may be changed).                                    |
| `content`      | Yes      | string | Spoken text. To read out a verification code, separate digits with hyphens, for example `1-2-3-4-5-6`. URL-encode the content as UTF-8. |
| `lang`         | Yes      | string | Language code from the table below, such as `zh` or `en`; pass only the abbreviation.                                                   |

## Code examples

### Upload an audio file

```
public static void testVoiceFileUpload() {    // Upload a file.
NxVoiceClient nxVoiceClient = new NxVoiceClient("http://api.nxcloud.com/api/voiceSms/uploadVoiceFile",
        "appKey", "secretKey");

Map<String, String> result = null;
try {
    File file = new File("src/main/123.mp3");
    byte[] readFileToByteArray = FileUtils.readFileToByteArray(file);
    String content = Base64.encodeBase64String(readFileToByteArray);
    //
    result = nxVoiceClient.uploadFile("hello.mp3", content);
} catch (Exception e) {
    e.printStackTrace();
}
```

Example response:

```json
{ "code": "success", "info": "http://xxxx.xxx/xxxx.mp3" }
```

### Send a voice group call

```
public static void testVoiceGroup() {     // Voice group call.
        NxVoiceClient nxVoiceClient = new NxVoiceClient(VoiceTypeCode.VOICE_GROUP, "appKey", "secretKey");

        Map<String, String> result = null;
        try {
//            nxVoiceClient
//                    .param("task_time", "") //
//                    .param("task_zone", "") //
//                    .param("sched_hangup", "") //
//                    .param("sms_appkey", "") //
//                    .param("msg_content", "") //
//            ;
            result = nxVoiceClient.gpsend("62812345678", "62", "6283851332468",
                    "https://nxcloudhk.oss-cn-hongkong.aliyuncs.com/voice_group/1618811016hello.mp3");
} catch (Exception e) {
    e.printStackTrace();
}
```

Example response: `{"result":"Request successful","messageid":"20d6c660bd664c65bef20026564b0b79","code":"0"}`.

### Send a voice verification code

```
public static void testVoiceVerify() {     // Voice verification.
    NxVoiceClient nxVoiceClient = new NxVoiceClient(VoiceTypeCode.VOICE_VERIFY, "appKey", "secretKey");

    Map<String, String> result = null;
    try {
        result = nxVoiceClient.versend("628123456789", "62", "628456778899",
                "hello today is Friday 1-2-3-4-5-6", "en");
} catch (Exception e) {
    e.printStackTrace();
}
```

Example response: `{"result":"Request successful","messageid":"20d6c660bd664c65bef20026564b0b79","code":"0"}`.

### Send a voice notification

```
public static void testVoiceNotice() {     // Voice notification.
NxVoiceClient nxVoiceClient = new NxVoiceClient(VoiceTypeCode.VOICE_NOTICE, "appKey", "secretKey");

    Map<String, String> result = null;
    try {
        result = nxVoiceClient.notsend("628123456789", "62", "628456778899",
                "hello today is Friday.", "en");
} catch (Exception e) {
    e.printStackTrace();
}
```

Example response: `{"result":"Request successful","messageid":"20d6c660bd664c65bef20026564b0b79","code":"0"}`.

## Language codes

| Code | Language   |
| ---- | ---------- |
| `zh` | Chinese    |
| `en` | English    |
| `id` | Indonesian |
| `vi` | Vietnamese |
| `km` | Cambodian  |
| `th` | Thai       |
| `ar` | Arabic     |
| `tr` | Turkish    |
| `ru` | Russian    |
| `de` | German     |
| `fr` | French     |
| `it` | Italian    |
| `pt` | Portuguese |
| `hi` | Hindi      |
| `es` | Spanish    |
