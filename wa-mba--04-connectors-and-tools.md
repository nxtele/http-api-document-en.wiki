#04 Connector Tool

This document describes the Meta Business Agent connector and tool-related open APIs. Connectors are used to define external systems accessible to the agent, connector tools are used to declare specific executable actions, and credentials and certificate interfaces are used to maintain the authentication configuration required for tool operation.

## Authentication mechanism

For authentication rules, please refer to: [API interface calling convention](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics)

### Header parameters

| Parameter name | Type   | Required | Example value                      | Description                                                                                                 |
| -------------- | ------ | -------- | ---------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| accessKey      | String | Yes      | `fme2na3kdi3ki`                    | User identity.                                                                                              |
| ts             | String | Yes      | `1655710885431`                    | The current request timestamp, in milliseconds; the maximum time error allowed by the server is 60 seconds. |
| bizType        | String | Yes      | `2`                                | WhatsApp business type, fixed transmission `2`.                                                             |
| action         | String | Yes      | `mt`                               | WhatsApp business operation, fixedly passed `mt`.                                                           |
| sign           | String | Yes      | `6e9506557d1f289501d333ee2c365826` | API input parameter signature, please see the API interface calling convention for the algorithm.           |

## Unified return fields

| Field name | Field type        | Field meaning                                                                                                                |
| ---------- | ----------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| code       | integer           | Platform unified response code, `0` means the request is successful.                                                         |
| data       | object/array/null | Specific business data. The "parameter fields" of each interface in this document describe the internal structure of `data`. |
| message    | string            | The platform responds to messages uniformly, and successful examples are unified as `success`.                               |

Error object field (used when Meta original interface `StandardError` is transparently transmitted to `data`):

| Field name | Field type | Field meaning                                                                                  |
| ---------- | ---------- | ---------------------------------------------------------------------------------------------- |
| title      | string     | Error title, used to summarize the error type.                                                 |
| detail     | string     | Error details, usually including specific illegal parameters or failure reasons.               |
| type       | string     | Optional. Error type URI or classification identifier.                                         |
| status     | integer    | Optional. Meta original interface HTTP status code, such as `400`, `401`, `404`, `429`, `500`. |

Common request fields:

| Field name        | Field type | Field meaning                                                                                                                        |
| ----------------- | ---------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| appkey            | String     | Client WhatsApp application ID. The server uses this to identify the calling application and its configuration.                      |
| messaging_product | String     | Messaging product type. Meta Business Agent currently transmits `whatsapp`.                                                          |
| business_phone    | String     | Merchant WhatsApp number, with country code; used to locate the WhatsApp Business Phone Number to which Meta Business Agent belongs. |
| connector_id      | string     | The unique identifier of the connector; used for details, updates, deletions, credentials, logs, and tool-related interfaces.        |
| tool_id           | string     | The unique identifier of the connector tool; tool details, update, delete, and running interface usage.                              |

## 1. Connector

### 1.1 Get the agent connector

| Item                  | Content                         |
| --------------------- | ------------------------------- |
| Interface Description | Get Agent Connector             |
| API interface         | `POST /api/wa/ai/listConnector` |

Request example:

```json
{
  "appkey": "xxx",
  "messaging_product": "whatsapp",
  "business_phone": "xxx"
}
```

Return example:

```json
{
  "code": 0,
  "data": [
    {
      "auth_type": "OAUTH2_CLIENT_CREDENTIALS",
      "user_auth_injection_config": {
        "prefix": "Bearer",
        "location": "headers",
        "field_name": "Authorization"
      },
      "connector_protocol": "HTTP",
      "connection_status": {
        "error_message": "null",
        "status": "ACTIVE"
      },
      "name": "shopify_order_management_make",
      "base_url": "https://demo-fashion-store.myshopify.com/admin/api/2026-01",
      "description": "Connects to the Shopify Admin API for managing customer orders, processing refunds and returns, and checking product inventory availability.",
      "id": "pfbid02swzhC8JEbSuBMczNdf9Efp3WPtjMt5zsAEGYhj99HGV6WLYZGdBZWhh3rS7Vije76634Q2tVEfRjo3RxwKjqb3ds527xpGjGMQl",
      "mcp_tool_sync": "null",
      "auth_config": "null",
      "mtls_config": "null"
    },
    {
      "auth_type": "OAUTH2_CLIENT_CREDENTIALS",
      "user_auth_injection_config": {
        "prefix": "Bearer",
        "location": "headers",
        "field_name": "Authorization"
      },
      "connector_protocol": "HTTP",
      "connection_status": {
        "error_message": "null",
        "status": "ACTIVE"
      },
      "name": "shopify_order_management",
      "base_url": "https://demo-fashion-store.myshopify.com/admin/api/2026-01",
      "description": "Connects to the Shopify Admin API for managing customer orders, processing refunds and returns, and checking product inventory availability.",
      "id": "pfbid0HQVUhPEGXu2CUdHbY4E62c3dFEeBx6mtDW8BnKhA8Gec4N3VvXkEKS8FTk6zZJD7uLDr2UQn7dxB98LM4K5HDSSfFLFJUxCybmggl",
      "mcp_tool_sync": "null",
      "auth_config": "null",
      "mtls_config": "null"
    }
  ],
  "message": "success"
}
```

Connector fields:

| Field name                                                       | Field type         | Field meaning                                                                                                                                                                                               |
| ---------------------------------------------------------------- | ------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| connector_id                                                     | string             | Connector ID to use when requesting details, updates, deletes, credentials, logs, tools.                                                                                                                    |
| id                                                               | string             | The unique identifier of the connector.                                                                                                                                                                     |
| name                                                             | string             | Connector display name. You should use a name that clearly identifies the external service.                                                                                                                 |
| description                                                      | string             | Connector integration object and usage description. The agent understands the connector capabilities based on this description.                                                                             |
| base_url                                                         | string             | External API base URL.                                                                                                                                                                                      |
| connector_protocol                                               | string             | Actual return extension fields. The connector protocol, currently `HTTP`.                                                                                                                                   |
| mcp_tool_sync                                                    | object/string/null | Actual return of extended fields. The MCP tool synchronizes relevant information; the source LLM schema is not expanded, and the caller returns transparent transmission display according to the platform. |
| auth_type                                                        | string             | Connector authentication type, optional `OAUTH2`, `OAUTH2_CLIENT_CREDENTIALS`, `API_KEY`, `BASIC`, `CUSTOM`, `NONE`; currently only `OAUTH2_CLIENT_CREDENTIALS`, `API_KEY`, `NONE` is supported.            |
| auth_config                                                      | object             | Authentication configuration. Set `oauth2_client_credentials` when `auth_type=OAUTH2_CLIENT_CREDENTIALS`, set `api_key` when `auth_type=API_KEY`, omit this field when `auth_type=NONE`.                    |
| auth_config.oauth2_client_credentials                            | object             | OAuth 2.0 client credentials configuration, only provided when `auth_type=OAUTH2_CLIENT_CREDENTIALS`.                                                                                                       |
| auth_config.oauth2_client_credentials.token_url                  | string             | The Token URL used to request the OAuth access token.                                                                                                                                                       |
| auth_config.oauth2_client_credentials.scopes_to_request          | array<string>      | List of OAuth scopes that need to be applied for.                                                                                                                                                           |
| auth_config.oauth2_client_credentials.token_request_content_type | string             | Token request content type, supports `application/x-www-form-urlencoded`, `application/json`, and the default is `application/x-www-form-urlencoded`.                                                       |
| auth_config.oauth2_client_credentials.client_id                  | string             | OAuth client ID.                                                                                                                                                                                            |
| auth_config.oauth2_client_credentials.client_secret              | string             | OAuth client secret.                                                                                                                                                                                        |
| auth_config.api_key                                              | object             | API Key configuration, only provided when `auth_type=API_KEY`.                                                                                                                                              |
| auth_config.api_key.headers                                      | array<object>      | API Key field added as HTTP Header.                                                                                                                                                                         |
| auth_config.api_key.query_params                                 | array<object>      | API Key field added as query parameter.                                                                                                                                                                     |
| auth_config.api_key.body_params                                  | array<object>      | API Key field added as JSON body parameter.                                                                                                                                                                 |
| auth_config.api_key.\*.field_name                                | string             | Header, query parameter, or body field name.                                                                                                                                                                |
| auth_config.api_key.\*.value                                     | string             | The key value of this API Key field.                                                                                                                                                                        |
| auth_config.api_key.\*.prefix                                    | string             | Optional value prefix, such as `Bearer`.                                                                                                                                                                    |
| user_auth_injection_config                                       | object             | User authorization token injection configuration, used to inject user authorization in tool requests.                                                                                                       |
| user_auth_injection_config.location                              | string             | token injection location, optional `body`, `headers`, `path`, `query`.                                                                                                                                      |
| user_auth_injection_config.field_name                            | string             | The field name used by the injection token, such as `Authorization`, `X-User-Token`.                                                                                                                        |
| user_auth_injection_config.prefix                                | string             | token value prefix, for example `Bearer`.                                                                                                                                                                   |
| requires_certificate                                             | boolean            | Whether to require mTLS client certificate. When set to `true`, the certificate update interface needs to be called to provide the certificate.                                                             |
| mtls_config                                                      | object             | mTLS certificate metadata and PEM contents; private key is never returned.                                                                                                                                  |
| mtls_config.has_certificate                                      | boolean            | Whether the mTLS certificate has been configured.                                                                                                                                                           |
| mtls_config.fingerprint                                          | string             | Certificate SHA-256 fingerprint.                                                                                                                                                                            |
| mtls_config.expires_at                                           | integer            | Certificate expiration time, Unix second-level timestamp.                                                                                                                                                   |
| mtls_config.subject                                              | string             | Certificate subject DN.                                                                                                                                                                                     |
| mtls_config.client_certificate                                   | string             | PEM encoded client certificate, which is public content and can be displayed safely.                                                                                                                        |
| mtls_config.ca_certificate                                       | string             | PEM encoded CA certificate chain, which is public content and can be displayed safely.                                                                                                                      |
| connection_status                                                | object             | Connection status information.                                                                                                                                                                              |
| connection_status.status                                         | string             | Current connection status, optional `PENDING_OAUTH`, `ACTIVE`, `EXPIRED`, `ERROR`.                                                                                                                          |
| connection_status.error_message                                  | string             | Error message when connection fails.                                                                                                                                                                        |

### 1.2 Create an agent connector

| Item                  | Content                           |
| --------------------- | --------------------------------- |
| Interface Description | Create Agent Connector            |
| API interface         | `POST /api/wa/ai/createConnector` |

Request example:

```json
{
  "appkey": "xxx",
  "messaging_product": "whatsapp",
  "business_phone": "xxx",
  "name": "shopify_order_management",
  "description": "Connects to the Shopify Admin API for managing customer orders, processing refunds and returns, and checking product inventory availability.",
  "base_url": "https://demo-fashion-store.myshopify.com/admin/api/2026-01",
  "auth_type": "OAUTH2_CLIENT_CREDENTIALS",
  "auth_config": {
    "oauth2_client_credentials": {
      "token_url": "https://demo-fashion-store.myshopify.com/admin/oauth/access_token",
      "scopes_to_request": [
        "read_orders",
        "write_orders",
        "read_inventory",
        "write_returns"
      ],
      "token_request_content_type": "application/x-www-form-urlencoded",
      "client_id": "shopify_app_client_id_8f3a2c9e_demo",
      "client_secret": "shopify_app_client_secret_7b91d4e6_demo"
    }
  },
  "user_auth_injection_config": {
    "location": "headers",
    "field_name": "Authorization",
    "prefix": "Bearer"
  },
  "requires_certificate": false
}
```

Input parameter fields: public request field + connector field, the meaning of the fields is the same as "connector field".

Return example:

```json
{
  "code": 0,
  "data": null,
  "message": "success"
}
```

### 1.3 Get agent connector details

| Item                  | Content                        |
| --------------------- | ------------------------------ |
| Interface description | Get agent connector details    |
| API interface         | `POST /api/wa/ai/getConnector` |

Request example:

```json
{
  "appkey": "xxx",
  "messaging_product": "whatsapp",
  "business_phone": "xxx",
  "connector_id": "pfbid0HQVUhPEGXu2CUdHbY4E62c3dFEeBx6mtDW8BnKhA8Gec4N3VvXkEKS8FTk6zZJD7uLDr2UQn7dxB98LM4K5HDSSfFLFJUxCybmggl"
}
```

Return example:

```json
{
  "code": 0,
  "data": {
    "auth_type": "OAUTH2_CLIENT_CREDENTIALS",
    "user_auth_injection_config": {
      "prefix": "Bearer",
      "location": "headers",
      "field_name": "Authorization"
    },
    "connector_protocol": "HTTP",
    "connection_status": {
      "error_message": "null",
      "status": "ACTIVE"
    },
    "name": "shopify_order_management",
    "base_url": "https://demo-fashion-store.myshopify.com/admin/api/2026-01",
    "description": "Connects to the Shopify Admin API for managing customer orders, processing refunds and returns, and checking product inventory availability.",
    "id": "pfbid0HQVUhPEGXu2CUdHbY4E62c3dFEeBx6mtDW8BnKhA8Gec4N3VvXkEKS8FTk6zZJD7uLDr2UQn7dxB98LM4K5HDSSfFLFJUxCybmggl",
    "mcp_tool_sync": "null",
    "auth_config": "null",
    "mtls_config": "null"
  },
  "message": "success"
}
```

### 1.4 Update agent connector details

| Item                  | Content                           |
| --------------------- | --------------------------------- |
| Interface description | Update agent connector details    |
| API interface         | `POST /api/wa/ai/updateConnector` |

Request example:

```json
{
  "appkey": "xxx",
  "messaging_product": "whatsapp",
  "business_phone": "xxx",
  "connector_id": "5435345",
  "name": "shopify_order_management",
  "description": "Connects to the Shopify Admin API for managing customer orders, processing refunds and returns, and checking product inventory availability.",
  "base_url": "https://demo-fashion-store.myshopify.com/admin/api/2026-01",
  "auth_type": "OAUTH2_CLIENT_CREDENTIALS",
  "auth_config": {
    "oauth2_client_credentials": {
      "token_url": "https://demo-fashion-store.myshopify.com/admin/oauth/access_token",
      "scopes_to_request": [
        "read_orders",
        "write_orders",
        "read_inventory",
        "write_returns"
      ],
      "token_request_content_type": "application/x-www-form-urlencoded",
      "client_id": "shopify_app_client_id_8f3a2c9e_demo",
      "client_secret": "shopify_app_client_secret_7b91d4e6_demo"
    }
  },
  "user_auth_injection_config": {
    "location": "headers",
    "field_name": "Authorization",
    "prefix": "Bearer"
  },
  "requires_certificate": false
}
```

Input parameter fields: public request fields, `connector_id` + new connector fields. The field meaning is the same as "Create Agent Connector".

Return example:

```json
{
  "code": 0,
  "data": {
    "detail": "5435345",
    "title": "Invalid PFBID provided in the request",
    "status": 400.0
  },
  "message": "success"
}
```

Supplementary mock return example (by LLM structure):

```json
{
  "code": 0,
  "data": {
    "id": "connector_mock_001",
    "name": "shopify_order_management",
    "description": "Connects to the Shopify Admin API for managing customer orders, processing refunds and returns, and checking product inventory availability.",
    "base_url": "https://demo-fashion-store.myshopify.com/admin/api/2026-01",
    "auth_type": "OAUTH2_CLIENT_CREDENTIALS",
    "auth_config": null,
    "mtls_config": {
      "has_certificate": false,
      "fingerprint": "sha256:mock",
      "expires_at": 1810000000,
      "subject": "CN=demo-shopify-connector"
    },
    "connection_status": {
      "status": "ACTIVE",
      "error_message": null
    },
    "user_auth_injection_config": {
      "location": "headers",
      "field_name": "Authorization",
      "prefix": "Bearer"
    }
  },
  "message": "success"
}
```

### 1.5 Delete agent connector details

| Item                  | Content                           |
| --------------------- | --------------------------------- |
| Interface description | Delete agent connector details    |
| API interface         | `POST /api/wa/ai/deleteConnector` |

Request example:

```json
{
  "appkey": "xxx",
  "messaging_product": "whatsapp",
  "business_phone": "xxx",
  "connector_id": "5435345"
}
```

Return example:

```json
{
  "code": 0,
  "data": {
    "detail": "5435345",
    "title": "Invalid PFBID provided in the request",
    "status": 400.0
  },
  "message": "success"
}
```

Supplementary mock return example (by LLM structure):

```json
{
  "code": 0,
  "data": null,
  "message": "success"
}
```

### 1.6 Refresh MCP Connector Tools

| Item                   | Content                                                                   |
| ---------------------- | ------------------------------------------------------------------------- |
| Interface Description  | Discovers remote MCP Server tools and refreshes the connector tool cache. |
| API interface          | `POST /api/wa/ai/refreshMCPTools`                                         |
| Timeout recommendation | Remote discovery can take time; configure a 120-second client timeout.    |

Request example:

```json
{
  "appkey": "xxx",
  "business_phone": "xxx",
  "messaging_product": "whatsapp",
  "connector_id": "pfbid02GU...PdydNl"
}
```

Response example:

```json
{
  "reqId": "29C82FE...16E81C5",
  "code": 0,
  "msg": "Success",
  "data": {
    "auth_type": "OAUTH2_CLIENT_CREDENTIALS",
    "connector_protocol": "MCP",
    "connection_status": { "error_message": null, "status": "ACTIVE" },
    "name": "nxcloud_dashboard_mcp",
    "base_url": "https://xxx",
    "description": "Provides read-only access to query phone number configurations by customer name and logistics tracking information by order number.",
    "id": "pfbid02GU...PdydNl",
    "mcp_tool_sync": {
      "tool_count": 2,
      "fingerprint": "112488cf...af406425",
      "last_successful_at": 1794963030,
      "status": "ERROR",
      "last_attempted_at": 1795684845
    },
    "auth_config": null,
    "mtls_config": null
  }
}
```

Request fields: public request fields plus `connector_id`; see the Common Request Fields table.

Security note: `appkey`, business phone number, connector ID, request trace ID, service URL, and tool fingerprint in this document are masked examples. Never record full `appkey`, phone numbers, connector IDs, `auth_config`, OAuth client secrets, API keys, certificate private keys, or access tokens in browser logs, frontend source code, public repositories, or error messages.

Response fields:

| Field                     | Type        | Description                                                                                                                                                          |
| ------------------------- | ----------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `reqId`                   | string      | Request trace ID. Provide it to the platform when troubleshooting.                                                                                                   |
| `code`                    | integer     | Platform response code. `0` means the request was processed; use `data.mcp_tool_sync.status` to determine whether this refresh succeeded.                            |
| `msg`                     | string      | Response message for this request.                                                                                                                                   |
| `data.id`                 | string      | Unique connector ID; corresponds to the request `connector_id`.                                                                                                      |
| `data.name`               | string      | Connector display name.                                                                                                                                              |
| `data.description`        | string      | Connector purpose; the agent uses it to understand capability boundaries.                                                                                            |
| `data.base_url`           | string      | Remote MCP Server base URL.                                                                                                                                          |
| `data.connector_protocol` | string      | Connector protocol. An MCP connector returns `MCP`.                                                                                                                  |
| `data.auth_type`          | string      | Authentication type, such as `OAUTH2_CLIENT_CREDENTIALS`, `API_KEY`, or `NONE`.                                                                                      |
| `data.auth_config`        | object/null | Authentication configuration. It can be `null`. Never expose API keys, OAuth client secrets, tokens, or private keys to the frontend, logs, or public documentation. |
| `data.mtls_config`        | object/null | mTLS certificate metadata. It can be `null`.                                                                                                                         |
| `data.connection_status`  | object      | Connector connection state; see below.                                                                                                                               |
| `data.mcp_tool_sync`      | object/null | MCP tool synchronization state. It can be `null` for HTTP connectors.                                                                                                |

Connection state (`data.connection_status`):

| Field/value              | Description                                                                                |
| ------------------------ | ------------------------------------------------------------------------------------------ |
| `status = PENDING_OAUTH` | OAuth authorization is pending.                                                            |
| `status = ACTIVE`        | The connector connection is active; still check MCP tool synchronization.                  |
| `status = EXPIRED`       | Authorization or the connection has expired; reauthorize or update credentials.            |
| `status = ERROR`         | Connector connection failed. Show `error_message` and offer configuration review or retry. |
| `error_message`          | string/null. Detailed connection failure reason; can be `null` when healthy.               |

MCP tool synchronization state (`data.mcp_tool_sync`):

| Field/value          | Description                                                                                                                                            |
| -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `status = PENDING`   | Remote MCP tool discovery or cache synchronization is in progress.                                                                                     |
| `status = READY`     | Tool discovery and caching succeeded; the tool list can be refreshed.                                                                                  |
| `status = ERROR`     | Discovery or synchronization failed. The downstream service can retain the last successfully cached tool set; do not treat this refresh as successful. |
| `tool_count`         | integer. Number of cached remote MCP tools. The API may serialize it as `2.0`, so clients must accept numeric values.                                  |
| `fingerprint`        | string. Fingerprint of the cached tool set, useful for change detection.                                                                               |
| `last_attempted_at`  | integer/null. Unix timestamp in seconds for the latest refresh attempt.                                                                                |
| `last_successful_at` | integer/null. Unix timestamp in seconds for the latest successful refresh.                                                                             |

Client rule: show a successful refresh only when `code = 0` and `mcp_tool_sync.status = READY`. `connection_status.status = ACTIVE` and `mcp_tool_sync.status = ERROR` can coexist: the connection is healthy but this tool refresh failed.

## 2. Connector credentials

### 2.1 Update the smart agent connector API Key

| Item                  | Content                                 |
| --------------------- | --------------------------------------- |
| Interface Description | Update Agent Connector API Key          |
| API interface         | `POST /api/wa/ai/upsertConnectorApiKey` |

Request example:

```json
{
  "appkey": "xxx",
  "messaging_product": "whatsapp",
  "business_phone": "xxx",
  "connector_id": "5435345",
  "api_key_config": {
    "headers": [
      {
        "field_name": "shop-auth",
        "value": "c5GTVHbgS6g",
        "prefix": "Bearer"
      }
    ],
    "query_params": [
      {
        "field_name": "shop",
        "value": "demo-fashion-store.myshopify.com"
      }
    ],
    "body_params": [
      {
        "field_name": "shop-api-auth",
        "value": "1fQ.4tx_frCvjFtwugyiI"
      }
    ]
  }
}
```

Field description:

| Field name     | Field type    | Field meaning                                                                                                                          |
| -------------- | ------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| api_key_config | object        | To set the API Key configuration on the connector, at least one of `headers`, `query_params`, `body_params` has a valid configuration. |
| headers        | array<object> | API Key field injected as HTTP Header.                                                                                                 |
| query_params   | array<object> | The API Key field injected as a URL query parameter.                                                                                   |
| body_params    | array<object> | API Key field injected as JSON Body field.                                                                                             |
| field_name     | string        | The field name of the Header, query parameter, or body field.                                                                          |
| value          | string        | Key value.                                                                                                                             |
| prefix         | string        | Optional prefix, such as `Bearer`.                                                                                                     |

Return example:

```json
{
  "code": 0,
  "data": {
    "detail": "connector_id must be a valid PFBID",
    "title": "Invalid connector_id",
    "status": 400.0
  },
  "message": "success"
}
```

Supplementary mock return example (by LLM structure):

```json
{
  "code": 0,
  "data": {
    "id": "connector_mock_001",
    "name": "shopify_order_management",
    "description": "Connects to the Shopify Admin API for managing customer orders, processing refunds and returns, and checking product inventory availability.",
    "base_url": "https://demo-fashion-store.myshopify.com/admin/api/2026-01",
    "auth_type": "OAUTH2_CLIENT_CREDENTIALS",
    "auth_config": null,
    "mtls_config": {
      "has_certificate": false,
      "fingerprint": "sha256:mock",
      "expires_at": 1810000000,
      "subject": "CN=demo-shopify-connector"
    },
    "connection_status": {
      "status": "ACTIVE",
      "error_message": null
    },
    "user_auth_injection_config": {
      "location": "headers",
      "field_name": "Authorization",
      "prefix": "Bearer"
    }
  },
  "message": "success"
}
```

### 2.2 Update Agent Connector OAuth

| Item                  | Content                                |
| --------------------- | -------------------------------------- |
| Interface Description | Update Agent Connector OAuth           |
| API interface         | `POST /api/wa/ai/upsertConnectorOAuth` |

Request example:

```json
{
  "appkey": "xxx",
  "messaging_product": "whatsapp",
  "business_phone": "xxx",
  "connector_id": "5435345",
  "oauth_config": {
    "token_url": "https://demo-fashion-store.myshopify.com/admin/oauth/access_token",
    "scopes_to_request": [
      "read_orders",
      "write_orders",
      "read_inventory",
      "write_returns"
    ],
    "token_request_content_type": "application/x-www-form-urlencoded",
    "client_id": "shopify_app_client_id_8f3a2c9e_demo",
    "client_secret": "shopify_app_client_secret_7b91d4e6_demo"
  }
}
```

Field description:

| Field name                 | Field type    | Field meaning                                                                                 |
| -------------------------- | ------------- | --------------------------------------------------------------------------------------------- |
| oauth_config               | object        | OAuth 2.0 client credentials configuration.                                                   |
| token_url                  | string        | URL to request OAuth access token.                                                            |
| scopes_to_request          | array<string> | OAuth scope applied when requesting token.                                                    |
| token_request_content_type | string        | token request content type, supports `application/x-www-form-urlencoded`, `application/json`. |
| client_id                  | string        | OAuth client ID.                                                                              |
| client_secret              | string        | OAuth client secret.                                                                          |

Return example:

```json
{
  "code": 0,
  "data": {
    "detail": "connector_id must be a valid PFBID",
    "title": "Invalid connector_id",
    "status": 400.0
  },
  "message": "success"
}
```

Supplementary mock return example (by LLM structure):

```json
{
  "code": 0,
  "data": {
    "id": "connector_mock_001",
    "name": "shopify_order_management",
    "description": "Connects to the Shopify Admin API for managing customer orders, processing refunds and returns, and checking product inventory availability.",
    "base_url": "https://demo-fashion-store.myshopify.com/admin/api/2026-01",
    "auth_type": "OAUTH2_CLIENT_CREDENTIALS",
    "auth_config": null,
    "mtls_config": {
      "has_certificate": false,
      "fingerprint": "sha256:mock",
      "expires_at": 1810000000,
      "subject": "CN=demo-shopify-connector"
    },
    "connection_status": {
      "status": "ACTIVE",
      "error_message": null
    },
    "user_auth_injection_config": {
      "location": "headers",
      "field_name": "Authorization",
      "prefix": "Bearer"
    }
  },
  "message": "success"
}
```

### 2.3 Update the agent connector certificate

| Item                  | Content                                      |
| --------------------- | -------------------------------------------- |
| Interface Description | Update Agent Connector Certificate           |
| API interface         | `POST /api/wa/ai/upsertConnectorCertificate` |

Request example:

```json
{
  "appkey": "xxx",
  "messaging_product": "whatsapp",
  "business_phone": "xxx",
  "connector_id": "5435345",
  "client_certificate": "-----BEGIN CERTIFICATE-----\nMIID...demo...\n-----END CERTIFICATE-----\n",
  "client_key": "-----BEGIN PRIVATE KEY-----\nMIIE...demo...\n-----END PRIVATE KEY-----\n",
  "ca_certificate": "-----BEGIN CERTIFICATE-----\nMIID...optional-ca...\n-----END CERTIFICATE-----\n"
}
```

Field description:

| Field name         | Field type | Field meaning                                                                                                                                                              |
| ------------------ | ---------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| client_certificate | string     | PEM encoded client certificate, must start with `-----BEGIN CERTIFICATE-----`.                                                                                             |
| client_key         | string     | PEM encoded private key, supports PKCS8, RSA, EC private key formats.                                                                                                      |
| ca_certificate     | string     | Optional. PEM encoded CA certificate, used to verify the server certificate in the client mTLS trust chain; used when the server certificate is not issued by a public CA. |

Return example:

```json
{
  "code": -1,
  "data": null,
  "message": "Invalid connector_id: connector_id must be a valid PFBID"
}
```

Supplementary mock return example (by LLM structure):

```json
{
  "code": 0,
  "data": {
    "id": "connector_mock_001",
    "name": "shopify_order_management",
    "description": "Connects to the Shopify Admin API for managing customer orders, processing refunds and returns, and checking product inventory availability.",
    "base_url": "https://demo-fashion-store.myshopify.com/admin/api/2026-01",
    "auth_type": "OAUTH2_CLIENT_CREDENTIALS",
    "auth_config": null,
    "mtls_config": {
      "has_certificate": false,
      "fingerprint": "sha256:mock",
      "expires_at": 1810000000,
      "subject": "CN=demo-shopify-connector"
    },
    "connection_status": {
      "status": "ACTIVE",
      "error_message": null
    },
    "user_auth_injection_config": {
      "location": "headers",
      "field_name": "Authorization",
      "prefix": "Bearer"
    }
  },
  "message": "success"
}
```

## 3. Connector log

| Item                  | Content                            |
| --------------------- | ---------------------------------- |
| Interface Description | Connector Log                      |
| API interface         | `POST /api/wa/ai/listConnectorLog` |

Request example:

```json
{
  "appkey": "xxx",
  "messaging_product": "whatsapp",
  "business_phone": "xxx",
  "connector_id": "pfbid0HQVUhPEGXu2CUdHbY4E62c3dFEeBx6mtDW8BnKhA8Gec4N3VvXkEKS8FTk6zZJD7uLDr2UQn7dxB98LM4K5HDSSfFLFJUxCybmggl",
  "start_time": 1785310021,
  "end_time": 1785310023
}
```

Field description:

| Field name    | Field type | Field meaning                                                                                                              |
| ------------- | ---------- | -------------------------------------------------------------------------------------------------------------------------- |
| start_time    | integer    | Query start time, Unix second-level timestamp; default is the last 24 hours, must be within the last 7 days.               |
| end_time      | integer    | Query end time, Unix second-level timestamp; default is the current server time.                                           |
| limit         | integer    | Returns the maximum number of logs, range 1-1000, default 100.                                                             |
| tool_id       | string     | Optional. Only query the logs of the specified tool; when omitted, the logs of all tools under the connector are returned. |
| include_stats | boolean    | Whether to return aggregate statistics such as success rate, delay percentile, and count.                                  |
| summary_only  | boolean    | Whether to return only failure mode aggregation summary.                                                                   |
| top_n         | integer    | The number of failure modes returned when `summary_only=true`, range 1-50, default 10.                                     |

Return example:

```json
{
  "code": 0,
  "data": {
    "data": []
  },
  "message": "success"
}
```

Outgoing parameter fields:

| Field name                | Field type    | Field meaning                                                                                                                                                   |
| ------------------------- | ------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| data                      | array<object> | Log details or failure mode summary.                                                                                                                            |
| event_time                | string        | The time when the error event occurred, ISO 8601 UTC.                                                                                                           |
| failure_code_name         | string        | Human-readable name of the failure code.                                                                                                                        |
| error_message             | string        | The error message of the failed operation.                                                                                                                      |
| tool_name                 | string        | The name of the tool to use when an error occurs.                                                                                                               |
| occurrences               | integer       | Number of occurrences of the failure mode.                                                                                                                      |
| last_seen                 | string        | Last occurrence time.                                                                                                                                           |
| stats                     | object        | Query window aggregate statistics.                                                                                                                              |
| stats.start_count         | integer       | The total number of tool execution starts.                                                                                                                      |
| stats.success_count       | integer       | Number of successful tool executions.                                                                                                                           |
| stats.exception_count     | integer       | Number of failed tool executions.                                                                                                                               |
| stats.success_rate        | number        | Proportion of successful executions.                                                                                                                            |
| stats.avg_latency_s       | number        | Average execution latency, in seconds.                                                                                                                          |
| stats.p95_latency_s       | number        | P95 latency, in seconds.                                                                                                                                        |
| stats.p99_latency_s       | number        | P99 latency, in seconds.                                                                                                                                        |
| stats.time_window_seconds | integer       | The number of seconds of the time window actually covered by statistics; it may be less than the request time range when the latest log has not been processed. |

## 4. Connector tool

### 4.1 Get the agent connector tool

| Item                  | Content                             |
| --------------------- | ----------------------------------- |
| Interface Description | Get the Agent Connector Tool        |
| API interface         | `POST /api/wa/ai/listConnectorTool` |

Request example:

```json
{
  "appkey": "xxx",
  "messaging_product": "whatsapp",
  "business_phone": "xxx",
  "connector_id": "pfbid0HQVUhPEGXu2CUdHbY4E62c3dFEeBx6mtDW8BnKhA8Gec4N3VvXkEKS8FTk6zZJD7uLDr2UQn7dxB98LM4K5HDSSfFLFJUxCybmggl"
}
```

Return example:

```json
{
  "code": 0,
  "data": [
    {
      "name": "create_faq",
      "description": "Use this tool to create FAQ entries for a WhatsApp AI agent in NXCLOUD. It requires a customer question and answer, then creates the FAQ under the specified WhatsApp Business phone number.",
      "id": "pfbid05yYov8xH6BBfMwraHGDbnUnA1oE3adLkDbvD3n1X2uCRGoHZyoatm6pXLFbaEeEGaBr9QUEqYRP7RaoMb8F6Fc3hkA29jQnojyjHl",
      "request_definition": {
        "query_parameters": {
          "source": {
            "description": "Request source.",
            "binding": {
              "kind": "default",
              "value": "whatsapp-ai"
            },
            "type": "string",
            "required": false
          }
        },
        "path": "/api/wa/ai/createFaq",
        "headers": {
          "X-Identity-Hash": {
            "description": "WhatsApp identity hash used to authorize the request.",
            "binding": {
              "macro": "WHATSAPP_IDENTITY_HASH",
              "kind": "macro"
            },
            "type": "string",
            "required": true
          }
        },
        "method": "POST",
        "path_parameters": {},
        "body": {
          "content_type": "application/json",
          "params": {
            "answer": {
              "description": "FAQ answer that should be returned to customers.",
              "type": "string"
            },
            "question": {
              "description": "FAQ question from the customer.",
              "type": "string"
            },
            "status": {
              "description": "Current WhatsApp AI agent status ID.",
              "binding": {
                "macro": "WHATSAPP_CURRENT_STATUS_ID",
                "kind": "macro"
              },
              "type": "string"
            }
          },
          "required": ["question", "answer"]
        }
      },
      "user_auth_required": true
    }
  ],
  "message": "success"
}
```

Tool fields:

| Field name                                    | Field type            | Field meaning                                                                                                                                                                                                                 |
| --------------------------------------------- | --------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| tool_id                                       | string                | Tool ID used when requesting details, updates, deletes, and runtimes.                                                                                                                                                         |
| id                                            | string                | Tool unique ID.                                                                                                                                                                                                               |
| name                                          | string                | Stable tool/action key, visible to the agent. Use names that clearly express the action.                                                                                                                                      |
| description                                   | string                | Description of tool usage, describing what the tool does, when to use it, what inputs are required, and what results are returned; the agent determines when to call the tool based on this description.                      |
| request_definition                            | object                | External request definition.                                                                                                                                                                                                  |
| request_definition.method                     | string                | External request HTTP method, optional `GET`, `POST`, `PUT`, `DELETE`, `PATCH`.                                                                                                                                               |
| request_definition.path                       | string                | External request path template, can contain `{placeholder}`.                                                                                                                                                                  |
| request_definition.path_parameters            | object                | path parameter schema, the field name must match the placeholder in `path`; it can be omitted if there is no path parameter.                                                                                                  |
| request_definition.query_parameters           | object                | query parameter schema, key is the query parameter name of the external request.                                                                                                                                              |
| request_definition.headers                    | object                | header parameter schema, key is the header name of the external request.                                                                                                                                                      |
| request_definition.body                       | object                | body parameter schema; if there is no body, it can be omitted or set to `null`.                                                                                                                                               |
| request_definition.body.content_type          | string                | Request body content type; currently only `application/json` is supported.                                                                                                                                                    |
| request_definition.body.params                | object                | Top-level JSON body field definition, key is the external request body field name.                                                                                                                                            |
| request_definition.body.required              | array<string>         | Required top-level body field list, the value must exist in `params`.                                                                                                                                                         |
| request*definition.*.\_.type                  | string                | Parameter node type. path/query/header supports `string`, `integer`, `number`, `boolean`; the body node additionally supports `object` and `array`.                                                                           |
| request*definition.*.\_.description           | string                | A human-readable description of the parameter or field. The agent is used to understand what values ​​should be extracted from the conversation and passed to the API, and is recommended for each node.                      |
| request*definition.*.\_.required              | boolean/array<string> | The path/query/header parameter node contains a Boolean value, indicating whether it is required; the body object node contains a string array, indicating the required sub-attributes of the object.                         |
| request*definition.*.\_.binding               | object                | Meta Business Agent managed field binding; omitting means that the AI/runtime takes the value from the tool input parameter according to the field path. This field cannot be configured for `object` and `array` type nodes. |
| request*definition.*.\_.binding.kind          | string                | Binding source mode, optional `default`, `macro`.                                                                                                                                                                             |
| request*definition.*.\_.binding.value         | string                | Required literal value when `kind=default`; must be passed in as a string, and will be converted to the type declared by the node at runtime.                                                                                 |
| request*definition.*.\_.binding.macro         | string                | Required macro ID when `kind=macro`, optional `WHATSAPP_PHONE_NUMBER`, `WHATSAPP_IDENTITY_HASH`, `WHATSAPP_CURRENT_STATUS_ID`.                                                                                                |
| request_definition.body.params.\*.properties  | object                | body `object` node's subfield definition; key is the external body field name, and value is the BodyNode definition.                                                                                                          |
| request_definition.body.params.\*.items       | object/string         | The element schema of the body `array` node, only provided when `type=array`.                                                                                                                                                 |
| user_auth_required                            | boolean               | Whether to require Meta Business Agent to inject saved user authorizations at runtime.                                                                                                                                        |
| user_auth_action_config                       | object                | User authorization action tool configuration, a tool used to log in or refresh user authorization tokens.                                                                                                                     |
| user_auth_action_config.user_action_tool_type | string                | User authorization action type, optional `auth`, `refresh`; `auth` means initial authorization, `refresh` means using refresh token to refresh authorization.                                                                 |
| user_auth_action_config.user_auth_token_path  | string                | The dot-path to extract the access token from the login/refresh tool response.                                                                                                                                                |
| user_auth_action_config.refresh_token_path    | string                | Optional. Extract the refresh token's dot-path from the login/refresh tool response.                                                                                                                                          |
| user_auth_action_config.expires_at_path       | string                | Optional. Extract the dot-path of the token expiration time from the login/refresh tool response.                                                                                                                             |
| user_auth_action_config.expires_at_type       | string                | Optional. The way to interpret the `expires_at_path` value, optional `absolute`, `relative_seconds`.                                                                                                                          |

### 4.2 Create Agent Connector Tool

| Item                  | Content                               |
| --------------------- | ------------------------------------- |
| Interface Description | Create Agent Connector Tool           |
| API interface         | `POST /api/wa/ai/createConnectorTool` |

Request example:

```json
{
  "appkey": "xxx",
  "messaging_product": "whatsapp",
  "business_phone": "xxx",
  "connector_id": "45345454",
  "name": "create_faq",
  "description": "Use this tool to create FAQ entries for a WhatsApp AI agent in NXCLOUD. It requires a customer question and answer, then creates the FAQ under the specified WhatsApp Business phone number.",
  "request_definition": {
    "method": "POST",
    "path": "/api/wa/ai/createFaq",
    "path_parameters": {},
    "query_parameters": {
      "source": {
        "type": "string",
        "description": "Request source.",
        "required": false,
        "binding": {
          "kind": "default",
          "value": "whatsapp-ai"
        }
      }
    },
    "headers": {
      "X-Identity-Hash": {
        "type": "string",
        "description": "WhatsApp identity hash used to authorize the request.",
        "required": true,
        "binding": {
          "kind": "macro",
          "macro": "WHATSAPP_IDENTITY_HASH"
        }
      }
    },
    "body": {
      "content_type": "application/json",
      "params": {
        "question": {
          "type": "string",
          "description": "FAQ question from the customer."
        },
        "answer": {
          "type": "string",
          "description": "FAQ answer that should be returned to customers."
        },
        "status": {
          "type": "string",
          "description": "Current WhatsApp AI agent status ID.",
          "binding": {
            "kind": "macro",
            "macro": "WHATSAPP_CURRENT_STATUS_ID"
          }
        }
      },
      "required": ["question", "answer"]
    }
  },
  "user_auth_required": true
}
```

Input parameter fields: public request field, `connector_id` + tool field, the meaning of the fields is the same as "tool field".

Return example:

```json
{
  "code": 0,
  "data": {
    "detail": "45345454",
    "title": "Invalid PFBID provided in the request",
    "status": 400.0
  },
  "message": "success"
}
```

Supplementary mock return example (by LLM structure):

```json
{
  "code": 0,
  "data": {
    "id": "tool_mock_001",
    "name": "create_faq",
    "description": "Use this tool to create FAQ entries for a WhatsApp AI agent in NXCLOUD.",
    "request_definition": {
      "method": "POST",
      "path": "/api/wa/ai/createFaq",
      "path_parameters": {},
      "query_parameters": {
        "source": {
          "type": "string",
          "description": "Request source.",
          "required": false,
          "binding": {
            "kind": "default",
            "value": "whatsapp-ai"
          }
        }
      },
      "headers": {
        "X-Identity-Hash": {
          "type": "string",
          "description": "WhatsApp identity hash used to authorize the request.",
          "required": true,
          "binding": {
            "kind": "macro",
            "macro": "WHATSAPP_IDENTITY_HASH"
          }
        }
      },
      "body": {
        "content_type": "application/json",
        "params": {
          "question": {
            "type": "string",
            "description": "FAQ question from the customer."
          },
          "answer": {
            "type": "string",
            "description": "FAQ answer that should be returned to customers."
          }
        },
        "required": ["question", "answer"]
      }
    },
    "user_auth_required": true,
    "user_auth_action_config": null
  },
  "message": "success"
}
```

### 4.3 Get the details of the agent connector tool

| Item                  | Content                            |
| --------------------- | ---------------------------------- |
| Interface Description | Get Agent Connector Tool Details   |
| API interface         | `POST /api/wa/ai/getConnectorTool` |

Request example:

```json
{
  "appkey": "xxx",
  "messaging_product": "whatsapp",
  "business_phone": "xxx",
  "connector_id": "pfbid0HQVUhPEGXu2CUdHbY4E62c3dFEeBx6mtDW8BnKhA8Gec4N3VvXkEKS8FTk6zZJD7uLDr2UQn7dxB98LM4K5HDSSfFLFJUxCybmggl",
  "tool_id": "pfbid05yYov8xH6BBfMwraHGDbnUnA1oE3adLkDbvD3n1X2uCRGoHZyoatm6pXLFbaEeEGaBr9QUEqYRP7RaoMb8F6Fc3hkA29jQnojyjHl"
}
```

Return example:

```json
{
  "code": 0,
  "data": {
    "name": "create_faq",
    "description": "Use this tool to create FAQ entries for a WhatsApp AI agent in NXCLOUD. It requires a customer question and answer, then creates the FAQ under the specified WhatsApp Business phone number.",
    "id": "pfbid05yYov8xH6BBfMwraHGDbnUnA1oE3adLkDbvD3n1X2uCRGoHZyoatm6pXLFbaEeEGaBr9QUEqYRP7RaoMb8F6Fc3hkA29jQnojyjHl",
    "request_definition": {
      "query_parameters": {
        "source": {
          "description": "Request source.",
          "binding": {
            "kind": "default",
            "value": "whatsapp-ai"
          },
          "type": "string",
          "required": false
        }
      },
      "path": "/api/wa/ai/createFaq",
      "headers": {
        "X-Identity-Hash": {
          "description": "WhatsApp identity hash used to authorize the request.",
          "binding": {
            "macro": "WHATSAPP_IDENTITY_HASH",
            "kind": "macro"
          },
          "type": "string",
          "required": true
        }
      },
      "method": "POST",
      "path_parameters": {},
      "body": {
        "content_type": "application/json",
        "params": {
          "answer": {
            "description": "FAQ answer that should be returned to customers.",
            "type": "string"
          },
          "question": {
            "description": "FAQ question from the customer.",
            "type": "string"
          },
          "status": {
            "description": "Current WhatsApp AI agent status ID.",
            "binding": {
              "macro": "WHATSAPP_CURRENT_STATUS_ID",
              "kind": "macro"
            },
            "type": "string"
          }
        },
        "required": ["question", "answer"]
      }
    },
    "user_auth_required": true
  },
  "message": "success"
}
```

### 4.4 Update agent connector tool details

| Item                  | Content                               |
| --------------------- | ------------------------------------- |
| Interface description | Update agent connector tool details   |
| API interface         | `POST /api/wa/ai/updateConnectorTool` |

Request example:

```json
{
  "appkey": "xxx",
  "messaging_product": "whatsapp",
  "business_phone": "xxx",
  "connector_id": "45345454",
  "tool_id": "45345454",
  "name": "create_faq",
  "description": "Use this tool to create FAQ entries for a WhatsApp AI agent in NXCLOUD. It requires a customer question and answer, then creates the FAQ under the specified WhatsApp Business phone number.",
  "request_definition": {
    "method": "POST",
    "path": "/api/wa/ai/createFaq",
    "path_parameters": {},
    "query_parameters": {
      "source": {
        "type": "string",
        "description": "Request source.",
        "required": false,
        "binding": {
          "kind": "default",
          "value": "whatsapp-ai"
        }
      }
    },
    "headers": {
      "X-Identity-Hash": {
        "type": "string",
        "description": "WhatsApp identity hash used to authorize the request.",
        "required": true,
        "binding": {
          "kind": "macro",
          "macro": "WHATSAPP_IDENTITY_HASH"
        }
      }
    },
    "body": {
      "content_type": "application/json",
      "params": {
        "question": {
          "type": "string",
          "description": "FAQ question from the customer."
        },
        "answer": {
          "type": "string",
          "description": "FAQ answer that should be returned to customers."
        },
        "status": {
          "type": "string",
          "description": "Current WhatsApp AI agent status ID.",
          "binding": {
            "kind": "macro",
            "macro": "WHATSAPP_CURRENT_STATUS_ID"
          }
        }
      },
      "required": ["question", "answer"]
    }
  },
  "user_auth_required": true
}
```

Input parameter fields: public request fields, `connector_id`, `tool_id` + new tool fields. The field meaning is the same as "Create Agent Connector Tool".

Return example:

```json
{
  "code": 0,
  "data": {
    "detail": "45345454",
    "title": "Invalid PFBID provided in the request",
    "status": 400.0
  },
  "message": "success"
}
```

Supplementary mock return example (by LLM structure):

```json
{
  "code": 0,
  "data": {
    "id": "tool_mock_001",
    "name": "create_faq",
    "description": "Use this tool to create FAQ entries for a WhatsApp AI agent in NXCLOUD.",
    "request_definition": {
      "method": "POST",
      "path": "/api/wa/ai/createFaq",
      "path_parameters": {},
      "query_parameters": {
        "source": {
          "type": "string",
          "description": "Request source.",
          "required": false,
          "binding": {
            "kind": "default",
            "value": "whatsapp-ai"
          }
        }
      },
      "headers": {
        "X-Identity-Hash": {
          "type": "string",
          "description": "WhatsApp identity hash used to authorize the request.",
          "required": true,
          "binding": {
            "kind": "macro",
            "macro": "WHATSAPP_IDENTITY_HASH"
          }
        }
      },
      "body": {
        "content_type": "application/json",
        "params": {
          "question": {
            "type": "string",
            "description": "FAQ question from the customer."
          },
          "answer": {
            "type": "string",
            "description": "FAQ answer that should be returned to customers."
          }
        },
        "required": ["question", "answer"]
      }
    },
    "user_auth_required": true,
    "user_auth_action_config": null
  },
  "message": "success"
}
```

### 4.5 Delete Agent Connector Tool Details

| Item                  | Content                               |
| --------------------- | ------------------------------------- |
| Interface Description | Delete Agent Connector Tool Details   |
| API interface         | `POST /api/wa/ai/deleteConnectorTool` |

Request example:

```json
{
  "appkey": "xxx",
  "messaging_product": "whatsapp",
  "business_phone": "xxx",
  "connector_id": "45345454",
  "tool_id": "45345454"
}
```

Return example:

```json
{
  "code": 0,
  "data": {
    "detail": "45345454",
    "title": "Invalid PFBID provided in the request",
    "status": 400.0
  },
  "message": "success"
}
```

Supplementary mock return example (by LLM structure):

```json
{
  "code": 0,
  "data": null,
  "message": "success"
}
```

### 4.6 Run the Agent Connector Tool

| Item                  | Content                            |
| --------------------- | ---------------------------------- |
| Interface Description | Run the Agent Connector Tool       |
| API interface         | `POST /api/wa/ai/runConnectorTool` |

Request example:

```json
{
  "appkey": "xxx",
  "messaging_product": "whatsapp",
  "business_phone": "xxx",
  "connector_id": "pfbid0HQVUhPEGXu2CUdHbY4E62c3dFEeBx6mtDW8BnKhA8Gec4N3VvXkEKS8FTk6zZJD7uLDr2UQn7dxB98LM4K5HDSSfFLFJUxCybmggl",
  "tool_id": "pfbid05yYov8xH6BBfMwraHGDbnUnA1oE3adLkDbvD3n1X2uCRGoHZyoatm6pXLFbaEeEGaBr9QUEqYRP7RaoMb8F6Fc3hkA29jQnojyjHl",
  "input": "what is your product list?"
}
```

Field description:

| Field name | Field type | Field meaning                                                                               |
| ---------- | ---------- | ------------------------------------------------------------------------------------------- |
| input      | string     | JSON encoded tool input parameter payload; if not provided, it defaults to an empty object. |

Return example:

```json
{
  "code": -1,
  "data": null,
  "message": "Invalid request: Tool is not yet provisioned in Membrane (action_id is pending)"
}
```

Supplementary mock return example (by LLM structure):

```json
{
  "code": 0,
  "data": {
    "output": "{\"status\":\"success\",\"answer\":\"Product list returned successfully.\"}",
    "status": "success"
  },
  "message": "success"
}
```

Outgoing parameter fields:

| Field name | Field type | Field meaning                                        |
| ---------- | ---------- | ---------------------------------------------------- |
| output     | string     | JSON encoded tool execution response.                |
| status     | string     | Tool execution status, such as `success` or `error`. |
