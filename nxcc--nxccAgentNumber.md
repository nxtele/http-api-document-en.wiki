# Query Available Call Center Numbers

- URL: `https://api-hk.nxlink.ai/saas/cc/openapi/did/myUsefulNumber`
- Method: `POST`
- Content-Type: `application/json`
- Authentication required: Yes

## Service Regions

NXLink operates in multiple regions. Choose the service endpoint for your business location; website and API gateway domains vary by region.

| Code      | Region    | NXLink Website                   | API Gateway                 |
| :-------- | :-------- | :------------------------------- | :-------------------------- |
| APAC      | Hong Kong | `https://app.nxlink.ai`          | `https://api-hk.nxlink.ai`  |
| AMER      | Americas  | `https://chl-nxlink.nxcloud.com` | `https://chl-api.nxlink.ai` |
| APAC(IDN) | Indonesia | `https://idn.nxlink.ai`          | `https://api-idn.nxlink.ai` |

## Authentication

See the [API interface contract](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics).

## Request Parameters

### Headers

| Parameter | Type   | Required | Example                          | Description                                                                                                            |
| :-------- | :----- | :------- | :------------------------------- | :--------------------------------------------------------------------------------------------------------------------- |
| accessKey | String | Yes      | fme2na3kdi3ki                    | User identity.                                                                                                         |
| ts        | String | Yes      | 1655710885431                    | Timestamp in milliseconds; the server permits a maximum clock difference of 60 seconds.                                |
| bizType   | String | Yes      | 8                                | Fixed business type: `8`.                                                                                              |
| action    | String | Yes      | cc                               | Fixed business operation: `cc`.                                                                                        |
| sign      | String | Yes      | 6e9506557d1f289501d333ee2c365826 | Request signature; see the [signature algorithm](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics). |

### JSON Body

| Parameter | Type    | Required | Example    | Description                                                   |
| :-------- | :------ | :------- | :--------- | :------------------------------------------------------------ |
| tenantId  | Integer | Yes      | 144        | Team ID, obtained from and configured in the NXCLOUD console. |
| sipNumber | string  | Yes      | NX10000001 | Unique agent number.                                          |

## Request Example

```json
{
  "tenantId": 144,
  "sipNumber": "NX10000001"
}
```

## Response Parameters

| Parameter | Type    | Description       |
| :-------- | :------ | :---------------- |
| code      | Integer | Result code.      |
| data      | Object  | Response data.    |
| msg       | String  | Response message. |

On success, the `data` items contain:

| Field         | Type           | Required | Constraint | Description                                          |
| :------------ | :------------- | :------- | :--------- | :--------------------------------------------------- |
| callOutPrefix | string         | false    | none       | Outbound dialing prefix.                             |
| countryId     | integer(int64) | false    | none       | `cc_country.id`.                                     |
| countryName   | string         | false    | none       | `cc_country.cname`.                                  |
| gatewayId     | integer(int64) | false    | none       | External gateway ID.                                 |
| number        | string         | false    | none       | Number.                                              |
| remark        | string         | false    | none       | Remark.                                              |
| remoteIp      | string         | false    | none       | IP address.                                          |
| routerId      | string         | false    | none       | Route ID.                                            |
| routerName    | string         | false    | none       | Route name.                                          |
| type          | integer(int32) | false    | none       | Number type: `0` DID, `-1` random number, `1` route. |

## Response Examples

### Success

```json
{
  "reqId": "a23738fb613d889026fa2c8f4e4378f1",
  "code": 0,
  "msg": "Success",
  "data": [
    {
      "callOutPrefix": "string",
      "countryId": 0,
      "countryName": "string",
      "gatewayId": 0,
      "number": "string",
      "remark": "string",
      "remoteIp": "string",
      "routerId": "string",
      "routerName": "string",
      "type": 0
    },
    {
      "callOutPrefix": "string",
      "countryId": 0,
      "countryName": "string",
      "gatewayId": 0,
      "number": "string",
      "remark": "string",
      "remoteIp": "string",
      "routerId": "string",
      "routerName": "string",
      "type": 1
    }
  ]
}
```

### Failure

```json
{
  "reqId": "FFDD1791E22F4D9DBA967C245C58E544",
  "code": 1001,
  "msg": "Authorization Failed",
  "data": {}
}
```

## Response Codes

| Code      | Message               | Resolution                 |
| :-------- | :-------------------- | :------------------------- |
| 0         | Request successful    | —                          |
| 88        | Request failed        | Contact technical support. |
| 99        | System error          | Contact technical support. |
| 1000~100X | Authentication failed | See API authentication.    |
