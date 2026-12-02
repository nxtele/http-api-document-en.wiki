# Enable calling capability

## Enable calling capability of merchant number

Use this interface to enable the calling capability of the merchant number.

### Interface

- URL: `https://api2.nxcloud.com/api/wa/calling/enable`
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
| action             | String   | Yes          | mt                               | WhatsApp business operation, fixed value "mt"                                                                                               |
| sign               | String   | Yes          | 6e9506557d1f289501d333ee2c365826 | API input parameter signature, [signature algorithm](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics)                   |

### body parameters:

| Parameter name    | Type          | Required | Example value                                 | Description                                                                                                                                                         |
| ----------------- | ------------- | -------- | --------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| appkey            | String        | Yes      | pem28kje                                      | Apply appkey                                                                                                                                                        |
| business_phone    | String        | Yes      | 86133xxx                                      | The merchant’s WhatsApp number, which needs to include the country code. Such as 86158xxxx1795                                                                      |
| region            | String        | Yes      | SG                                            | The country/region of the voice server [sip region](https://github.com/nxtele/http-api-document-en/wiki/whats-app--sip-region)                                      |
| icon_status       | Integer       | Yes      | 1                                             | Whether to display the call icon 1=Show 0=Hide                                                                                                                      |
| permission_status | Integer       | Yes      | 1                                             | Whether to allow users to request a call back for missed calls [If you cannot answer the call, you can let the other party request a call back] 1 enable, 0 disable |
| recording_status  | Integer       | Yes      | 0                                             | Whether to enable recording 1 to enable, 0 to disable                                                                                                               |
| hours_status      | Integer       | Yes      | 0                                             | Whether to customize business hours 1 enable 0 disable                                                                                                              |
| hours_customize   | Object        | No       |                                               | Customized business time hours_status=1 must have a value, the structure is as follows                                                                              |
| customer_sip_addr | Array[Object] | Yes      | [{"host":"34.56.78.90","port":8080,"type":1}] | Customer SIP servers information                                                                                                                                    |

#### customer_sip_addr Array[Object]

| Parameter name | Type    | Required | Example value | Description                                                                |
| -------------- | ------- | -------- | ------------- | -------------------------------------------------------------------------- |
| host           | String  | Yes      | 4.4.4.4       | Server IP address/domain name address [currently only supports IP address] |
| port           | Integer | No       | 8080          | The port must be specified when specifying the ip address                  |
| type           | Integer | Yes      | 1             | 1=Incoming & outgoing calls 2=Incoming calls 3=Outgoing calls              |

#### hours_customize Object

When the customized business time hours_status=1, there must be a value, the structure is as follows

| Parameter name         | Type          | Required | Example value                                                     | Description                                       |
| ---------------------- | ------------- | -------- | ----------------------------------------------------------------- | ------------------------------------------------- |
| status                 | String        | Yes      | ENABLED                                                           | Fixed value ENABLED (enabled) DISABLED (disabled) |
| timezone_id            | String        | Yes      | Etc/GMT-8                                                         | Time zones supported in meta document             |
| weekly_operating_hours | Array[Object] | Yes      | [{"day_of_week":"MONDAY","open_time":"0400","close_time":"1020"}] | Customizable time period from Monday to Sunday    |
| holiday_schedule       | Array[Object] | No       |                                                                   | Customize the unavailable holiday time period     |

#### weekly_operating_hours Array[Object]

Customize the call availability time period from Monday to Sunday

- Maximum of 2 entries allowed per day of week
- `open_time` must be before `close_time`
  -Overlapping entries not allowed

| Parameter name | Type   | Required | Example value | Description                                                                                                                                   |
| -------------- | ------ | -------- | ------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| day_of_week    | String | Yes      | MONDAY        | The day of the week. Can take one of seven values: `"MONDAY"`, `"TUESDAY"`, `"WEDNESDAY"`, `"THURSDAY"`, `"FRIDAY"`, `"SATURDAY"`, `"SUNDAY"` |
| open_time      | String | Yes      | 0400          | Times represented in 24 hour format, e.g. `"1130"` = 11:30AM                                                                                  |
| close_time     | String | Yes      | 1020          | Times represented in 24 hour format, e.g. `"1130"` = 11:30AM                                                                                  |

#### holiday_schedule Array[Object]

Customize the unavailable time period during holidays

An optional override to the weekly schedule.

Up to 20 overrides can be specified.

Note: If `holiday_schedule` is not passed in the request, then the existing `holiday_schedule` will be deleted and replaced with an empty schedule.

| Parameter name | Type   | Required | Example value | Description                                                        |
| -------------- | ------ | -------- | ------------- | ------------------------------------------------------------------ |
| date           | String | Yes      | 2025-02-10    | Date for which you want to specify the override.YYYY-MM-DD format. |
| start_time     | String | Yes      | 0400          | Times represented in 24 hour format, e.g. `"1130"` = 11:30AM       |
| end_time       | String | Yes      | 1020          | Times represented in 24 hour format, e.g. `"1130"` = 11:30AM       |

#### Request example 1 Uncustomized business hours

```json
{
  "appkey": "xxx",
  "business_phone": "xxx",
  "region": "SG",
  "icon_status": 1,
  "hours_status": 0,
  "permission_status": 0,
  "recording_status": 1,
  "customer_sip_addr": [
    {
      "host": "34.56.78.90",
      "port": 8080,
      "type": 1
    },
    {
      "host": "4.4.4.4",
      "port": 3390,
      "type": 2
    }
  ]
}
```

#### Request example 2 Customized business hours

```json
{
  "appkey": "XXX",
  "business_phone": "XXX",
  "region": "SG",
  "icon_status": 1,
  "hours_status": 1,
  "hours_customize": {
    "status": "ENABLED",
    "timezone_id": "Etc/GMT-8",
    "weekly_operating_hours": [
      {
        "day_of_week": "MONDAY",
        "open_time": "0400",
        "close_time": "1020"
      },
      {
        "day_of_week": "TUESDAY",
        "open_time": "0108",
        "close_time": "1020"
      },
      {
        "day_of_week": "THURSDAY",
        "open_time": "0108",
        "close_time": "1020"
      }
    ],
    "holiday_schedule": [
      {
        "date": "2025-10-01",
        "start_time": "0000",
        "end_time": "0259"
      },
      {
        "date": "2025-10-02",
        "start_time": "0400",
        "end_time": "0559"
      },
      {
        "date": "2025-10-03",
        "start_time": "0800",
        "end_time": "1759"
      },
      {
        "date": "2025-10-04",
        "start_time": "2000",
        "end_time": "2359"
      }
    ]
  },
  "permission_status": 1,
  "recording_status": 1,
  "customer_sip_addr": [
    {
      "host": "34.56.78.90",
      "port": 8080,
      "type": 1
    },
    {
      "host": "4.4.4.4",
      "port": 3390,
      "type": 2
    }
  ]
}
```

### Response parameters

| Parameter name | Type   | Sample value | Description |
| -------------- | ------ | ------------ | ----------- |
| code           | String | 0            |             |
| message        | String | Success      |             |
| data           | Object |              |             |

#### data Object

| Parameter name | Type          | Sample value | Description                |
| -------------- | ------------- | ------------ | -------------------------- |
| nx_sip_addr    | Array[Object] |              | nx sip docking information |

#### nx_sip_addr Array[Object]

| Parameter name | Type          | Sample value                                | Description     |
| -------------- | ------------- | ------------------------------------------- | --------------- |
| ip_list        | Array[String] | ["34.92.169.217:6030","34.92.169.218:6030"] | IP address list |
| fqdn           | Array[String] | ["ivp-cli-cluster.nxcloud.com"]             | FQDN list       |
| region         | String        | SG                                          | Voice site      |

#### Response example 1 Enable configuration successfully

```json
{
  "code": 0,
  "message": "Success",
  "data": {
    "nx_sip_addr": [
      {
        "region": "SG",
        "fqdn": ["cli-ivp-cluster.nxcloud.com"],
        "ip_list": ["34.92.169.217:6030", "35.198.204.114:6030"]
      }
    ],
    "business_phone": "xxx"
  },
  "traceId": "a0b14631a417400fa2895547d3474779"
}
```

#### Response example 2 Parameter exception

```json
{
  "code": 10015,
  "message": "permission_status not in (0, 1)",
  "traceId": "33904fce3e5744e8bc842906967c202b"
}
```

#### Response example 3 Failed to enable configuration

```json
{
  "code": 10012,
  "message": "Wa calling setting fail (#10) Business initiated calls are not supported for the phone number country. Disable callback permission status if you want to enable only user initiated calls",
  "traceId": "2527e891748e4ff694e700a4aed6f2fe"
}
```

## Response code description

| code      | message                                             | meaning/solution                                                                                                                                                      |
| --------- | --------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 0         | Success                                             |                                                                                                                                                                       |
| -1        | Failure                                             | Please contact technical personnel to troubleshoot the problem                                                                                                        |
| 1000~100X | Authentication failed                               | See the API authentication section for details                                                                                                                        |
| 1100      | Customer does not exist / Status is unavailable     | The account status is abnormal, please contact the salesperson to handle the account problem                                                                          |
| 1102      | Insufficient balance                                | The account balance is insufficient, please contact the sales staff to recharge                                                                                       |
| 9000      | Request parameter error                             | The parameter is missing, please check the required parameters                                                                                                        |
| 9001      | System business error                               | System business error, please contact technical personnel to troubleshoot                                                                                             |
| 9002      | Phone number error                                  | Illegal number, please check the correctness of the number                                                                                                            |
| 9003      | Customer APP does not exist / Status is unavailable | The application status is abnormal (does not exist/disabled), please contact the business personnel to handle the cloud platform application creation/disabling issue |
| 10003     | WhatsApp business phone is not bind app             | This WhatsApp number is not bound to the app, please contact the business personnel to handle the binding operation of the app and mobile phone number                |
| 10009     | Calling line setting not exist                      | The calling line configuration is abnormal                                                                                                                            |
| 10010     | Business phone no calling quotation                 | The business number is not configured with calling quotation                                                                                                          |
| 10011     | Get business phone sip password fail                | Exception in getting business number sip information                                                                                                                  |
| 10012     | Calling setting fail {0}                            | An exception occurred in the Calling configuration                                                                                                                    |
| 10013     | Calling setting not exist                           | Calling configuration does not exist                                                                                                                                  |
| 10015     | {0} not in (0, 1)                                   | Incorrect parameter                                                                                                                                                   |
| 10016     | {0} has error                                       | The parameter is illegal                                                                                                                                              |
