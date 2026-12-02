# Login Verification Status Callback

Pushes the login verification status.

**Request URL:**

- The HTTP endpoint for delivery receipt (DR) callbacks, provided by the customer.
- Example: `http://106.15.34.94:8989/ota/callback`

**Request method:**

- POST
- Parameters are passed in the URL query string.

**Parameters:**

| Parameter | Required | Type   | Description                                                                                                                                 |
| :-------- | :------- | :----- | :------------------------------------------------------------------------------------------------------------------------------------------ |
| requestId | Yes      | string | The `requestId` obtained from the one-click login request.                                                                                  |
| phone     | Yes      | string | Phone number.                                                                                                                               |
| status    | Yes      | string | Identity verification result: `SUCCESS` (success), `PENDING` (pending), `MISMATCH` (mismatch), `FAILURE` (failure), or `UNKNOWN` (unknown). |
| drTime    | Yes      | string | Delivery receipt time in `yyyy-MM-dd HH:mm:ss` format.                                                                                      |

**Callback example:**

```
http://106.15.34.94:8080/ota/callback?phone=6282167624806&requestId=b308d94a73f94e6d84ae975c41f4b2a6&drtime=2021-02-26 10:01:15&status=SUCCESS
```

**Customer endpoint response:**

- Return the string `success` on success.
- Return the string `error` on failure.
