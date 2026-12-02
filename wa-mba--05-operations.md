# 05 Operation

This document describes the open API for the operational phases of Meta Business Agent, including evaluation, event triggering, test messages, thread control, agent budgeting, and agent deletion. The caller can use these interfaces to verify the effect of the agent, trigger business scenario actions, control the session takeover relationship between the agent and the business system, and configure resource budgets or offline agents that are no longer used.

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
| eval_case_ids     | string     | Comma-separated list of evaluation case IDs; used by the run evaluation interface.                                                   |
| job_id            | string     | Evaluation task ID; used to query the evaluation running record interface.                                                           |
| eval_ids          | string     | Comma-separated list of evaluation IDs; used by the interface to query evaluation details.                                           |
| summary_ids       | string     | Comma-separated list of summary IDs; used by the query evaluation summary interface.                                                 |
| agent_event_id    | string     | Agent event ID; used for querying event details interface.                                                                           |
| budget_id         | string     | Budget stable ID; used when updating an existing budget.                                                                             |

## 1. Agent evaluation

### 1.1 Obtain agent evaluation use cases

| Item                  | Content                        |
| --------------------- | ------------------------------ |
| Interface Description | Get agent evaluation use cases |
| API interface         | `POST /api/wa/ai/listEvalCase` |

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
  "data": {
    "eval_cases": []
  },
  "message": "success"
}
```

Evaluation use case fields:

| Field name       | Field type    | Field meaning                                                     |
| ---------------- | ------------- | ----------------------------------------------------------------- |
| eval_cases       | array<object> | Array of evaluation case configurations.                          |
| id               | string        | Evaluation case ID.                                               |
| scenario         | string        | A description of the tasks and constraints of the user simulator. |
| categories       | array<string> | Test scenario classification.                                     |
| max_turns        | integer       | The maximum number of rounds allowed for session simulation.      |
| success_criteria | array<string> | The success criteria that the agent needs to meet.                |

### 1.2 Run agent evaluation

| Item                  | Content                   |
| --------------------- | ------------------------- |
| Interface Description | Run Agent Evaluation      |
| API interface         | `POST /api/wa/ai/runEval` |

Request example:

```json
{
  "appkey": "xxx",
  "messaging_product": "whatsapp",
  "business_phone": "xxx",
  "eval_case_ids": "eval_case_001,eval_case_002"
}
```

Input parameter fields:

| Field name        | Field type | Field meaning                                      |
| ----------------- | ---------- | -------------------------------------------------- |
| appkey            | String     | Client WhatsApp application ID.                    |
| messaging_product | String     | Messaging product type, fixedly passed `whatsapp`. |
| business_phone    | String     | Merchant WhatsApp number, country code required.   |
| eval_case_ids     | string     | Comma-separated list of evaluation case IDs.       |

Return example:

```json
{
  "code": 0,
  "data": {
    "job_id": "pfbid0EvalJobMock001",
    "status": "QUEUED"
  },
  "message": "success"
}
```

Outgoing parameter fields:

| Field name | Field type | Field meaning                          |
| ---------- | ---------- | -------------------------------------- |
| job_id     | string     | ID of the assessment task created.     |
| status     | string     | Initial task status, usually `QUEUED`. |

### 1.3 Obtain the agent evaluation running record

| Item                  | Content                                    |
| --------------------- | ------------------------------------------ |
| Interface Description | Obtaining agent evaluation running records |
| API interface         | `POST /api/wa/ai/getEvalRun`               |

Request example:

```json
{
  "appkey": "xxx",
  "messaging_product": "whatsapp",
  "business_phone": "xxx",
  "job_id": "pfbid0EvalJobMock001"
}
```

Input parameter fields:

| Field name        | Field type | Field meaning                                      |
| ----------------- | ---------- | -------------------------------------------------- |
| appkey            | String     | Client WhatsApp application ID.                    |
| messaging_product | String     | Messaging product type, fixedly passed `whatsapp`. |
| business_phone    | String     | Merchant WhatsApp number, country code required.   |
| job_id            | string     | The evaluation task ID returned by `runEval`.      |

Return example:

```json
{
  "code": 0,
  "data": {
    "status": "RUNNING",
    "progress": {
      "completed": 1,
      "total": 2,
      "current_stage": "evaluation"
    }
  },
  "message": "success"
}
```

Outgoing parameter fields:

| Field name                    | Field type    | Field meaning                                                                      |
| ----------------------------- | ------------- | ---------------------------------------------------------------------------------- |
| status                        | string        | Task status, optional `QUEUED`, `RUNNING`, `COMPLETED`, `FAILED`.                  |
| progress                      | object        | Progress information during task running.                                          |
| progress.completed            | integer       | The number of completed evaluation cases.                                          |
| progress.total                | integer       | Total number of evaluation cases.                                                  |
| progress.current_stage        | string        | The current stage, such as `simulation`, `evaluation`, `insights`, `done`.         |
| result                        | object        | The complete evaluation result returned when `status=COMPLETED`.                   |
| result.summary_id             | string        | Assessment summary report ID.                                                      |
| result.avg_conversation_score | number        | Session-level average score.                                                       |
| result.avg_turn_score         | number        | Round-level average score, where turn refers to a set of user-agent message pairs. |
| result.summary                | string        | A natural language summary of the agent's performance.                             |
| result.highlights             | string        | JSON string, array of highlight objects.                                           |
| result.top_failure_categories | string        | JSON string, failure categories and recommended actions.                           |
| result.eval_ids_by_score      | string        | JSON string, evaluation ID grouped by score.                                       |
| result.creation_time          | integer       | insight report creation timestamp.                                                 |
| result.update_time            | integer       | insight report last update timestamp.                                              |
| error                         | object        | Error details returned when `status=FAILED`.                                       |
| error.code                    | string        | Error code on failure.                                                             |
| error.message                 | string        | Error message on failure.                                                          |
| error.failed_case_ids         | array<string> | Failed case IDs.                                                                   |

### 1.4 Get agent evaluation details

| Item                  | Content                         |
| --------------------- | ------------------------------- |
| Interface Description | Get agent evaluation details    |
| API interface         | `POST /api/wa/ai/getEvalDetail` |

Request example:

```json
{
  "appkey": "xxx",
  "messaging_product": "whatsapp",
  "business_phone": "xxx",
  "eval_ids": "eval_mock_001,eval_mock_002"
}
```

Input parameter fields:

| Field name        | Field type | Field meaning                                      |
| ----------------- | ---------- | -------------------------------------------------- |
| appkey            | String     | Client WhatsApp application ID.                    |
| messaging_product | String     | Messaging product type, fixedly passed `whatsapp`. |
| business_phone    | String     | Merchant WhatsApp number, country code required.   |
| eval_ids          | string     | Comma-separated list of evaluation IDs.            |

Return example:

```json
{
  "code": 0,
  "data": {
    "detail": "Evaluation job not found: 34343",
    "title": "Job Not Found",
    "status": 404.0
  },
  "message": "success"
}
```

Supplementary mock return example (by LLM structure):

```json
{
  "code": 0,
  "data": {
    "evaluations": [
      {
        "id": "eval_mock_001",
        "score": 5,
        "per_turn_labels": "[5,4]",
        "reasons": "[{\"category\":\"accuracy\",\"score\":5,\"description\":\"The agent answered accurately.\"}]",
        "custom_success_criteria": "[\"Explain refund policy clearly\"]",
        "eval_case_id": "eval_case_mock_001",
        "transcript": "{\"transcript_turns\":[]}",
        "creation_time": 1715760000,
        "update_time": 1715760300
      }
    ]
  },
  "message": "success"
}
```

Outgoing parameter fields:

| Field name              | Field type    | Field meaning                                                                       |
| ----------------------- | ------------- | ----------------------------------------------------------------------------------- |
| evaluations             | array<object> | List of evaluation results.                                                         |
| id                      | string        | evaluation ID.                                                                      |
| score                   | integer       | The overall score given by the evaluation model.                                    |
| per_turn_labels         | string        | JSON string, array of labels for each round.                                        |
| reasons                 | string        | JSON string, including classification, score, description, and recommended actions. |
| custom_success_criteria | string        | JSON string, customer-defined success criteria.                                     |
| eval_case_id            | string        | The evaluation case ID that defines the scenario and success criteria.              |
| transcript              | string        | JSON string, including system prompt words and conversation turns.                  |
| creation_time           | integer       | Creation timestamp.                                                                 |
| update_time             | integer       | Update timestamp.                                                                   |

### 1.5 Get the agent evaluation summary

| Item                  | Content                          |
| --------------------- | -------------------------------- |
| Interface description | Get the agent evaluation summary |
| API interface         | `POST /api/wa/ai/getEvalSummary` |

Request example:

```json
{
  "appkey": "xxx",
  "messaging_product": "whatsapp",
  "business_phone": "xxx",
  "summary_ids": "summary_mock_001,summary_mock_002"
}
```

Input parameter fields:

| Field name        | Field type | Field meaning                                      |
| ----------------- | ---------- | -------------------------------------------------- |
| appkey            | String     | Client WhatsApp application ID.                    |
| messaging_product | String     | Messaging product type, fixedly passed `whatsapp`. |
| business_phone    | String     | Merchant WhatsApp number, country code required.   |
| summary_ids       | string     | Comma-separated list of summary IDs.               |

Return example:

```json
{
  "code": 0,
  "data": {
    "detail": "Eval case not found: 324343",
    "title": "Not found",
    "status": 404.0
  },
  "message": "success"
}
```

Supplementary mock return example (by LLM structure):

```json
{
  "code": 0,
  "data": {
    "insights": [
      {
        "id": "summary_mock_001",
        "avg_conversation_score": 4.5,
        "avg_turn_score": 4.2,
        "summary": "The agent handled the evaluated conversations well.",
        "highlights": "[]",
        "top_failure_categories": "[]",
        "eval_ids_by_score": "{}",
        "creation_time": 1715760000,
        "update_time": 1715760300
      }
    ]
  },
  "message": "success"
}
```

Outgoing parameter fields:

| Field name             | Field type    | Field meaning                                            |
| ---------------------- | ------------- | -------------------------------------------------------- |
| insights               | array<object> | array of insight report objects.                         |
| id                     | string        | insight report unique ID.                                |
| avg_conversation_score | number        | The average score of the session being evaluated.        |
| avg_turn_score         | number        | The average score of the round being evaluated.          |
| summary                | string        | Summary of the overall performance of the agent.         |
| highlights             | string        | JSON string, array of highlight objects.                 |
| top_failure_categories | string        | JSON string, failure categories and recommended actions. |
| eval_ids_by_score      | string        | JSON string, evaluation ID grouped by score.             |
| creation_time          | integer       | Creation timestamp.                                      |
| update_time            | integer       | Update timestamp.                                        |

## 2. Customer service incident

### 2.1 Send agent events

| Item                  | Content                     |
| --------------------- | --------------------------- |
| Interface Description | Sending Agent Events        |
| API interface         | `POST /api/wa/ai/sendEvent` |

Request example:

```json
{
  "appkey": "xxx",
  "messaging_product": "whatsapp",
  "business_phone": "xxx",
  "to": "+15551234567",
  "event": {
    "type": "document_verified",
    "description": "User's identity document has been verified.",
    "payload": "{\"document_id\":\"doc_123\",\"verified\":true}"
  }
}
```

Input parameter fields:

| Field name        | Field type | Field meaning                                                                                                         |
| ----------------- | ---------- | --------------------------------------------------------------------------------------------------------------------- |
| appkey            | String     | Client WhatsApp application ID.                                                                                       |
| messaging_product | String     | Messaging product type, fixedly passed `whatsapp`.                                                                    |
| business_phone    | String     | Merchant WhatsApp number, country code required.                                                                      |
| to                | string     | Consumer mobile phone number, E.164 format.                                                                           |
| event             | object     | Event-specific field object.                                                                                          |
| event.type        | string     | Required. Partner's custom event identifier, such as `document_verified`, `payment_received`, maximum 256 characters. |
| event.description | string     | Required. Human-readable event description, maximum 1024 characters.                                                  |
| event.payload     | string     | Required. Opaque JSON string passed to the agent, maximum 4096 characters.                                            |

Return example:

```json
{
  "code": -1,
  "data": null,
  "message": "JSON Schema Validation Error: Your request has violated JSON schema constraint 'required' for the JSON field 'to', please check the JSON schema for the JSON field 'to' and make sure your request is valid for required : 'to', Your request has violated JSON schema constraint 'required' for the JSON field 'event', please check the JSON schema for the JSON field 'event' and make sure your request is valid for required : 'event'"
}
```

Supplementary mock return example (by LLM structure):

```json
{
  "code": 0,
  "data": {
    "status": "accepted",
    "agent_event_id": "agent_event_mock_001"
  },
  "message": "success"
}
```

Outgoing parameter fields:

| Field name     | Field type | Field meaning                                               |
| -------------- | ---------- | ----------------------------------------------------------- |
| status         | string     | Returns `accepted` when the event is successfully enqueued. |
| agent_event_id | string     | Logged agent event ID.                                      |

### 2.2 Get agent event details

| Item                  | Content                    |
| --------------------- | -------------------------- |
| Interface Description | Get agent event details    |
| API interface         | `POST /api/wa/ai/getEvent` |

Request example:

```json
{
  "appkey": "xxx",
  "messaging_product": "whatsapp",
  "business_phone": "xxx",
  "agent_event_id": "534534"
}
```

Input parameter fields:

| Field name        | Field type | Field meaning                                      |
| ----------------- | ---------- | -------------------------------------------------- |
| appkey            | String     | Client WhatsApp application ID.                    |
| messaging_product | String     | Messaging product type, fixedly passed `whatsapp`. |
| business_phone    | String     | Merchant WhatsApp number, country code required.   |
| agent_event_id    | string     | The agent event ID returned by `sendEvent`.        |

Return example:

```json
{
  "code": 0,
  "data": {
    "detail": "Path '/810618002137811/agent_event/534534' was not found",
    "title": "Not Found",
    "status": 404.0
  },
  "message": "success"
}
```

Supplementary mock return example (by LLM structure):

```json
{
  "code": 0,
  "data": {
    "status": "success",
    "event_type": "document_verified",
    "error_message": null,
    "skipped_reason": null,
    "created_at": "2026-05-13T21:46:58Z",
    "updated_at": "2026-05-13T21:47:10Z"
  },
  "message": "success"
}
```

Outgoing parameter fields:

| Field name     | Field type | Field meaning                                                                                               |
| -------------- | ---------- | ----------------------------------------------------------------------------------------------------------- |
| status         | string     | Event processing status, optional `request_received`, `processing`, `sent`, `failed`, `skipped`, `success`. |
| event_type     | string     | The partner event ID provided when submitting the event.                                                    |
| error_message  | string     | Summary message on failure.                                                                                 |
| skipped_reason | string     | Summary of the reason when it was skipped.                                                                  |
| created_at     | string     | Event reception time, ISO 8601.                                                                             |
| updated_at     | string     | The last update time of the event status, ISO 8601.                                                         |

## 3. Customer Service Test

| Item                  | Content                |
| --------------------- | ---------------------- |
| Interface Description | Customer Service Test  |
| API interface         | `POST /api/wa/ai/test` |

Request example:

```json
{
  "appkey": "xxx",
  "messaging_product": "whatsapp",
  "business_phone": "xxx",
  "user_msg": "what is your product list?"
}
```

Input parameter fields:

| Field name        | Field type | Field meaning                                                                                                  |
| ----------------- | ---------- | -------------------------------------------------------------------------------------------------------------- |
| appkey            | String     | Client WhatsApp application ID.                                                                                |
| messaging_product | String     | Messaging product type, fixedly passed `whatsapp`.                                                             |
| business_phone    | String     | Merchant WhatsApp number, country code required.                                                               |
| user_msg          | string     | The text of the test message sent to the AI Agent.                                                             |
| conversation_id   | string     | Optional. Multi-round test session ID; pass the value from the previous response to continue the same session. |

Return example:

```json
{
  "code": 0,
  "data": {
    "handoff_reason": "null",
    "no_response_reason": "null",
    "product_variant_ids": [],
    "agent_response": "Hello! I would be happy to tell you more about our products. NXCLOUD provides global cloud communication services, including:\n\n* *WhatsApp Business API*: Engage customers with two-way messaging and automation.\n* *Global SMS*: Reliable delivery for notifications and marketing.\n* *Voice Services*: High-quality voice solutions for global connectivity.\n* *Verification Services*: Secure OTP and authentication solutions.\n\nYou can find more details on our website at https://www.nxcloud.com/. Would you like more information on any of these specific services?\n",
    "conversation_id": "pfbid02Cc76AWSK1h1cRKwtfRN9hxML7iiZD99vKCZswXqmWQK6EtzuRPy7GTt9zii2QQp5l",
    "quick_replies": ["WhatsApp API", "Global SMS", "Voice Services"],
    "estimated_token_usage": 17775.0,
    "message_id": "pfbid02Cc76AWSK1h1cRKwtfRN9hxML7iiZD99vKCZswXqmWQK6EtzuRPy7GTt9zii2QQp5l_1785233042004",
    "timestamp": 1785233042.0
  },
  "message": "success"
}
```

Outgoing parameter fields:

| Field name            | Field type    | Field meaning                                                                             |
| --------------------- | ------------- | ----------------------------------------------------------------------------------------- |
| message_id            | string        | The unique ID of this message exchange.                                                   |
| agent_response        | string        | AI Agent reply text.                                                                      |
| conversation_id       | string        | Test session ID, which will be used for subsequent rounds of testing.                     |
| timestamp             | integer       | Reply generation timestamp.                                                               |
| handoff_reason        | string        | Reason for handoff.                                                                       |
| no_response_reason    | string        | Reason why a reply was not generated, possible values include `ELIGIBILITY_CHECK_FAILED`. |
| quick_replies         | array<string> | Quick reply suggestions generated by AI Agent.                                            |
| product_variant_ids   | array<string> | The product variant IDs involved in the reply.                                            |
| estimated_token_usage | number        | Actual return extension field. Test dialogue to estimate token usage.                     |

## 4. Thread control

| Item                  | Content                         |
| --------------------- | ------------------------------- |
| Interface Description | Thread Control                  |
| API interface         | `POST /api/wa/ai/threadControl` |

Request example:

```json
{
  "appkey": "xxx",
  "messaging_product": "whatsapp",
  "business_phone": "xxx",
  "action": "release",
  "to": "5511932963374"
}
```

Input parameter fields:

| Field name               | Field type | Field meaning                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| ------------------------ | ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| appkey                   | String     | Client WhatsApp application ID.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| messaging_product        | String     | The messaging service requested, must be `whatsapp`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| business_phone           | String     | Merchant WhatsApp number, country code required.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| action                   | string     | Session control action. action enumeration, optional values ​​are "pass", "release", "take". Thread control operation to perform, release: Releases thread control, handing the session back to Meta Business Agent as the autoresponder; you must currently hold thread control. take: Obtain thread control from the current holder, and is limited to the configured escalation partner. pass: When control_pass.target_role is "ai_agent", the thread control is transferred to Meta Business Agent; when control_pass is omitted, it is transferred to the configured upgrade transfer object. You must currently hold thread control. |
| to                       | string     | The ID of the consumer whose session control needs to be transferred, which can be a mobile phone number or WhatsApp ID.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| recipient                | string     | The user ID of the consumer on the merchant side; currently accepted but not yet connected, it is recommended to provide `to` first.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| metadata                 | string     | Optional. Free text that is forwarded unchanged to the receiving application and appears in the `messaging_handovers` webhook.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| control_pass             | Object     | Optional configuration for pass operation. When omitted, pass will use the configured upgrade pass object.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| control_pass.target_role | String     | Value can be ai_agent. The role that receives thread control. "ai_agent" means selecting Meta Business Agent.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |

Return example:

```json
{
  "code": 0,
  "data": null,
  "message": "success"
}
```

Outgoing parameter fields:

| Field name        | Field type | Field meaning                                                    |
| ----------------- | ---------- | ---------------------------------------------------------------- |
| messaging_product | string     | The messaging service used in the response, fixed to `whatsapp`. |

## 5. Agent budget

Agent budget is used to limit Token or AI reply rounds within the rolling time window. Multiple budgets can be configured at the same time; any one that reaches the upper limit will take effect first. When the upper limit is reached, the Agent will complete the reply currently being processed, then stop replying to new messages and switch to manual according to the existing route; it will resume replying after the corresponding rolling window releases the quota. When no budget is configured, it means there is no limit.

### 5.1 Get the agent budget

| Item                  | Content                     |
| --------------------- | --------------------------- |
| Interface description | Get agent budget            |
| API interface         | `POST /api/wa/ai/getBudget` |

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
  "data": {
    "budgets": [
      {
        "budget_id": "budget_token_one_day",
        "unit_type": "token",
        "time_window": "one_day",
        "max_budget": 100000
      },
      {
        "budget_id": "budget_turn_seven_days",
        "unit_type": "ai_turn",
        "time_window": "seven_days",
        "max_budget": 500
      }
    ]
  },
  "message": "success"
}
```

When `budgets` is an empty array, it means there is no limit:

```json
{
  "code": 0,
  "data": {
    "budgets": []
  },
  "message": "success"
}
```

Outgoing parameter fields:

| Field name | Field type    | Field meaning                                                |
| ---------- | ------------- | ------------------------------------------------------------ |
| budgets    | array<object> | Agent's complete budget list; an empty array means no limit. |

### 5.2 Update agent budget

| Item                  | Content                        |
| --------------------- | ------------------------------ |
| Interface description | Update agent budget            |
| API interface         | `POST /api/wa/ai/updateBudget` |

This interface is a full replacement, not an incremental addition:

- `budgets` in the request is the complete budget list after saving.
- Existing budgets need to return the original `budget_id` for in-place updating or retaining the budget.
- The new budget does not pass `budget_id`, it is allocated by Meta.
- When deleting a single budget, submit the remaining budget after removing the item from the complete list.
- Passing in an empty array `"budgets": []` will clear all budgets and restore the Agent to unlimited limits.
- Historical budgets not included in this request will be deleted.

Example of new and updated hybrid requests:

```json
{
  "appkey": "xxx",
  "messaging_product": "whatsapp",
  "business_phone": "xxx",
  "budgets": [
    {
      "budget_id": "budget_token_one_day",
      "unit_type": "token",
      "time_window": "one_day",
      "max_budget": 120000
    },
    {
      "unit_type": "ai_turn",
      "time_window": "thirty_days",
      "max_budget": 2000
    }
  ]
}
```

Example of clearing all budget requests:

```json
{
  "appkey": "xxx",
  "messaging_product": "whatsapp",
  "business_phone": "xxx",
  "budgets": []
}
```

After the update is successful, the complete budget list finally saved by Meta is returned. The structure is consistent with "Get Agent Budget". The caller should overwrite the local list with `budgets` in the response to get the `budget_id` of the new budget.

Outgoing parameter fields:

| Field name | Field type    | Field meaning                                                                                        |
| ---------- | ------------- | ---------------------------------------------------------------------------------------------------- |
| budgets    | array<object> | The complete budget list finally saved by Meta, the structure is consistent with "Get Agent Budget". |

### 5.3 Budget field

| Field name            | Field type    | Required                                    | Field meaning                                                                                       |
| --------------------- | ------------- | ------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| budgets               | array<object> | Yes                                         | Agent's complete budget list; an empty array means no limit.                                        |
| budgets[].budget_id   | string        | When updating an existing budget, it is the | budget stable ID. New budgets are not sent, existing budgets must be sent back.                     |
| budgets[].unit_type   | string        | yes                                         | Unit of measurement: `token` or `ai_turn`.                                                          |
| budgets[].time_window | string        | Yes                                         | Rolling window: `one_day`, `seven_days`, `fourteen_days`, `thirty_days`.                            |
| budgets[].max_budget  | integer       | Yes                                         | The maximum usage within the corresponding window, must be an integer greater than or equal to `1`. |

Additional semantics:

- `token` budget statistics Token usage within the scope of Business Manager.
- `ai_turn` budget counts AI Agent reply turns per session.
- The same `unit_type + time_window` combination can only appear once, and repeated combinations will be rejected.
- The time window is a rolling window, does not reset to a fixed calendar day, and is calculated using the WhatsApp Business Account's time zone.

## 6. Delete the agent

Deleting the Agent will remove the Meta Business Agent configuration on the specified WhatsApp number. When the last Agent on the account is deleted, Meta will also disconnect the corresponding integration. This operation cannot be undone; if recovery is required, the Agent activation and configuration process must be performed again.

### 6.1 Delete agent

| Item                  | Content                       |
| --------------------- | ----------------------------- |
| Interface Description | Delete Agent                  |
| API interface         | `POST /api/wa/ai/deleteAgent` |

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
  "data": {
    "deleted_agent_id": "agent_123456789"
  },
  "message": "success"
}
```

If there is currently no deleteable Agent for the target number, Meta may return `deleted_agent_id: null`:

```json
{
  "code": 0,
  "data": {
    "deleted_agent_id": null
  },
  "message": "success"
}
```

Outgoing parameter fields:

| Field name       | Field type  | Field meaning                                                     |
| ---------------- | ----------- | ----------------------------------------------------------------- |
| deleted_agent_id | string/null | Deleted Agent setting ID; `null` if there are no items to delete. |
