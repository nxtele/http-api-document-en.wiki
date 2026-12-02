# Query calling capabilities

## Query the calling capability of the merchant number

Use this interface to query the calling capability of a merchant number.

### Interface

- URL: `https://api2.nxcloud.com/api/wa/calling/get`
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

| Parameter name | Type   | Required | Example value | Description                                                                                         |
| -------------- | ------ | -------- | ------------- | --------------------------------------------------------------------------------------------------- |
| appkey         | String | Yes      | pem28kje      | Apply appkey                                                                                        |
| business_phone | String | Yes      | xxx           | The WhatsApp number of the merchant, which needs to include the country code. Such as 86158xxxx1795 |

#### Request example 1

```json
{
  "appkey": "xxx",
  "business_phone": "xxx"
}
```

### Response parameters

| Parameter name | Type   | Sample value | Description |
| -------------- | ------ | ------------ | ----------- |
| code           | String | 0            |             |
| message        | String | Success      |             |
| data           | Object |              |             |

#### data Object

| Parameter name    | Type          | Sample value                                                                                                   | Description                                                                                                                                                         |
| ----------------- | ------------- | -------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| status            | Integer       | 1                                                                                                              | 0=calling capability disabled 1=calling capability enabled 2=arrears                                                                                                |
| business_phone    | String        | 86133xxx                                                                                                       | The merchant’s WhatsApp number, which needs to include the country code. Such as 86158xxxx1795                                                                      |
| region            | String        | SG                                                                                                             | The country/region of the voice server                                                                                                                              |
| icon_status       | Integer       | 1                                                                                                              | Whether to display the call icon 1=show 0=hide                                                                                                                      |
| permission_status | Integer       | 1                                                                                                              | Whether to allow users to request a call back for missed calls [If you cannot answer the call, you can let the other party request a call back] 1 enable, 0 disable |
| recording_status  | Integer       | 0                                                                                                              | Whether to enable recording 1 to enable, 0 to disable                                                                                                               |
| hours_status      | Integer       | 0                                                                                                              | Whether to customize business hours 1 enable 0 disable                                                                                                              |
| hours_customize   | Object        |                                                                                                                | Customize business hours                                                                                                                                            |
| customer_sip_addr | Array[Object] | [{"host":"34.56.78.90","port":8080,"type":1}]                                                                  | Customer SIP servers information                                                                                                                                    |
| nx_sip_addr       | Array[Object] | [{"region":"SG","ip_list":["34.92.169.217:6030","34.92.169.218:6030"],"fqdn":["ivp-cli-cluster.nxcloud.com"]}] | nx sip docking information                                                                                                                                          |

#### customer_sip_addr Array[Object]

| Parameter name | Type    | Sample value | Description                                                   |
| -------------- | ------- | ------------ | ------------------------------------------------------------- |
| host           | String  | 4.4.4.4      | Server IP address/domain name address                         |
| port           | String  | 8080         | The port must be specified when specifying the ip address     |
| type           | Integer | 1            | 1=Incoming & outgoing calls 2=Incoming calls 3=Outgoing calls |

#### nx_sip_addr Array[Object]

| Parameter name | Type          | Sample value                                | Description     |
| -------------- | ------------- | ------------------------------------------- | --------------- |
| ip_list        | Array[String] | ["34.92.169.217:6030","34.92.169.218:6030"] | IP address list |
| fqdn           | Array[String] | ["ivp-cli-cluster.nxcloud.com"]             | FQDN list       |
| region         | String        | SG                                          | Voice site      |

#### Response example 1 Disable configuration

```JSON
{
    "code": 0,
    "message": "Success",
    "data": {
        "status": 0,
        "business_phone": "xxx",
        "region": "",
        "icon_status": null,
        "hours_status": null,
        "hours_customize": null,
        "permission_status": null,
        "recording_status": null,
        "customer_sip_addr": null,
        "nx_sip_addr": null
    },
    "traceId": "c05f8a2664e3484480e452b279d88d96"
}
```

#### Response example 2 Configuration is enabled and business time is not customized

```json
{
  "code": 0,
  "message": "Success",
  "data": {
    "status": 1,
    "business_phone": "xxx",
    "region": "SG",
    "icon_status": 1,
    "hours_status": 0,
    "hours_customize": null,
    "permission_status": 0,
    "recording_status": 1,
    "nx_sip_addr": [
      {
        "region": "SG",
        "ip_list": ["34.92.169.217:6030", "34.92.169.218:6030"],
        "fqdn": ["ivp-cli-cluster.nxcloud.com"]
      }
    ],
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
  },
  "traceId": "6ec91c2f05cd4e50b021594e98b31c32"
}
```

#### Response example 3 Enable configuration and customize business time

```json
{
  "code": 0,
  "message": "Success",
  "data": {
    "status": 1,
    "business_phone": "xxx",
    "region": "SG",
    "icon_status": 1,
    "hours_status": 1,
    "hours_customize": "{\"status\":\"ENABLED\",\"timezone_id\":\"Etc/GMT-8\",\"weekly_operating_hours\":[{\"day_of_week\":\"MONDAY\",\"open_time\":\"0400\",\"close_time\":\"1020\" },{\"day_of_week\":\"TUESDAY\",\"open_time\":\"0108\",\"close_time\":\"1020\"},{\"day_of_week\":\"THURSDAY\",\"open_time\":\"0108\",\"close_time\":\"1020\"}] ,\"holiday_schedule\":[{\"date\":\"2025-10-01\",\"start_time\":\"0000\",\"end_ time\":\"0259\"},{\"date\":\"2025-10-01\",\"start_time\":\"0400\",\"end_time\": \"0559\"},{\"date\":\"2025-10-01\",\"start_time\":\"0800\",\"end_time\":\"1759 \"},{\"date\":\"2025-10-01\",\"start_time\":\"2000\",\"end_time\":\"2359\"}]}",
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
    ],
    "nx_sip_addr": [
      {
        "region": "SG",
        "ip_list": ["34.92.169.217:6030", "34.92.169.218:6030"],
        "fqdn": ["ivp-cli-cluster.nxcloud.com"]
      }
    ]
  },
  "traceId": "4b46b48f4e4d4d49b2a171c128d69ed7"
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
