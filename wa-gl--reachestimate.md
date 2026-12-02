# Estimated number of people covered and cost (reachestimate)

Obtain the estimated delivery volume and cost range under different maximum price amounts through the API for pre-launch budget and coverage planning.

- URL: `https://api2.nxcloud.com/api/wa/reachestimate`
- Method: `POST`
- Content-Type: `application/json`
- Authentication required: `Yes`

## Interface description

Reach estimates help you understand expected delivery volumes and costs for different maximum price levels.

Estimated delivery volumes and cost ranges are available for various maximum price amounts.
Estimates are generated using historical data and are provided for reference and planning purposes only. There is no guarantee of future delivery results, costs or performance. Actual results may vary due to changes in platform conditions or other variables.

## Authentication mechanism

For authentication rules, please refer to the address: [API interface calling convention](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics)

## Request parameters

### Header parameters

| Parameter name | Type   | Required | Example value                    | Description                                                                                                              |
| -------------- | ------ | -------- | -------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| accessKey      | String | Yes      | fme2na3kdi3ki                    | User ID                                                                                                                  |
| ts             | String | Yes      | 1655710885431                    | Current request timestamp (milliseconds), the maximum time error allowed by the server for client requests is 60 seconds |
| bizType        | String | Yes      | 2                                | WhatsApp business type, fixed value `2`                                                                                  |
| action         | String | Yes      | mt                               | Business operation identifier                                                                                            |
| sign           | String | Yes      | 6e9506557d1f289501d333ee2c365826 | API input parameter signature, see the authentication document                                                           |

### Body parameters

| Parameter name    | Type   | Required | Example value | Description                                                         |
| ----------------- | ------ | -------- | ------------- | ------------------------------------------------------------------- |
| appkey            | String | Yes      | Xxx           | Application appkey                                                  |
| messaging_product | String | Yes      | whatsapp      | Messaging channel, fixed value `whatsapp`                           |
| business_phone    | String | Yes      | Xxx           | Merchant mobile phone number (requires country code)                |
| country           | String | Yes      | CN            | Target location ISO2 country code                                   |
| date_interval     | String | Yes      | L1D           | Historical data lookback window, supports `L1D`/`L7D`/`L14D`/`L28D` |

## Request example

```json
{
  "appkey": "xxx",
  "messaging_product": "whatsapp",
  "business_phone": "xxx",
  "country": "CN",
  "date_interval": "L1D"
}
```

## Response parameters

| Parameter name | Type       | Description                                       |
| -------------- | ---------- | ------------------------------------------------- |
| code           | Integer    | Result encoding                                   |
| data           | JsonObject | Estimated results or downstream error information |
| message        | String     | Request result description                        |

### data field description (successful scenario)

| Field name    | Type          | Description                                                           |
| ------------- | ------------- | --------------------------------------------------------------------- |
| waba_currency | String        | WhatsApp Business business account currency                           |
| estimates     | Array<Object> | Delivery and cost estimates corresponding to different bidding levels |

### estimates[] field description

| Field name             | Type   | Description                                                                                                                                           |
| ---------------------- | ------ | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| bid_amount             | Number | Maximum price per 1,000 message deliveries (minimum unit of WABA currency) [Minimum unit of currency (cents for US dollars, paisa for Indian rupees)] |
| users                  | Number | Target number of users (fixed to 1000 in Beta stage)                                                                                                  |
| deliveries_lower_bound | Number | The lower limit of the expected delivery quantity at this maximum price                                                                               |
| deliveries_upper_bound | Number | The upper limit of expected delivery quantity at this maximum price                                                                                   |
| cost_lower_bound       | Number | Estimated lower average cost per 1,000 deliveries (smallest unit in WABA currency)                                                                    |
| cost_upper_bound       | Number | Estimated average cost upper limit per 1,000 deliveries (minimum unit in WABA currency)                                                               |

## Response example

### Success Example

```json
{
  "code": 0,
  "data": {
    "waba_currency": "USD",
    "estimates": [
      {
        "deliveries_lower_bound": 0.0,
        "cost_lower_bound": 0.0,
        "deliveries_upper_bound": 83.0,
        "bid_amount": 1830.0,
        "cost_upper_bound": 387.6,
        "users": 1000.0
      },
      {
        "deliveries_lower_bound": 0.0,
        "cost_lower_bound": 0.0,
        "deliveries_upper_bound": 85.0,
        "bid_amount": 2196.0,
        "cost_upper_bound": 765.15936364424,
        "users": 1000.0
      }
    ]
  },
  "message": "success"
}
```

### Failure example: Downstream data is temporarily unavailable (Stale Data)

```json
{
  "code": 0,
  "data": {
    "error": {
      "error_user_title": "Stale Data",
      "code": 2.0,
      "error_subcode": 5042002.0,
      "message": "Service temporarily unavailable",
      "type": "OAuthException",
      "is_transient": true,
      "fbtrace_id": "A0nZsOkh8MI2X8q_NB09gsU",
      "error_user_msg": "The reach estimation contains stale data. We are working fast to have this fixed. Please try again later."
    }
  },
  "message": "success"
}
```

### Failure example: missing parameter

```json
{
  "code": 9000,
  "data": null,
  "message": "country not null"
}
```

## Response code description

| code      | message                                              | description                                                                                                                      |
| --------- | ---------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| 0         | success                                              | The request has been processed successfully; if `data.error` is not empty, it means that the downstream returns a business error |
| -1        | failure                                              | System abnormality, please contact technical support                                                                             |
| 1000~100X | Authentication issues                                | For details, see the API authentication document                                                                                 |
| 9000      | Parameter exception                                  | Parameter missing or format error                                                                                                |
| 9001      | System business error                                | Please contact technical personnel for troubleshooting                                                                           |
| 10003     | This WhatsApp number is not bound to the application | Please complete the binding of the number and application first                                                                  |

## Notes on docking

1. `country` and `date_interval` are required fields. If they are missing, a parameter error will be returned directly.
2. `date_interval` only supports: `L1D`, `L7D`, `L14D`, `L28D`.
3. Suggested business success determination conditions: `code == 0` and `data.error` does not exist.
4. The estimated results are only used for planning and are not actual delivery and cost commitments.
