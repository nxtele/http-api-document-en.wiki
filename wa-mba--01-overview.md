# 01 Overview

This document is the entrance to the split version of the open API. API documents are divided into four categories according to capability areas: access, knowledge configuration, connector tools, and operation.

## docking process

The complete integration of Meta Business Agent is divided into two parts: "Meta side account and permission preparation" and "Open API configuration and operation". After the Meta side preparation is completed, the caller completes the agent access, knowledge configuration, tool configuration, test evaluation and online operation through the open API of this document.

### 1. Prepare basic conditions

Before connecting, you need to confirm that the merchant has WhatsApp business resources that can use Meta Business Agent:

- WhatsApp Business Account (WABA) has been opened.
- Already have Meta App, and make sure the App has WhatsApp business-related permissions.
- The country, region and industry where the merchant is located meet the available scope of Meta Business Agent.
- Merchant WhatsApp numbers have been connected to the platform and can be located through `appkey`, `messaging_product`, `business_phone`.

Among them, `business_phone` is the core field for all subsequent interfaces to locate the number of the agent. The merchant's WhatsApp number needs to be passed along with the country code; `messaging_product` is fixedly passed `whatsapp` in the interface of this document.

### 2. Complete Meta-side authorization and subscription

Before calling the open API, you need to complete the necessary configuration in Meta Business Suite / WhatsApp Manager. This part is usually completed by merchants, BSPs or technical service providers in the Meta backend:

1. Confirm that the number has a Meta Business Agent entrance in WhatsApp Manager and complete the initial Meta Business Agent settings.
2. Accept the Meta Business Agent Terms of Service; BSP or Tech Provider scenarios also need to complete the TOS on the technical service provider side.
3. Subscribe to the Webhook field and pay attention to at least `messages`, `standby` and `messaging_handovers` session control change related events.

The above steps determine whether the open API related to Meta Business Agent can be called normally.

### 3. Complete agent access through open API

After the preliminary preparations are completed, it is recommended to call the access class interface in the following order:

| Steps | API Interface                                                        | Purpose                                                                                                               |
| ----- | -------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| 1     | `POST /api/wa/ai/tos`                                                | Obtain the TOS agreement signing address, which is used to guide the merchant to complete the agreement confirmation. |
| 2     | `POST /api/wa/ai/eligibility`                                        | Verify whether the current `business_phone` is qualified to activate Meta Business Agent.                             |
| 3     | `POST /api/wa/ai/onboarding`                                         | Create or initialize the agent configuration for the specified number. Normally returns `agent_id` on success.        |
| 4     | `POST /api/wa/ai/getSettings`                                        | Query the existing settings of the intelligent body and confirm the initialization results.                           |
| 5     | `POST /api/wa/ai/updateSettings`                                     | Configure the agent start and stop status, language, role, manual transfer strategy and reply strategy.               |
| 6     | `POST /api/wa/ai/listAllowlist` / `addAllowlist` / `deleteAllowlist` | Optional. Used to limit the customer number of reachable agents in the grayscale stage.                               |

It is recommended to complete the eligibility verification first and then perform onboarding. `onboarding` is only responsible for preparing agent configuration and knowledge entities; whether to start formally replying to customers needs to be combined with the enablement status and policy configuration control in settings.

### 4. Configure agent knowledge and skills

After the intelligent agent is connected, it needs to be configured with answerable business knowledge and behavioral instructions. It is recommended to gradually configure according to business maturity:

| Configuration items  | API documentation            | Function                                                                                                                     |
| -------------------- | ---------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| Business Information | `03-knowledge-configuration` | Configure stable business information such as business hours, stores, policies, and contact information.                     |
| FAQ                  | `03-knowledge-configuration` | Configure frequently asked questions and standard answers, suitable for high-frequency, deterministic questions and answers. |
| Files                | `03-knowledge-configuration` | Upload knowledge files such as product manuals, service descriptions, policy documents, etc.                                 |
| Website              | `03-knowledge-configuration` | Add crawlable website knowledge sources such as official website and help center.                                            |
| Skills               | `03-knowledge-configuration` | Configure the agent's behavior description, response style, constraints and operation boundaries.                            |
| UI Skills            | `03-knowledge-configuration` | Configure rich media or interactive UI components and trigger instructions that the agent can send.                          |

After the knowledge configuration is completed, it is recommended to verify the quality of the answers through the test and evaluation interface before starting a formal customer session.

### 5. Configure connectors and tools

If the agent needs to perform external actions such as querying orders, creating work orders, querying inventory, submitting forms, etc., it needs to configure connectors and connector tools:

1. Create a connector and declare the name, description, base URL, authentication method and certificate requirements of the external system.
2. Configure connector credentials, such as API Key, OAuth, or mTLS certificate.
3. Create a connector tool and declare the HTTP method, path, parameters, request body and field description of the specific executable action.
4. Verify whether the tool can be called normally through the tool running interface.
5. Use the connector log interface to check whether the tool fails to run, authentication fails, or external system anomalies occur.

The description of connectors and tools will affect whether the agent can correctly select the tool. It is recommended to clearly describe "when to use the tool, what inputs are required, and what results will be produced."

### 6. Testing, evaluation and online operation

It is recommended to use the operational interface to complete verification before going online:

| Stage            | API Interface                                                                              | Description                                                                                                      |
| ---------------- | ------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------- |
| Test             | `POST /api/wa/ai/test`                                                                     | Send a test message to verify whether the agent's reply is as expected.                                          |
| Evaluation       | `POST /api/wa/ai/listEvalCase`, `runEval`, `getEvalRun`, `getEvalDetail`, `getEvalSummary` | Run evaluation cases in batches to view overall performance, failure classification and improvement suggestions. |
| Event triggering | `POST /api/wa/ai/sendEvent`, `getEvent`                                                    | Trigger agent actions based on business events, such as order completion, appointment confirmation, etc.         |
| Session Control  | `POST /api/wa/ai/threadControl`                                                            | Transfer session control between the business system and Meta Business Agent.                                    |
| Budget control   | `POST /api/wa/ai/getBudget`, `updateBudget`                                                | Configure the rolling window budget of Token or reply rounds to prevent usage exceeding the limit.               |
| Agent offline    | `POST /api/wa/ai/deleteAgent`                                                              | Delete the Meta Business Agent configuration on the specified number, which is irrevocable.                      |

When enabled, the Meta Business Agent handles customer conversations as the primary responder; the business system can still receive customer messages, copies of agent replies, and message status through webhooks.
When the business system requires manual or active system intervention, the session can be taken over by sending messages or thread control interfaces; after the processing is completed, control can be returned to the agent to continue automatic replying.

### 7. Recommended implementation sequence

It is recommended to proceed in the following order when implementing docking:

1. Complete event subscription and webhook configuration.
2. Call the TOS and eligibility interfaces to confirm that the number can be activated.
3. Call onboarding to initialize the agent.
4. Configure settings, first use the off or grayscale strategy.
5. Configure business information, FAQs, documents, website, skills and UI skills.
6. If external actions are required, configure connectors, credentials, and tools.
7. Use the test and eval interfaces to verify the effect.
8. Use allowlist to create a small range of grayscale.
9. After passing the verification, start a formal reply, and continue to optimize the configuration through logs, events and evaluation results.

| Serial number | File                            | Capability domain       | Content                                                                           |
| ------------- | ------------------------------- | ----------------------- | --------------------------------------------------------------------------------- |
| 01            | `01-overview.md`                | Overview                | Overall convention, path index                                                    |
| 02            | `02-onboarding.md`              | Onboarding              | TOS, agent qualifications, agent onboarding, settings, customer service whitelist |
| 03            | `03-knowledge-configuration.md` | Knowledge Configuration | Business information, FAQ, documents, website, skills, UI skills                  |
| 04            | `04-connectors-and-tools.md`    | Connectors and Tools    | Connectors, connector credentials, connector logs, connector tools                |
| 05            | `05-operations.md`              | Operations              | Evaluation, events, testing, thread control, agent budget, delete agent           |
| 06            | `06-webhook.md`                 | Webhook Receipts        | Standby inbound messages, outbound echo, status receipts                          |
| 07            | `07-usecase.md`                 | Use Cases               | Single-capacity purchases, appointments, and reservations                         |

## Unified docking rules

| Item                            | Rules                                                                                                                                           |
| ------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| API base path                   | `/api/wa/ai`                                                                                                                                    |
| API request method              | Open API uniformly uses `POST`                                                                                                                  |
| JSON interface                  | `Content-Type: application/json`                                                                                                                |
| File upload interface           | `POST /api/wa/ai/uploadFile`, use `multipart/form-data`                                                                                         |
| Public input parameters         | All interfaces pass `appkey`, `messaging_product`, `business_phone`                                                                             |
| Fixed public example parameters | All request examples in this split document use `"appkey": "xxx"`, `"messaging_product": "whatsapp"`, `"business_phone": "xxx"`                 |
| Number positioning              | The server locates customer applications and merchants WhatsApp Business Phone Number based on `appkey`, `messaging_product`, `business_phone`. |
| Return structure                | Platform unified `Result<T>`, examples showing complete response structure or core business structure                                           |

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

| Field name | Field type        | Field meaning                                                                                                         |
| ---------- | ----------------- | --------------------------------------------------------------------------------------------------------------------- |
| code       | integer           | Platform unified response code, `0` means the request is successful.                                                  |
| data       | object/array/null | Specific business data. The parameter field descriptions of each interface describe the internal structure of `data`. |
| message    | string            | The platform responds to messages uniformly, and successful examples are unified as `success`.                        |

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
| appkey            | String     | Client WhatsApp application ID.                                                                                                      |
| messaging_product | String     | Messaging product type, fixedly passed `whatsapp`.                                                                                   |
| business_phone    | String     | Merchant WhatsApp number, with country code; used to locate the WhatsApp Business Phone Number to which Meta Business Agent belongs. |

Commonly used business ID fields:

| Field name     | Field type | Field meaning                                            |
| -------------- | ---------- | -------------------------------------------------------- |
| agent_id       | string     | Agent settings entity ID.                                |
| faq_id         | string     | FAQ record ID.                                           |
| file_id        | string     | Knowledge file ID.                                       |
| website_id     | string     | Website crawl record ID.                                 |
| skill_id       | string     | Skill ID.                                                |
| instruction_id | string     | UI skill ID.                                             |
| connector_id   | string     | Connector ID.                                            |
| tool_id        | string     | Connector tool ID.                                       |
| entry_id       | string     | Whitelist record ID.                                     |
| agent_event_id | string     | Agent event ID.                                          |
| budget_id      | string     | Budget stable ID; used when updating an existing budget. |
| job_id         | string     | Assessment task ID.                                      |
| eval_ids       | string     | Comma-separated list of evaluation IDs.                  |
| summary_ids    | string     | Comma-separated list of summary IDs.                     |
| eval_case_ids  | string     | Comma-separated list of evaluation case IDs.             |

## API path index

| Classification          | Interface Description                           | API Interface                                | Required Fields                                                |
| ----------------------- | ----------------------------------------------- | -------------------------------------------- | -------------------------------------------------------------- |
| Access                  | Get TOS protocol address                        | `POST /api/wa/ai/tos`                        | Public request fields                                          |
| Access                  | Verify whether the number can activate AI Agent | `POST /api/wa/ai/eligibility`                | Public request fields                                          |
| Access                  | Activate AI Agent                               | `POST /api/wa/ai/onboarding`                 | Public request fields, `channel`                               |
| Access                  | Query agent settings                            | `POST /api/wa/ai/getSettings`                | Public request fields                                          |
| Access                  | Update agent settings                           | `POST /api/wa/ai/updateSettings`             | Public request fields + setting fields                         |
| Access                  | Get customer service whitelist                  | `POST /api/wa/ai/listAllowlist`              | Public request fields                                          |
| Access                  | Add customer service whitelist                  | `POST /api/wa/ai/addAllowlist`               | Public request field, `consumer_phone_number`                  |
| Access                  | Delete customer service whitelist               | `POST /api/wa/ai/deleteAllowlist`            | Public request field, `entry_id`                               |
| Knowledge configuration | Get agent business information                  | `POST /api/wa/ai/getBusinessInfo`            | Public request fields                                          |
| Knowledge configuration | Set agent business information                  | `POST /api/wa/ai/updateBusinessInfo`         | Public request field + business information field              |
| Knowledge configuration | Delete agent business information               | `POST /api/wa/ai/deleteBusinessInfo`         | Public request fields                                          |
| Knowledge configuration | Get agent FAQ                                   | `POST /api/wa/ai/listFaq`                    | Public request fields                                          |
| Knowledge configuration | Create agent FAQ                                | `POST /api/wa/ai/createFaq`                  | Public request fields + FAQ fields                             |
| Knowledge configuration | Get agent FAQ details                           | `POST /api/wa/ai/getFaq`                     | Public request field, `faq_id`                                 |
| Knowledge configuration | Update agent FAQ details                        | `POST /api/wa/ai/updateFaq`                  | Public request field, `faq_id` + FAQ field                     |
| Knowledge configuration | Delete agent FAQ details                        | `POST /api/wa/ai/deleteFaq`                  | Public request field, `faq_id`                                 |
| Knowledge configuration | Get agent file                                  | `POST /api/wa/ai/listFile`                   | Public request fields                                          |
| Knowledge configuration | Upload agent file                               | `POST /api/wa/ai/uploadFile`                 | Public request fields, `file_name`, `file`                     |
| Knowledge configuration | Get agent file details                          | `POST /api/wa/ai/getFileInfo`                | Public request field, `file_id`                                |
| Knowledge configuration | Delete agent file                               | `POST /api/wa/ai/deleteFile`                 | Public request field, `file_id`                                |
| Knowledge Configuration | Get Agent Website                               | `POST /api/wa/ai/listWebsite`                | Public Request Fields                                          |
| Knowledge configuration | Create agent website                            | `POST /api/wa/ai/createWebsite`              | Public request fields, `url`                                   |
| Knowledge configuration | Get agent website details                       | `POST /api/wa/ai/getWebsite`                 | Public request field, `website_id`                             |
| Knowledge configuration | Update agent website details                    | `POST /api/wa/ai/updateWebsite`              | Public request fields, `website_id`, `url`                     |
| Knowledge configuration | Delete agent website details                    | `POST /api/wa/ai/deleteWebsite`              | Public request field, `website_id`                             |
| Knowledge configuration | Get agent skills                                | `POST /api/wa/ai/listSkill`                  | Public request fields                                          |
| Knowledge configuration | Create agent skills                             | `POST /api/wa/ai/createSkill`                | Public request field + skill field                             |
| Knowledge configuration | Get agent skill details                         | `POST /api/wa/ai/getSkill`                   | Public request field, `skill_id`                               |
| Knowledge configuration | Update agent skill details                      | `POST /api/wa/ai/updateSkill`                | Public request field, `skill_id` + skill field                 |
| Knowledge configuration | Delete agent skill details                      | `POST /api/wa/ai/deleteSkill`                | Public request field, `skill_id`                               |
| Knowledge configuration | Get agent UI skills                             | `POST /api/wa/ai/listUiSkill`                | Public request fields                                          |
| Knowledge configuration | Create agent UI skill                           | `POST /api/wa/ai/createUiSkill`              | Public request field + UI skill field                          |
| Knowledge configuration | Get agent UI skill details                      | `POST /api/wa/ai/getUiSkill`                 | Public request field, `instruction_id`                         |
| Knowledge configuration | Update agent UI skill details                   | `POST /api/wa/ai/updateUiSkill`              | Public request field, `instruction_id` + UI skill field        |
| Knowledge configuration | Delete agent UI skill details                   | `POST /api/wa/ai/deleteUiSkill`              | Public request field, `instruction_id`                         |
| Connector tool          | Get agent connector                             | `POST /api/wa/ai/listConnector`              | Public request fields                                          |
| Connector Tools         | Create Agent Connector                          | `POST /api/wa/ai/createConnector`            | Public Request Fields + Connector Fields                       |
| Connector tool          | Get agent connector details                     | `POST /api/wa/ai/getConnector`               | Public request field, `connector_id`                           |
| Connector tool          | Update agent connector details                  | `POST /api/wa/ai/updateConnector`            | Public request fields, `connector_id` + connector fields       |
| Connector tool          | Delete agent connector details                  | `POST /api/wa/ai/deleteConnector`            | Public request field, `connector_id`                           |
| Connector tools         | Update agent connector certificate              | `POST /api/wa/ai/upsertConnectorCertificate` | Public request fields, `connector_id` + certificate fields     |
| Connector Tools         | Update Agent Connector API Key                  | `POST /api/wa/ai/upsertConnectorApiKey`      | Public request fields, `connector_id`, `api_key_config`        |
| Connector tools         | Update agent connector OAuth                    | `POST /api/wa/ai/upsertConnectorOAuth`       | Public request fields, `connector_id`, `oauth_config`          |
| Connector Tools         | Refresh MCP Connector Tools                     | `POST /api/wa/ai/refreshMCPTools`            | Public request fields, `connector_id`; MCP connectors only     |
| Connector tool          | Get agent connector log                         | `POST /api/wa/ai/listConnectorLog`           | Public request field, `connector_id`                           |
| Connector Tool          | Get the agent connector tool                    | `POST /api/wa/ai/listConnectorTool`          | Public request field, `connector_id`                           |
| Connector Tool          | Create Agent Connector Tool                     | `POST /api/wa/ai/createConnectorTool`        | Public request fields, `connector_id` + tool fields            |
| Connector Tool          | Get agent connector tool details                | `POST /api/wa/ai/getConnectorTool`           | Public request fields, `connector_id`, `tool_id`               |
| Connector Tool          | Update agent connector tool details             | `POST /api/wa/ai/updateConnectorTool`        | Public request fields, `connector_id`, `tool_id` + tool fields |
| Connector Tool          | Delete agent connector tool details             | `POST /api/wa/ai/deleteConnectorTool`        | Public request fields, `connector_id`, `tool_id`               |
| Connector Tool          | Run the agent connector tool                    | `POST /api/wa/ai/runConnectorTool`           | Public request fields, `connector_id`, `tool_id`, `input`      |
| Operations              | Get agent evaluation case                       | `POST /api/wa/ai/listEvalCase`               | Public request fields                                          |
| Operations              | Get the agent evaluation summary                | `POST /api/wa/ai/getEvalSummary`             | Public request fields, `summary_ids`                           |
| Operations              | Get agent evaluation details                    | `POST /api/wa/ai/getEvalDetail`              | Public request fields, `eval_ids`                              |
| Operation               | Get agent evaluation run records                | `POST /api/wa/ai/getEvalRun`                 | Public request field, `job_id`                                 |
| Operations              | Run agent evaluation                            | `POST /api/wa/ai/runEval`                    | Public request fields, `eval_case_ids`                         |
| Operation               | Send agent event                                | `POST /api/wa/ai/sendEvent`                  | Public request fields + event fields                           |
| Operation               | Get agent event details                         | `POST /api/wa/ai/getEvent`                   | Public request field, `agent_event_id`                         |
| Operation               | Agent Test                                      | `POST /api/wa/ai/test`                       | Public request fields, `user_msg`                              |
| Operation               | Agent dialogue control                          | `POST /api/wa/ai/threadControl`              | Public request fields, `action`                                |
| Operations              | Get agent budget                                | `POST /api/wa/ai/getBudget`                  | Public request fields                                          |
| Operations              | Update agent budget                             | `POST /api/wa/ai/updateBudget`               | Public request fields, `budgets`                               |
| Operation               | Delete agent                                    | `POST /api/wa/ai/deleteAgent`                | Public request fields                                          |
