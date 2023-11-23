# Stop Calls
## Brief Overview 
This interface can stop calls of a batch of orders
> Only calls that have not been made out will be stopped, otherwise it will return an error notification

## Request Method
* URL: https://nxbot.nxcloud.com/callcentre/api/v3/stopOrder
* Method: POST  
* Content-Type: application/json
* Requires authentication: Yes
* authentication: refer to [CallBot Authentication](https://github.com/nxtele/http-api-document-en/wiki/callbot-authentication)

## Request Body


|Name|Location|Type|Required|English Name|Description|
|-|-|-|-|-|-|
|requestID|header|string| Yes ||Unique request id|
|uuid|header|string| Yes ||UUID provided by callee|
|createTs|header|string| Yes ||Request timestamp (seconds level)|
|sign|header|string| Yes ||Signature|  
|body|body|object| No ||None|
|» productID|body|string| Yes | Product ID|Fixed value "callbot"|
|» userTaskID|body|string| Yes | Task ID|Requester's task ID (generated and guaranteed to be unique by caller), recommended to use UUID|
|» orderIDs|body|[string]| Yes | Order ID List|None|


```json
{
  "productID": "callbot",
  "userTaskID": "string",
  "orderIDs": [
    "string"
  ]
}
```

## Response Body
Status code **200**

|Name|Type|Required|Constraint|Description|
|-|-|-|-|-|
|» retCode|integer|true|none|0 for success, others for failure|
|» retMsg|string|true|none|none|
|» responseID|string|true|none|Random unique ID for request tracking, need to provide this request's responseID when locating problems|
|» totalCount|integer|true|none|none|
|» successCount|integer|true|none|none|  
|» errList|[object]|true|none|none|
|»» orderID|string|true|none|none|
|»» errMsg|string|true|none|none|


```json
{
    "retCode": 0,
    "retMsg": "string",
    "responseID": "string",
    "totalCount": 0,  
    "successCount": 0,
    "errList": [
        {
            "orderID": "string",
            "errMsg": "unvalid"
        }
    ]
}
```

# Return Response Code Enumeration

| Return Response Code | Error Reason |
|-|-|
| 0 | Success |
| 1 | General error | 
| 2 | Missing parameter |
| 3 | Parameter format error |
| 4 | Parameter value error |  
| 4001 | Parameter content capacity error (too many array elements) |
| 5 | Server maintenance |
| 5001 | Internal server error |
| 6 | Signature incorrect |
| 6001 | Missing signature |
| 6001 | Missing signature |
| 6002 | Account does not exist|
| 6003 | User does not have permission|
| 7 | System busy|