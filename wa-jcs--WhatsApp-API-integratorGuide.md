# WhatsApp Integrator Integration Guide

This guide is for integrators embedding NXCloud WhatsApp registration into their own platform. It covers the complete journey from creating a customer application to retrieving registered phone numbers.

> This is a workflow guide. Refer to each linked API page for the complete field definitions and response codes. These APIs are available only to authorized integrators.

## 1. Integration flow

```text
Integrator backend
  ├─ 1. Create a customer application and receive app_id and appkey
  ├─ 2. Obtain an embedded registration-page token
  └─ 5. Query the customer application's phone-number list

Integrator frontend
  ├─ 3. Open the registration page with the SDK or embed it in an iframe
  └─ 4. Receive the closePage notification and refresh the status
```

| Step | Caller   | Action                                                                                                                 | Result                                             |
| ---- | -------- | ---------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------- |
| 1    | Backend  | [Create customer application](https://github.com/nxtele/http-api-document-en/wiki/WhatsApp-API-createApp)              | Obtain `app_id` and `appkey`                       |
| 2    | Backend  | [Integrator login](https://github.com/nxtele/http-api-document-en/wiki/WhatsApp-API-login)                             | Obtain an embedded-page `token`                    |
| 3    | Frontend | Open the registration page through the SDK or iframe                                                                   | The customer completes WhatsApp registration       |
| 4    | Frontend | Listen for iframe `postMessage`                                                                                        | Refresh the status after receiving `closePage`     |
| 5    | Backend  | [Query customer application phone numbers](https://github.com/nxtele/http-api-document-en/wiki/WhatsApp-API-phoneList) | Obtain registered phone numbers and their statuses |

## 2. Prerequisites

- Obtain your integrator API `accessKey` and the credentials required to sign requests.
- Generate request signatures on the backend according to the [API calling convention](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics).
- Use HTTPS for the site embedding the registration page. If using an iframe, allow the NXCloud registration page to load.
- Treat `token`, `appkey`, signatures, and other credentials as sensitive data. Do not commit them to frontend code, browser logs, or public repositories.

All backend APIs use `POST` with `application/json`. Include the following headers in every call:

| Header      | Fixed value / description                                                 |
| ----------- | ------------------------------------------------------------------------- |
| `accessKey` | Integrator identity                                                       |
| `ts`        | Current timestamp in milliseconds; the permitted clock skew is 60 seconds |
| `bizType`   | Fixed value: `2` for WhatsApp                                             |
| `action`    | The API action, such as `createApp`, `login`, or `phoneList`              |
| `sign`      | Signature generated according to the API calling convention               |

## 3. Create a customer application

Before registering a customer, call the Create Customer Application API from your backend. Its `app_id` is used to open the registration page, while `appkey` is used later to query this application's phone numbers.

```json
{
  "app_name": "Customer WhatsApp Application",
  "webhook": "https://example.com/webhooks/whatsapp",
  "dr_sign_algo": "sha256"
}
```

Store sensitive response fields securely on the backend:

```json
{
  "code": 0,
  "data": {
    "app_id": 1000,
    "app_name": "Customer WhatsApp Application",
    "app_key": "<APPKEY>"
  },
  "message": "Request successful"
}
```

See [Create customer application](https://github.com/nxtele/http-api-document-en/wiki/WhatsApp-API-createApp) for all fields.

## 4. Obtain a registration-page token

Call the Integrator Login API from your backend. Set `action` to `login`; the request body is empty. A successful response contains the `token` for the registration page.

```json
{
  "code": 0,
  "data": {
    "token": "<EMBEDDED_PAGE_TOKEN>"
  },
  "message": "Request successful"
}
```

Deliver the token only to the authenticated frontend session that needs to open the page. Do not persist it unnecessarily or write it to URL logs. See [Integrator login](https://github.com/nxtele/http-api-document-en/wiki/WhatsApp-API-login) for complete details.

## 5. Open the registration page

Choose one of the following options. Both require `appId` and `token`.

### 5.1 Option 1: Open a new tab using the SDK

Add the SDK to the page:

```html
<script src="https://www.nxcloud.com/integrator/sdk.js"></script>
```

Call it from the user's registration-button click:

```html
<button type="button" onclick="openWhatsAppRegistration()">
  Register WhatsApp
</button>

<script>
  function openWhatsAppRegistration() {
    NXWhatsApp({
      appId: "<APP_ID>",
      token: "<EMBEDDED_PAGE_TOKEN>",
    });
  }
</script>
```

Calling it directly from a user gesture avoids browser popup blocking.

### 5.2 Option 2: Embed the page in an iframe

```html
<iframe
  id="nx-whatsapp-register"
  title="WhatsApp registration"
  src="https://www.nxcloud.com/integrator/#/register?token=<EMBEDDED_PAGE_TOKEN>&appId=<APP_ID>&language=en&imgurl=<LOGO_URL>&title=<TITLE>&button=<BUTTON_TEXT>&btncolor=00A062"
  frameborder="0"
  width="100%"
  height="800"
>
</iframe>
```

The optional URL parameters are:

| Parameter  | Required | Default                                 | Description                                                       |
| ---------- | -------- | --------------------------------------- | ----------------------------------------------------------------- |
| `token`    | Yes      | -                                       | Embedded-page token                                               |
| `appId`    | Yes      | -                                       | Customer application's `app_id`                                   |
| `language` | No       | `cn`                                    | Page language                                                     |
| `imgurl`   | No       | -                                       | HTTPS URL for the logo above the title                            |
| `title`    | No       | `WhatsApp Integrator Open Platform`     | Page title                                                        |
| `button`   | No       | `Select to start WhatsApp registration` | Registration button text                                          |
| `btncolor` | No       | `00A062`                                | Registration-button background as a hexadecimal color without `#` |

URL-encode parameters, especially `title`, `button`, and the logo URL.

## 6. Listen for the registration-page close notification

When using an iframe, closing the registration page sends the string `closePage` through `postMessage`. After receiving it, notify the user and ask your backend to refresh the phone status.

```javascript
const iframe = document.getElementById("nx-whatsapp-register");

window.addEventListener("message", (event) => {
  // In production, restrict this to the trusted NXCloud registration-page origin.
  if (event.data !== "closePage") return;

  // For example, call your backend, which then queries the phone-number list.
  refreshCustomerWhatsAppNumbers();
});
```

Do not treat `closePage` alone as a successful registration. Use the actual status returned by the phone-number list API.

## 7. Query registration results

Use the `appkey` saved in step 1 to call the phone-number list API from your backend:

```json
{
  "appkey": "<APPKEY>"
}
```

Common response fields include:

| Field                      | Description                                                  |
| -------------------------- | ------------------------------------------------------------ |
| `display_phone_number`     | Registered WhatsApp phone number                             |
| `verified_name`            | Display name                                                 |
| `status`                   | Phone status, such as `CONNECTED`, `PENDING`, or `BANNED`    |
| `quality_rating`           | Phone quality, such as `GREEN`, `YELLOW`, `RED`, or `UNKNOW` |
| `code_verification_status` | `VERIFIED` or `NOT_VERIFIED`                                 |
| `waba_id` / `waba_name`    | WhatsApp Business Account ID and name                        |

See [Customer application phone-number list](https://github.com/nxtele/http-api-document-en/wiki/WhatsApp-API-phoneList) for all status values.

## 8. Security and troubleshooting checklist

- Generate API signatures on the backend only; never expose signing secrets to the browser.
- Redact `token`, `sign`, `appkey`, and phone numbers in logs.
- `code = 0` confirms that the API call succeeded. Check the returned `status`, verification state, and name-review state before treating a phone number as usable.
- For `1000~100X`, check signatures and timestamps. `9007` means the caller is not an integrator. For `9008` or `9010`, check the `appkey` and its ownership.
- If the registration page cannot open, check the SDK/iframe URL, `appId`, `token`, HTTPS, and browser popup or iframe policies.

## 9. Related documentation

- [Create customer application](https://github.com/nxtele/http-api-document-en/wiki/WhatsApp-API-createApp)
- [Integrator login](https://github.com/nxtele/http-api-document-en/wiki/WhatsApp-API-login)
- [Customer application phone-number list](https://github.com/nxtele/http-api-document-en/wiki/WhatsApp-API-phoneList)
- [API calling convention](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics)

## 10. Appendix: end-to-end sequence and registration page

### End-to-end sequence

![WhatsApp integrator end-to-end sequence](/images/whatsapp-integrator-sequence-en.png)

### Registration page example

![WhatsApp integrator registration page example](/images/whatsapp-integrator-registration-page.png)
