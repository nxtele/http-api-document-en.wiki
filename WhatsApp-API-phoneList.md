# Number list for client application

## The integrator queries the number list applied by the customer (for integrator use only)

Query the number list of customer application through API

- URL: `https://api2.nxcloud.com/api/wa/integrator/embedded/register/phoneList`
- Method: `POST`
- Content-Type: `application/json`
- Authentication required: `Yes`

## Authentication mechanism

For authentication rules, please refer to the address: [API interface calling convention](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics)

## Request parameters

### header parameters:

| **Parameter name** | **Type** | **Required** | **Example value** | **Description**                                                                                                                             |
| ------------------ | -------- | ------------ | ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| accessKey          | String   | Yes          | fmexxx3ki         | User ID                                                                                                                                     |
| ts                 | String   | Yes          | 1655710885431     | The timestamp of the current request (in milliseconds). The maximum time error allowed by the Niuxin server for user requests is 60 seconds |
| bizType            | String   | Yes          | 2                 | WhatsApp business type, fixed value "2"                                                                                                     |
| action             | String   | Yes          | phoneList         | WhatsApp business operation, taking the fixed value "phoneList"                                                                             |
| sign               | String   | Yes          | 6e95xxx826        | API input parameter signature, [signature algorithm](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics)                   |

### body parameters:

| Parameter name | Type   | Required | Sample value | Description                               |
| -------------- | ------ | -------- | ------------ | ----------------------------------------- |
| appkey         | String | Yes      | KI9xxew9     | Appkey of Niu Xinyun WhatsApp application |

## Request example

body(application/json) parameters:

```json
{
  "appkey": "jh42xxxd434"
}
```

## Response parameters

| Parameter name | Type       | Description                |
| -------------- | ---------- | -------------------------- |
| code           | Integer    | result encoding            |
| data           | JsonObject | request result             |
| message        | String     | request result description |

- data object parameters:

| Parameter name           | Type    | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| ------------------------ | ------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| display_phone_number     | string  | Number registered for WhatsApp                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| quality_rating           | string  | Number quality enumeration Enumeration values: GREEN: high quality; YELLOW: medium quality; <br> RED: low quality; UNKNOW: unknown quality                                                                                                                                                                                                                                                                                                                                                                                                     |
| verified_name            | string  | Display name of the number                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| name_status              | string  | Name review status enumeration <br>Enumeration value: <br>APPROVED: The name has not been approved. <br>NONE: No certificate available <br>AVAILABLE_WITHOUT_REVIEW: The certificate for the phone number can be downloaded and the display name can be used without review <br>DECLINED: The name has not been approved yet. You cannot download the certificate <br>EXPIRED: Your certificate has expired and is no longer available for download <br>PENDING_REVIEW: Your name request is under review. You cannot download the certificate |
| register_status          | integer | Connection status <br>1 Failed to create (local client)<br>2 Failed to register local client<br>3 Creating (local client)<br>4 Successfully created (local client)<br>5 Successfully registered local client                                                                                                                                                                                                                                                                                                                                   |
| status                   | string  | Number status enumeration <br>Enumeration values: <br>PENDING, DELETED, <br>MIGRATED, BANNED, <br>RESTRICTED, RATE_LIMITED, <br>FLAGGED, CONNECTED,<br>DISCONNECTED,UNKNOWN, <br>UNVERIFIED                                                                                                                                                                                                                                                                                                                                                    |
| current_limit            | string  | 24-hour limit level enumeration for merchant-initiated sessions <br>Enumeration values: <br>TIER_1K: 1,000 customers/24 hours <br>TIER_10K: 10,000 customers/24 hours <br>TIER_100K: 100,000 customers/24 hours<br>TIER_50: 50 customers/24 hours<br> TIER_250: 250 customers/24 hours<br> TIER_UNLIMITED: Not applicable                                                                                                                                                                                                                      |
| code_verification_status | string  | Number verification status enumeration<br> Enumeration value:<br> NOT_VERIFIED: Not verified VERIFIED: Verified                                                                                                                                                                                                                                                                                                                                                                                                                                |
| waba_id                  | string  | WABA unique ID                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| waba_name                | string  | WABA name                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |

## Response example

### Success Example

```json
{
  "code": 0,
  "data": [
    {
      "display_phone_number": "+86 xxx 24",
      "quality_rating": "GREEN",
      "name_status": "APPROVED",
      "verified_name": "GLORY JACK",
      "code_verification_status": "VERIFIED",
      "current_limit": "",
      "register_status": 1,
      "status": "CONNECTED",
      "waba_id": "11696xxxxx86404",
      "waba_name": "GLORY TEST"
    },
    {
      "display_phone_number": "+1 xxx99",
      "quality_rating": "GREEN",
      "name_status": "APPROVED",
      "verified_name": "Glory HK",
      "code_verification_status": "NOT_VERIFIED",
      "current_limit": "",
      "register_status": 1,
      "status": "CONNECTED",
      "waba_id": "11696xxxxx86404",
      "waba_name": "GLORY TEST"
    }
  ],
  "message": "Request successful"
}
```

### Failure example

```json
{
  "code": -1,
  "message": "Request failed",
  "data": null
}
```

## Response code description

| code      | message                                                                                                                     | solution                                                       |
| --------- | --------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------- |
| 0         | Request successful                                                                                                          |
| -1        | Request failed                                                                                                              | Please contact technical personnel to troubleshoot the problem |
| 1000~100X | Authentication problem                                                                                                      | See the API authentication section for details                 |
| 9000      | Parameter exception                                                                                                         | Parameter missing, please check required parameters            |
| 9001      | System business error                                                                                                       | Please contact technical personnel to troubleshoot the problem |
| 9007      | Non-integrator request                                                                                                      | Please confirm whether it is an integrator                     |
| 9008      | APPKEY does not exist                                                                                                       | Please confirm whether APPKEY is correct                       |
| 9010      | The customer information corresponding to the authentication mechanism is inconsistent with the APPKEY customer information | Please confirm whether APPKEY is correct                       |
