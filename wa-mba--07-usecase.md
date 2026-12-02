# 07 User Case

This document is based on two types of Meta Business Agent usage scenarios: `Single purchase transaction agent` and `Booking and reservation agent`. It explains how to configure the WhatsApp AI Agent that can complete transactions or reservations through our open API.

## 1. Common interface mapping

| Configuration target             | Our API interface                     | Key parameters                                                                    |
| -------------------------------- | ------------------------------------- | --------------------------------------------------------------------------------- |
| Create business rule skills      | `POST /api/wa/ai/createSkill`         | `title`, `description`, `skill`                                                   |
| Create stable FAQ                | `POST /api/wa/ai/createFaq`           | `question`, `answer`                                                              |
| Create website knowledge source  | `POST /api/wa/ai/createWebsite`       | `url`                                                                             |
| Upload file knowledge source     | `POST /api/wa/ai/uploadFile`          | `file_name`, `file`                                                               |
| Create external system connector | `POST /api/wa/ai/createConnector`     | `name`, `description`, `base_url`, `auth_type`, `auth_config`                     |
| Create Connector Tool            | `POST /api/wa/ai/createConnectorTool` | `connector_id`, `name`, `description`, `request_definition`, `user_auth_required` |
| Debug Connector Tool             | `POST /api/wa/ai/runConnectorTool`    | `connector_id`, `tool_id`, `input`                                                |
| Test agent conversation          | `POST /api/wa/ai/test`                | `user_msg`, `conversation_id`                                                     |
| View the connector log           | `POST /api/wa/ai/listConnectorLog`    | `connector_id`, `tool_id`, `include_stats`, `summary_only`                        |
| Trigger business events          | `POST /api/wa/ai/sendEvent`           | `to`, `event.type`, `event.description`, `event.payload`                          |
| Session Control                  | `POST /api/wa/ai/threadControl`       | `action`, `to`, `metadata`                                                        |

Common request fields:

| Field name        | Field type | Field meaning                                    |
| ----------------- | ---------- | ------------------------------------------------ |
| appkey            | String     | Client WhatsApp application ID.                  |
| messaging_product | String     | Fixed message `whatsapp`.                        |
| business_phone    | String     | Merchant WhatsApp number, country code required. |

## 2. Case 1: Single capacity purchase

### 2.1 Scene description

Single capacity purchase is suitable for course registration, event tickets, tour group quotas, training camp registration, examination certification and other scenarios. Users usually first inquire about the project content, cost, time, qualification requirements and remaining places, and then submit a one-time registration or reservation request after clear confirmation.

Typical abilities:

- Answer course, program, session, fee, refund and eligibility requirements based on the knowledge base.
- Check the remaining quota in real time through the connector to avoid the agent guessing the inventory.
- Submit the registration request after explicit confirmation from the user.
- Transfer out-of-scope issues such as financial aid, credit transfer, and special applications to manual or guide them to the corresponding department.

### 2.2 Recommended configuration process

| Steps | Our API interface                              | Purpose                                                                                                      |
| ----- | ---------------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| 1     | `POST /api/wa/ai/createSkill`                  | Constrain the agent to only use this skill in course consultation, quota inquiry and registration scenarios. |
| 2     | `POST /api/wa/ai/createFaq`                    | Configure stable policies, such as payment methods, refund rules, and authentication information.            |
| 3     | `POST /api/wa/ai/uploadFile` / `createWebsite` | Upload the course syllabus or grab the course catalog and help center page.                                  |
| 4     | `POST /api/wa/ai/createConnector`              | Connect to the merchant registration system.                                                                 |
| 5     | `POST /api/wa/ai/createConnectorTool`          | Create quota query tool and registration submission tool.                                                    |
| 6     | `POST /api/wa/ai/test`                         | Verification discovery, Q&A, quota check, registration confirmation and transfer to manual boundary.         |
| 7     | `POST /api/wa/ai/listConnectorLog`             | Monitor the success rate of the registration submission tool after going online.                             |

### 2.3 Create course registration skills

```json
{
  "appkey": "xxx",
  "messaging_product": "whatsapp",
  "business_phone": "xxx",
  "title": "course-enrollment",
  "description": "Applied when students ask about course selection, prerequisites, costs, availability, or enrollment.",
  "skill": "Help students discover the right course based on their goals, background, and schedule. Always provide the course name, duration, cost, and prerequisites before asking whether the student wants to enroll. Always check live availability with the connector tool before saying a course has seats. Confirm the course name, session start date, and student's intent before submitting an enrollment request. For questions outside course selection and enrollment, acknowledge the question and direct the student to the appropriate office or human support."
}
```

Interface: `POST /api/wa/ai/createSkill`

### 2.4 Create stable FAQ

```json
{
  "appkey": "xxx",
  "messaging_product": "whatsapp",
  "business_phone": "xxx",
  "question": "What payment methods do you accept for tuition?",
  "answer": "We accept credit card, debit card, bank transfer, and installment plans through the Student Finance portal. Payment is due before the course start date."
}
```

Interface: `POST /api/wa/ai/createFaq`

FAQ is suitable for storing stable information, such as payment methods, refund policies, certification qualifications, and how to obtain course materials. Dynamic information such as remaining quota, waiting list, registration deadline, etc. should be queried through the connector tool.

### 2.5 Create course website knowledge source

```json
{
  "appkey": "xxx",
  "messaging_product": "whatsapp",
  "business_phone": "xxx",
  "url": "https://www.westbrook.edu/course-catalog"
}
```

Interface: `POST /api/wa/ai/createWebsite`

If the course syllabus is maintained in PDF or document form, you can use `POST /api/wa/ai/uploadFile` to upload the file knowledge source. Website knowledge sources are suitable for course catalogs, help centers, refund policies, and enrollment instructions pages.

### 2.6 Create registration system connector

```json
{
  "appkey": "xxx",
  "messaging_product": "whatsapp",
  "business_phone": "xxx",
  "name": "course_registration_system",
  "description": "Checks course seat availability and submits enrollment requests for the registration system.",
  "base_url": "https://api.westbrook.edu/registration/v1",
  "auth_type": "API_KEY",
  "auth_config": {
    "api_key": {
      "headers": [
        {
          "field_name": "X-API-Key",
          "value": "{YOUR_REGISTRATION_API_KEY}"
        }
      ]
    }
  },
  "requires_certificate": false
}
```

Interface: `POST /api/wa/ai/createConnector`

`base_url` points to the merchant's own registration system. After we save the connector configuration, subsequent connector tools will be attributed to the connector through `connector_id`.

### 2.7 Create quota query tool

```json
{
  "appkey": "xxx",
  "messaging_product": "whatsapp",
  "business_phone": "xxx",
  "connector_id": "pfbid_connector_course_registration",
  "name": "check_course_availability",
  "description": "Returns the number of seats remaining in a course. Call this when a student asks whether a course has space or is full, and before recommending enrollment.",
  "user_auth_required": false,
  "request_definition": {
    "method": "GET",
    "path": "/courses/{course_code}/availability",
    "path_parameters": {
      "course_code": {
        "type": "string",
        "description": "The course code, for example MKTG101 or CS301."
      }
    }
  }
}
```

Interface: `POST /api/wa/ai/createConnectorTool`

### 2.8 Create registration submission tool

```json
{
  "appkey": "xxx",
  "messaging_product": "whatsapp",
  "business_phone": "xxx",
  "connector_id": "pfbid_connector_course_registration",
  "name": "submit_enrollment",
  "description": "Submits an enrollment request for a student. Call this only after the student has confirmed the course name, session start date, and intent to enroll. Do not call this tool speculatively.",
  "user_auth_required": false,
  "request_definition": {
    "method": "POST",
    "path": "/enrollments",
    "body": {
      "content_type": "application/json",
      "params": {
        "course_code": {
          "type": "string",
          "description": "The course code the student is enrolling in."
        },
        "student_phone": {
          "type": "string",
          "description": "The student's WhatsApp phone number.",
          "binding": {
            "kind": "macro",
            "macro": "WHATSAPP_PHONE_NUMBER"
          }
        },
        "student_name": {
          "type": "string",
          "description": "The student's full name as they provided it."
        }
      },
      "required": ["course_code", "student_phone", "student_name"]
    }
  }
}
```

Interface: `POST /api/wa/ai/createConnectorTool`

The registration submission tool is a write operation, and the `description` must be clearly "called only after user confirmation" to prevent agents from submitting registrations when the information is incomplete.

### 2.9 Test course registration dialogue

```json
{
  "appkey": "xxx",
  "messaging_product": "whatsapp",
  "business_phone": "xxx",
  "user_msg": "Hi, I am interested in learning digital marketing. What do you have?"
}
```

Interface: `POST /api/wa/ai/test`

Recommended coverage:

| Scenario              | Test Message                                                                 |
| --------------------- | ---------------------------------------------------------------------------- |
| Course Discovery      | `What beginner business courses do you offer?`                               |
| Prerequisites         | `Do I need any experience for the Data Analysis course?`                     |
| Quota inquiry         | `Is MKTG101 still open for enrollment this fall?`                            |
| Fees and Payments     | `How much does the Python programming course cost?`                          |
| Submission            | `I'd like to sign up for Introduction to Marketing. My name is Jamie Reyes.` |
| Out-of-scope question | `Can I transfer credits I earned at another university?`                     |

### 2.10 Dialog link example

| Dialogue stage                                       | Agent actions                                                           | Corresponding to our abilities                                                                                         |
| ---------------------------------------------------- | ----------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| User Asks Courses                                    | Organize answers from FAQs, websites, documents, and skills             | Configuration results for `createSkill`, `createFaq`, `createWebsite`, `uploadFile`                                    |
| The user asks if there is a quota                    | Call `check_course_availability`                                        | Created by `createConnectorTool`, call external `/courses/{course_code}/availability` through the connector at runtime |
| User confirms enrollment                             | Call `submit_enrollment`                                                | Created by `createConnectorTool`, call external `/enrollments` through the connector at runtime                        |
| Trigger notification after registration is completed | The business system notifies the agent or user of the subsequent status | `POST /api/wa/ai/sendEvent`                                                                                            |
| Manual processing required                           | The business system takes over or releases session control              | `POST /api/wa/ai/threadControl`                                                                                        |

## 3. Case 2: Appointment and reservation

### 3.1 Scene description

Reservations and bookings are applicable to car rental, equipment rental, venue reservation, boat or RV rental and other scenarios. Users usually first describe the date, location, number of people, capacity or preferences. The agent needs to first query real-time prices and availability, and then create a reservation after the user confirms.

Typical abilities:

- Recommend appropriate vehicle or resource categories based on user descriptions.
- Collect location, start time and end time before quoting.
- Query available categories, daily prices and range total prices in real time through the connector.
- Create an appointment after the user confirms the category, location and date.
  -Support existing reservation query.
- Transfer out-of-scope issues such as billing disputes, damage claims, accidents, etc. to manual processing.

### 3.2 Recommended configuration process

| Steps | Our API interface                     | Purpose                                                                                                                              |
| ----- | ------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| 1     | `POST /api/wa/ai/createSkill`         | Constrain the agent to collect the date and location first, and then query the price and inventory.                                  |
| 2     | `POST /api/wa/ai/createFaq`           | Configure driver requirements, fuel policy, insurance, cancellation rules and other stable policies.                                 |
| 3     | `POST /api/wa/ai/createWebsite`       | Fetch store, warranty description, terms of service and help center pages.                                                           |
| 4     | `POST /api/wa/ai/createConnector`     | Connect to the merchant reservation system.                                                                                          |
| 5     | `POST /api/wa/ai/createConnectorTool` | Create three tools for searching available resources, creating reservations, and querying reservation status.                        |
| 6     | `POST /api/wa/ai/test`                | Verify scenarios such as missing dates, alternative models, no inventory, reservation confirmation, existing reservation query, etc. |
| 7     | `POST /api/wa/ai/listConnectorLog`    | Monitor the success rate and delay of the appointment creation tool after going online.                                              |

### 3.3 Create rental reservation skills

```json
{
  "appkey": "xxx",
  "messaging_product": "whatsapp",
  "business_phone": "xxx",
  "title": "vehicle-rentals",
  "description": "Applied when renters ask about vehicles, daily rates, availability, pickup and return, driver requirements, or the status of an existing reservation.",
  "skill": "Help renters find the right vehicle class from what they describe, such as the number of passengers and luggage. Always establish pickup location, pickup date and time, and return date and time before quoting anything. Never quote a rate, total, or availability that did not come from a connector tool call. Confirm vehicle class, dates, and pickup location before creating a reservation. For billing disputes, damage claims, and accidents, acknowledge the request and direct the renter to human support."
}
```

Interface: `POST /api/wa/ai/createSkill`

### 3.4 Create a rental policy FAQ

```json
{
  "appkey": "xxx",
  "messaging_product": "whatsapp",
  "business_phone": "xxx",
  "question": "What are the driver requirements?",
  "answer": "Drivers must be at least 21 years old and hold a full license issued at least 12 months ago. Drivers aged 21 to 24 pay a young driver surcharge. Bring the license, the payment card used for the booking, and a passport or government ID to the pickup counter."
}
```

Interface: `POST /api/wa/ai/createFaq`

FAQ for stable policies such as driver requirements, pick-up documents, fuel policy, insurance coverage, mileage limits, second driver, cancellation rules, etc. Date range prices and availability must be queried via the connector tool.

### 3.5 Create a reservation system connector

```json
{
  "appkey": "xxx",
  "messaging_product": "whatsapp",
  "business_phone": "xxx",
  "name": "northfield_reservations_api",
  "description": "Searches live fleet availability for a date range, creates reservations, and returns booking status.",
  "base_url": "https://api.northfieldrentals.com/reservations/v1",
  "auth_type": "API_KEY",
  "auth_config": {
    "api_key": {
      "headers": [
        {
          "field_name": "X-API-Key",
          "value": "{YOUR_RESERVATIONS_API_KEY}"
        }
      ]
    }
  },
  "requires_certificate": false
}
```

Interface: `POST /api/wa/ai/createConnector`

### 3.6 Create available vehicle search tool

```json
{
  "appkey": "xxx",
  "messaging_product": "whatsapp",
  "business_phone": "xxx",
  "connector_id": "pfbid_connector_reservations",
  "name": "search_vehicles",
  "description": "Searches live fleet availability and returns vehicle classes free for the requested dates, with daily rate and total price. Call this whenever a renter describes the trip, and before quoting any rate. Ask for pickup location and both dates first if any are missing.",
  "user_auth_required": false,
  "request_definition": {
    "method": "GET",
    "path": "/vehicles",
    "query_parameters": {
      "pickup_location": {
        "type": "string",
        "description": "The pickup branch, city, or airport code, for example SFO or downtown Denver.",
        "required": true
      },
      "pickup_date": {
        "type": "string",
        "description": "Pickup date and time in ISO 8601 format, for example 2026-09-04T10:00.",
        "required": true
      },
      "return_date": {
        "type": "string",
        "description": "Return date and time in ISO 8601 format, for example 2026-09-07T10:00.",
        "required": true
      },
      "vehicle_class": {
        "type": "string",
        "description": "Optional class filter, for example compact, midsize, or SUV."
      },
      "limit": {
        "type": "integer",
        "description": "Maximum number of classes to return. Use 5 or fewer so the reply stays readable."
      }
    }
  }
}
```

Interface: `POST /api/wa/ai/createConnectorTool`

### 3.7 Create an appointment submission tool

```json
{
  "appkey": "xxx",
  "messaging_product": "whatsapp",
  "business_phone": "xxx",
  "connector_id": "pfbid_connector_reservations",
  "name": "create_reservation",
  "description": "Books a vehicle class for the requested dates and returns the booking reference and total. Call this only after the renter has confirmed the class, pickup location, pickup date, and return date. Do not call it to check rate or availability.",
  "user_auth_required": false,
  "request_definition": {
    "method": "POST",
    "path": "/reservations",
    "body": {
      "content_type": "application/json",
      "params": {
        "sku": {
          "type": "string",
          "description": "The vehicle class code the renter confirmed, as returned by search_vehicles."
        },
        "pickup_location": {
          "type": "string",
          "description": "The pickup branch code, as returned by search_vehicles."
        },
        "pickup_date": {
          "type": "string",
          "description": "Pickup date and time in ISO 8601 format, exactly as quoted to the renter."
        },
        "return_date": {
          "type": "string",
          "description": "Return date and time in ISO 8601 format, exactly as quoted to the renter."
        },
        "driver_phone": {
          "type": "string",
          "description": "The renter WhatsApp phone number.",
          "binding": {
            "kind": "macro",
            "macro": "WHATSAPP_PHONE_NUMBER"
          }
        }
      },
      "required": [
        "sku",
        "pickup_location",
        "pickup_date",
        "return_date",
        "driver_phone"
      ]
    }
  }
}
```

Interface: `POST /api/wa/ai/createConnectorTool`

### 3.8 Create a reservation status query tool

```json
{
  "appkey": "xxx",
  "messaging_product": "whatsapp",
  "business_phone": "xxx",
  "connector_id": "pfbid_connector_reservations",
  "name": "check_reservation_status",
  "description": "Returns the status, vehicle class, pickup branch, pickup time, and return time for one reservation. Call this when a renter asks about an existing booking. Ask for the booking reference first if they did not provide one.",
  "user_auth_required": false,
  "request_definition": {
    "method": "GET",
    "path": "/reservations/{reservation_id}",
    "path_parameters": {
      "reservation_id": {
        "type": "string",
        "description": "The booking reference as the renter provided it, for example NF-482913."
      }
    }
  }
}
```

Interface: `POST /api/wa/ai/createConnectorTool`

### 3.9 Test rental reservation dialogue

```json
{
  "appkey": "xxx",
  "messaging_product": "whatsapp",
  "business_phone": "xxx",
  "user_msg": "Do you have an SUV in Denver from Friday to Sunday?"
}
```

Interface: `POST /api/wa/ai/test`

Recommended coverage:

| Scenario               | Test Message                                      |
| ---------------------- | ------------------------------------------------- |
| Vague needs            | `We need something for five people and ski gear.` |
| Missing date           | `How much is an SUV?`                             |
| Alternative car models | `Do you have anything bigger?`                    |
| No resources available | `Anything at all in Denver this weekend?`         |
| Price question         | `What is the daily rate for a compact?`           |
| Create Appointment     | `Book the midsize for Friday to Sunday.`          |
| Query reservation      | `What time is my pickup for NF-482913?`           |
| Out-of-scope problem   | `I was charged for damage I did not cause.`       |

### 3.10 Dialog link example

| Dialogue stage                                         | Agent actions                                                   | Corresponding to our abilities                                                                                    |
| ------------------------------------------------------ | --------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| User describes the number of people, location and date | Confirm the missing fields first, do not quote directly         | Behavior constraints in `createSkill`                                                                             |
| User completes date and location                       | Call `search_vehicles` to query available categories and prices | Created by `createConnectorTool`, call external `/vehicles` through the connector at runtime                      |
| The user confirms the car model and date               | Call `create_reservation` to create a reservation               | Created by `createConnectorTool`, call external `/reservations` through the connector at runtime                  |
| User queries existing reservations                     | Call `check_reservation_status`                                 | Created by `createConnectorTool`, call external `/reservations/{reservation_id}` through the connector at runtime |
| The user raises a billing dispute or incident          | Transfer to manual or prompt to contact the support team        | `threadControl` or business customer service process                                                              |

## 4. Connector tool debugging

After the tool is created, you can use `runConnectorTool` to independently debug tool input parameters and external system responses.

```json
{
  "appkey": "xxx",
  "messaging_product": "whatsapp",
  "business_phone": "xxx",
  "connector_id": "pfbid_connector_reservations",
  "tool_id": "pfbid_tool_search_vehicles",
  "input": "{\"pickup_location\":\"DEN\",\"pickup_date\":\"2026-09-04T10:00\",\"return_date\":\"2026-09-07T10:00\",\"vehicle_class\":\"SUV\",\"limit\":3}"
}
```

Interface: `POST /api/wa/ai/runConnectorTool`

`input` is a JSON-encoded string, and the fields should be consistent with the tool's `request_definition` parameter declaration.

## 5. Business event triggering

When the external business system has certain events, such as registration has been reviewed, appointment has been confirmed, payment has been received, the agent can be notified through `sendEvent` or subsequent session actions can be triggered.

```json
{
  "appkey": "xxx",
  "messaging_product": "whatsapp",
  "business_phone": "xxx",
  "to": "5511932963374",
  "event": {
    "type": "reservation_confirmed",
    "description": "The reservation was confirmed by the reservation system.",
    "payload": "{\"reservation_id\":\"NF-482913\",\"pickup_location\":\"DEN\",\"pickup_date\":\"2026-09-0 4T10:00\",\"return_date\":\"2026-09-07T10:00\",\"total\":\"178.00\",\"currency\":\"USD\"}"
  }
}
```

Interface: `POST /api/wa/ai/sendEvent`

## 6. Session control and manual evasion

When user problems exceed the capabilities of the agent, or the business system requires manual processing, the session control interface can be used.

```json
{
  "appkey": "xxx",
  "messaging_product": "whatsapp",
  "business_phone": "xxx",
  "action": "take",
  "to": "5511932963374",
  "metadata": "{\"reason\":\"billing_dispute\"}"
}
```

Interface: `POST /api/wa/ai/threadControl`

Release control to Meta Business Agent after processing is completed:

```json
{
  "appkey": "xxx",
  "messaging_product": "whatsapp",
  "business_phone": "xxx",
  "action": "release",
  "to": "5511932963374",
  "metadata": "{\"reason\":\"human_support_completed\"}"
}
```

Interface: `POST /api/wa/ai/threadControl`

## 7. Go-live Checklist

| Check items                                | Single capacity purchase                                           | Appointments and reservations                                                           |
| ------------------------------------------ | ------------------------------------------------------------------ | --------------------------------------------------------------------------------------- |
| Skill created                              | `course-enrollment`                                                | `vehicle-rentals`                                                                       |
| Stable FAQ configured                      | Payments, refunds, certifications, course materials                | Driver requirements, fuel, insurance, cancellation rules                                |
| Dynamic information is queried by the tool | Remaining places, waitlist, registration deadline                  | Price, availability, reservation status                                                 |
| Confirm before writing                     | Course, session, name, registration intention                      | Category, location, pick-up and return time, reservation intention                      |
| Key connector tools                        | `check_course_availability`, `submit_enrollment`                   | `search_vehicles`, `create_reservation`, `check_reservation_status`                     |
| Test coverage                              | Discovery, prerequisites, quota, registration, out-of-scope issues | Missing dates, alternatives, out of stock, appointments, inquiries, out-of-scope issues |
| Log monitoring focus                       | `submit_enrollment` success rate                                   | `create_reservation` success rate and delay                                             |

## 8. Design Principles

- Stable knowledge is placed in FAQ, documentation and website; real-time data must be obtained through connector tools.
- Dynamic facts such as quotations, quotas, inventory, and reservation status cannot be inferred by the agent on its own.
- Write operations must be explicitly constrained by the tool description to "Invoked after user confirmation".
- Context values ​​such as user mobile phone numbers are preferably bound using macros such as `WHATSAPP_PHONE_NUMBER` to reduce questioning and manual entry errors.
- Connector returns should be kept concise, returning only the candidate, price, status, and reference number that the agent needs to complete the current reply.
- After going online, it should be monitored according to the tool dimension, paying special attention to writing tools such as submitting registrations and creating appointments.
