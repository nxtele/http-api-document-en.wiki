# Upload business public key

Upload the business public key.

- URL: `https://api2.nxcloud.com/v1/wa/m/flows/uploadPublicKey`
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
| action             | String   | Yes          | uploadPublicKey                  | WhatsApp business operation, taking the fixed value "uploadPublicKey"                                                                       |
| sign               | String   | Yes          | 6e9506557d1f289501d333ee2c365826 | API input parameter signature, [signature algorithm](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics)                   |

### body parameters:

| Parameter name      | Type   | Required | Sample value                                                              | Description                                                                                               |
| ------------------- | ------ | -------- | ------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| **phone**           | String | Yes      | 86158xxx1795                                                              | Merchant’s WhatsApp number list, need to include country code, such as 185xxx99                           |
| messaging_product   | String | Yes      | whatsapp                                                                  | The channel for sending messages. When applied to sending WhatsApp messages, the value must be "whatsapp" |
| business_public_key | String | Yes      | -----BEGIN PUBLIC KEY-----\r\nYour public key\r\n-----END PUBLIC KEY----- | Public key                                                                                                |

## Request example

body(application/json) parameters:

```
{
    "phone":"185****99",
    "business_public_key":"-----BEGIN PUBLIC KEY-----\r\nMIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAwxbertLEzFrCp8mFnb3kDkhlB/uDjbHVmEXqwUeuuINkL1Ur a12/t5Ut3ZUruCMZ3uihqYPM8b4dex0MIXFsyGswyoHlxvqX8PnxQszE2cYgn5CzaD4zvvPIPP3ADrKdpYtKJrQppMLvV0vDypcA7Oon SnWg036JojnyNPfSQhTZXW6Sy6g/rJ44SmfAedw3Vc6TT/jKCaAtyiEblNnpM8vw2qyRqJr3DfX7VSWIFsM/cf8mJaE/sp+1J0M7ESQb QB45JTBcylNhbDlwPyb/c5hreOi0QVl3bagortH/ylRWlrEFHmbARPUsbcwBNKTjgPxpzG/WIV4TL+Suo1dXaQIDAQAB\r\n-----END PUBLIC KEY-----"
}
```

## Response parameters

| Parameter name | Type       | Description                |
| -------------- | ---------- | -------------------------- |
| code           | Integer    | result encoding            |
| data           | JsonObject | request result             |
| message        | String     | request result description |

- data object parameters:

| Parameter name | Type    | Description                                |
| -------------- | ------- | ------------------------------------------ |
| success        | boolean | Success or failure of the update operation |

## Response example

### Success Example

```json
{
  "code": 0,
  "message": "Success",
  "data": {
    "success": true
  }
}
```

### Failure example

```json
{
  "code": 400,
  "message": "uploadPublicKey error",
  "data": {
    "error": {
      "message": "(#100) Invalid parameter",
      "type": "OAuthException",
      "code": 100.0,
      "error_data": {
        "messaging_product": "whatsapp",
        "details": "Business public key is invalid"
      },
      "fbtrace_id": "AyOk0mgCumlU3ihozS2Q00x"
    }
  }
}
```

## Response code description

| code      | message                | solution                                                       |
| --------- | ---------------------- | -------------------------------------------------------------- |
| 0         | Request successful     |
| 400       | Request failed         | Please contact technical personnel to troubleshoot the problem |
| 1000~100X | Authentication problem | See the API authentication section for details                 |
