# API Overview

Welcome to the [NXcloud](https://www.nxcloud.com/) cloud communications APIs!

Before you begin, see [Submitting an HTTP form](https://github.com/nxtele/http-api-document-en/wiki/HTTP%E8%A1%A8%E5%8D%95%E6%96%B9%E5%BC%8F%E6%8F%90%E4%BA%A4) and [Submitting HTTP JSON](https://github.com/nxtele/http-api-document-en/wiki/HTTP-JSON%E6%96%B9%E5%BC%8F%E6%8F%90%E4%BA%A4).

Unless stated otherwise, these APIs accept HTTP form submissions. The available APIs are listed below.

## SMS

| Title                                                                                           | Description                                |
| :---------------------------------------------------------------------------------------------- | ------------------------------------------ |
| [SMS Billing Rates](https://github.com/nxtele/http-api-document-en/wiki/Sms-length-and-price)   | SMS Billing Rates                          |
| [Send SMS](https://github.com/nxtele/http-api-document-en/wiki/Sending-SMS)                     | Downlink SMS Interface                     |
| [Send SMS V1](https://github.com/nxtele/http-api-document-en/wiki/sms--mt-sending-v1)           | Downlink SMS Interface                     |
| [Send SMS V2](https://github.com/nxtele/http-api-document-en/wiki/sms--mt-sending-v2)           | Downlink SMS Interface                     |
| [Report SMS conversion](https://github.com/nxtele/http-api-document-en/wiki/sms-conversion)     | SMS conversion reporting API               |
| [SMS delivery report callback](https://github.com/nxtele/http-api-document-en/wiki/Webhooks)    | SMS Delivery Report (DR) Push              |
| [SMS History Search](https://github.com/nxtele/http-api-document-en/wiki/Query-Sms)             | SMS History Search                         |
| [Single SMS Record Query](https://github.com/nxtele/http-api-document-en/wiki/Query-Sms-Single) | Query individual SMS records by message ID |

## Voice

| Title                                                                                                                                                                            | Description                                                   |
| :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------- |
| [Upload voice recording file](https://github.com/nxtele/http-api-document-en/wiki/%E4%B8%8A%E4%BC%A0%E8%AF%AD%E9%9F%B3%E5%BD%95%E9%9F%B3%E6%96%87%E4%BB%B6)                      | Interface for uploading audio files for voice group calls     |
| [Query for uploaded audio files](https://github.com/nxtele/http-api-document-en/wiki/%E5%B7%B2%E4%B8%8A%E4%BC%A0%E5%BD%95%E9%9F%B3%E6%96%87%E4%BB%B6%E6%9F%A5%E8%AF%A2)          | Provide users with a URL to access voice files                |
| [Send Voice Group Call](https://github.com/nxtele/http-api-document-en/wiki/%E5%8F%91%E9%80%81%E8%AF%AD%E9%9F%B3%E7%BE%A4%E5%91%BC)                                              | Voice Group Call Interface                                    |
| [Send Voice Notification](https://github.com/nxtele/http-api-document-en/wiki/%E5%8F%91%E9%80%81%E8%AF%AD%E9%9F%B3%E9%80%9A%E7%9F%A5)                                            | Voice Notification Interface                                  |
| [Send Voice Verification Code](https://github.com/nxtele/http-api-document-en/wiki/%E5%8F%91%E9%80%81%E8%AF%AD%E9%9F%B3%E9%AA%8C%E8%AF%81%E7%A0%81)                              | Voice Verification Code Interface                             |
| [Voice Verification Code Backfill Report](https://github.com/nxtele/http-api-document-en/wiki/%E8%AF%AD%E9%9F%B3%E9%AA%8C%E8%AF%81%E7%A0%81%E5%9B%9E%E5%A1%AB%E4%B8%8A%E6%8A%A5) | Voice Verification Code Backfill Reporting Interface          |
| [Voice Receipt Callback](https://github.com/nxtele/http-api-document-en/wiki/%E8%AF%AD%E9%9F%B3%E5%9B%9E%E6%89%A7%E5%9B%9E%E8%B0%83)                                             | Voice group call/verification code delivery receipt (DR) push |
| [Query voice call records](https://github.com/nxtele/http-api-document-en/wiki/%E8%AF%AD%E9%9F%B3%E8%AE%B0%E5%BD%95%E6%9F%A5%E8%AF%A2)                                           | Voice Group Call/Notification/Verification Record Query       |

## Agent

| Title                                                                                                                                                                                                                           | Description                                                                                 |
| :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------- |
| [NXphone PC User Manual](https://github.com/nxtele/http-api-document-en/wiki/NXPhone%E8%AF%9D%E6%9C%BA%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E)                                                                                     | NXphone User Manual                                                                         |
| [NXphone Android User Guide](https://github.com/nxtele/http-api-document-en/wiki/Nxphone-Android)                                                                                                                               | Nxphone Android User Guide                                                                  |
| [NXphone-SDK Function Description Document](https://github.com/nxtele/http-api-document-en/wiki/NXphone-Android-SDK%E5%8A%9F%E8%83%BD%E8%AF%B4%E6%98%8E%E6%96%87%E6%A1%A3)                                                      | NXphone Android SDK Function Description Document                                           |
| [Explanation of Call Disconnect Reasons](https://github.com/nxtele/http-api-document-en/wiki/%E5%91%BC%E5%8F%AB%E6%8C%82%E6%96%AD%E5%8E%9F%E5%9B%A0%E8%A7%A3%E9%87%8A)                                                          | Explanation of Call Disconnect Reasons                                                      |
| [Call Detail Record (CDR) Query Interface](https://github.com/nxtele/http-api-document-en/wiki/%E8%AF%9D%E5%8D%95CDR%E6%9F%A5%E8%AF%A2%E6%8E%A5%E5%8F%A3)                                                                       | Call Detail Record (CDR) Query Interface                                                    |
| [Call Detail Record (CDR) Callback Interface Specification (V1.0)](https://github.com/nxtele/http-api-document-en/wiki/%E8%AF%9D%E5%8D%95CDR%E5%9B%9E%E8%B0%83%E6%8E%A5%E5%8F%A3%E8%AF%B4%E6%98%8E%28V1.0%29)                   | Call Detail Record Callback Push Interface V1.0                                             |
| [Agent API Call Interface Description (V1.0)](https://github.com/nxtele/http-api-document-en/wiki/%E5%9D%90%E5%B8%ADAPI%E8%B0%83%E7%94%A8%E6%8E%A5%E5%8F%A3%E8%AF%B4%E6%98%8E%28V1.0%29)                                        | Agent API Call Interface Description V1.0                                                   |
| [CDR interface for querying call records by order ID](https://github.com/nxtele/http-api-document-en/wiki/%E6%A0%B9%E6%8D%AEorderid%E6%9F%A5%E8%AF%A2%E8%AF%9D%E5%8D%95CDR%E6%8E%A5%E5%8F%A3)                                   | CDR interface for querying call records by order ID                                         |
| [Agent system SIP link calling method (recommended)](https://github.com/nxtele/http-api-document-en/wiki/%E5%9D%90%E5%B8%AD%E7%B3%BB%E7%BB%9Fsip%E9%93%BE%E6%8E%A5%E8%B0%83%E7%94%A8%E6%96%B9%E5%BC%8F%28%E6%8E%A8%E8%8D%90%29) | Wake up NXPHONE to automatically make calls by creating links to the system's phone numbers |
| [Number Desensitization](https://github.com/nxtele/http-api-document-en/wiki/%E5%8F%B7%E7%A0%81%E8%84%B1%E6%95%8F%E5%A4%84%E7%90%86)                                                                                            | Number Desensitization                                                                      |
| [Interface for changing phone password](https://github.com/nxtele/http-api-document-en/wiki/%E4%BF%AE%E6%94%B9%E8%AF%9D%E6%9C%BA%E5%AF%86%E7%A0%81%E6%8E%A5%E5%8F%A3)                                                           | Interface for changing phone password                                                       |
| [Search Approval Form](https://github.com/nxtele/http-api-document-en/wiki/%E6%9F%A5%E8%AF%A2%E5%AE%A1%E6%89%B9%E5%8D%95)                                                                                                       | Search all approval forms under this user account                                           |
| [Search for Phones](https://github.com/nxtele/http-api-document-en/wiki/%E6%9F%A5%E8%AF%A2%E8%AF%9D%E6%9C%BA)                                                                                                                   | User Query Phone Interface                                                                  |
| [WebRTC SDK User Guide](https://github.com/nxtele/http-api-document-en/wiki/nxphone--WebCall-SDK-webrtc)                                                                                                                        | WebRTC SDK User Guide                                                                       |

## Flash Call

| Title                                                                                                                                                                                                                  | Description                                        |
| :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------- |
| [Send FlashCall verification request](https://github.com/nxtele/http-api-document-en/wiki/%E5%8F%91%E9%80%81FlashCall%E9%AA%8C%E8%AF%81%E8%AF%B7%E6%B1%82)                                                             | Send FlashCall verification request                |
| [Search for a single record](https://github.com/nxtele/http-api-document-en/wiki/%E6%9F%A5%E8%AF%A2%E5%8D%95%E6%9D%A1%E8%AE%B0%E5%BD%95)                                                                               | Search for a single record                         |
| [Search all records within a certain period of time](https://github.com/nxtele/http-api-document-en/wiki/%E6%9F%A5%E8%AF%A2%E6%9F%90%E6%AE%B5%E6%97%B6%E9%97%B4%E5%86%85%E7%9A%84%E6%89%80%E6%9C%89%E8%AE%B0%E5%BD%95) | Search all records within a certain period of time |
| [Report FlashCall backfill information](https://github.com/nxtele/http-api-document-en/wiki/%E4%B8%8A%E6%8A%A5FlashCall%E5%9B%9E%E5%A1%AB%E4%BF%A1%E6%81%AF)                                                           | Report flash call backfill information             |
| [FlashCall Receipt Callback](https://github.com/nxtele/http-api-document-en/wiki/FlashCall%E5%9B%9E%E6%89%A7%E5%9B%9E%E8%B0%83)                                                                                        | FlashCall Receipt Callback                         |

## Short Links

| Title                                                                                                           | Description                     |
| :-------------------------------------------------------------------------------------------------------------- | ------------------------------- |
| [Generate Short Link](https://github.com/nxtele/http-api-document-en/wiki/%E7%94%9F%E6%88%90%E7%9F%AD%E9%93%BE) | Short Link Conversion Interface |
| [Search Short Link](https://github.com/nxtele/http-api-document-en/wiki/%E6%9F%A5%E8%AF%A2%E7%9F%AD%E9%93%BE)   | Short Link List                 |

## Email verification code

| Title                                                                                                                                                                             | Description                               |
| :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------- |
| [Send Email Verification Code](https://github.com/nxtele/http-api-document-en/wiki/%E5%8F%91%E9%80%81%E9%82%AE%E4%BB%B6%E9%AA%8C%E8%AF%81%E7%A0%81)                               | Email Verification Code Sent              |
| [Email Verification Code Receipt Callback](https://github.com/nxtele/http-api-document-en/wiki/%E9%82%AE%E4%BB%B6%E9%AA%8C%E8%AF%81%E7%A0%81%E5%9B%9E%E6%89%A7%E5%9B%9E%E8%B0%83) | Email Verification Code Receipt (DR) Push |
| [Email Verification Code Record Lookup](https://github.com/nxtele/http-api-document-en/wiki/%E9%82%AE%E4%BB%B6%E9%AA%8C%E8%AF%81%E7%A0%81%E8%AE%B0%E5%BD%95%E6%9F%A5%E8%AF%A2)    | Email Verification Code Record Lookup     |

## DID Numbers

| Title                                                                                                                                                                            | Description                                                 |
| :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------- |
| [SMS uplink via DID number](https://github.com/nxtele/http-api-document-en/wiki/%E9%80%9A%E8%BF%87DID%E5%8F%B7%E7%A0%81%E8%BF%9B%E8%A1%8C%E7%9F%AD%E4%BF%A1%E4%B8%8A%E8%A1%8C)   | SMS uplink via DID number                                   |
| [SMS Downlink via DID Number](https://github.com/nxtele/http-api-document-en/wiki/%E9%80%9A%E8%BF%87DID%E5%8F%B7%E7%A0%81%E8%BF%9B%E8%A1%8C%E7%9F%AD%E4%BF%A1%E4%B8%8B%E8%A1%8C) | SMS Downlink via DID Number                                 |
| [SMS Downlink Receipt Callback](https://github.com/nxtele/http-api-document-en/wiki/%E7%9F%AD%E4%BF%A1%E4%B8%8B%E8%A1%8C%E5%9B%9E%E6%89%A7%E5%9B%9E%E8%B0%83)                    | Callback for SMS downlink acknowledgment                    |
| [DID Number SMS Record Query](https://github.com/nxtele/http-api-document-en/wiki/DID%E5%8F%B7%E7%A0%81%E7%9F%AD%E4%BF%A1%E8%AE%B0%E5%BD%95%E6%9F%A5%E8%AF%A2)                   | Query the uplink and downlink SMS records of the DID number |
| [DID Number Call History Lookup](https://github.com/nxtele/http-api-document-en/wiki/DID%E5%8F%B7%E7%A0%81%E7%9F%AD%E4%BF%A1%E8%AE%B0%E5%BD%95%E6%9F%A5%E8%AF%A2)                | Search DID Number Call History                              |

## General

| Title                                                                                 | Description                |
| :------------------------------------------------------------------------------------ | -------------------------- |
| [Balance Enquiry](https://github.com/nxtele/http-api-document-en/wiki/Credit-Balance) | Customer Balance Retrieval |

## Number Detection

| Title                                                                                                                   | Description                       |
| :---------------------------------------------------------------------------------------------------------------------- | --------------------------------- |
| [Submit Number Check](https://github.com/nxtele/http-api-document-en/wiki/number-detection--Number-Check-API-submit)    | Number Check Submission Interface |
| [Number Check Receipt](https://github.com/nxtele/http-api-document-en/wiki/number-detection--Number-Check-API-callback) | Test Result Notification          |

## WhatsApp Messages

| Documentation                                                                                                                                                                 |
| :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [Query callback records (callback)](https://github.com/nxtele/http-api-document-en/wiki/whats-app--callback)                                                                  |
| [Delete media files](https://github.com/nxtele/http-api-document-en/wiki/WhatsApp-API-deleteMedia)                                                                            |
| [Get media files](https://github.com/nxtele/http-api-document-en/wiki/WhatsApp-API-getMedia)                                                                                  |
| [Mark inbound messages as read](https://github.com/nxtele/http-api-document-en/wiki/WhatsApp-API-markMessageAsRead)                                                           |
| [message_submit Webhook Integration Guide](https://github.com/nxtele/http-api-document-en/wiki/whats-app--message_submit-webhook)                                             |
| [Payments API - Brazil](https://github.com/nxtele/http-api-document-en/wiki/whats-app--Send-order-payments-API)                                                               |
| [sip-region](https://github.com/nxtele/http-api-document-en/wiki/whats-app--sip-region)                                                                                       |
| [Access the "typing" prompt (Typing Indicator)](https://github.com/nxtele/http-api-document-en/wiki/whats-app--Typing-Indicator)                                              |
| [Upload media files](https://github.com/nxtele/http-api-document-en/wiki/WhatsApp-API-uploadMedia)                                                                            |
| [Disable calling capability](https://github.com/nxtele/http-api-document-en/wiki/whats-app--wa-calling-disable)                                                               |
| [Enable calling capability](https://github.com/nxtele/http-api-document-en/wiki/whats-app--wa-calling-enable)                                                                 |
| [Query calling capabilities](https://github.com/nxtele/http-api-document-en/wiki/whats-app--wa-calling-get)                                                                   |
| [Obtain user call permissions](https://github.com/nxtele/http-api-document-en/wiki/whats-app--wa-calling-permission)                                                          |
| [Query the transaction records of calling](https://github.com/nxtele/http-api-document-en/wiki/whats-app--wa-calling-query)                                                   |
| [webhook](https://github.com/nxtele/http-api-document-en/wiki/WhatsApp-API-Webhook)                                                                                           |
| [WhatsApp message sending interface](https://github.com/nxtele/http-api-document-en/wiki/WhatsApp-API-mt)                                                                     |
| [whatsapp signature verification instructions (including complete code and testing)](https://github.com/nxtele/http-api-document-en/wiki/whats-app--whatsapp-callback-verify) |
| [Query cdr records](https://github.com/nxtele/http-api-document-en/wiki/whats-app--WhatsApp-Cdr-query)                                                                        |

## WhatsApp Management

| Documentation                                                                                                                                         |
| :---------------------------------------------------------------------------------------------------------------------------------------------------- |
| [Statistical analysis](https://github.com/nxtele/http-api-document-en/wiki/wa-gl--analytics)                                                          |
| [Block-Users](https://github.com/nxtele/http-api-document-en/wiki/wa-gl--Block-Users)                                                                 |
| [Business-Profiles](https://github.com/nxtele/http-api-document-en/wiki/wa-gl--Business-Profiles)                                                     |
| [Address book entry](https://github.com/nxtele/http-api-document-en/wiki/wa-gl--contactBook)                                                          |
| [Dialogue components (opening remarks and shortcut commands)](https://github.com/nxtele/http-api-document-en/wiki/wa-gl--conversationalAutomation)    |
| [create-template](https://github.com/nxtele/http-api-document-en/wiki/WhatsApp-API-createTemplate)                                                    |
| [CTWA-dataset](https://github.com/nxtele/http-api-document-en/wiki/wa-gl--CTWA-dataset)                                                               |
| [Delete message template](https://github.com/nxtele/http-api-document-en/wiki/WhatsApp-API-deleteTemplate)                                            |
| [Query number information](https://github.com/nxtele/http-api-document-en/wiki/WhatsApp-API-getPhone)                                                 |
| [Query message template](https://github.com/nxtele/http-api-document-en/wiki/WhatsApp-API-getTemplate)                                                |
| [Query a single template based on template ID](https://github.com/nxtele/http-api-document-en/wiki/wa-gl--getTemplateById)                            |
| [QR code management](https://github.com/nxtele/http-api-document-en/wiki/wa-gl--QRCode)                                                               |
| [Estimated number of people covered and cost (reachestimate)](https://github.com/nxtele/http-api-document-en/wiki/wa-gl--reachestimate)               |
| [SMB](https://github.com/nxtele/http-api-document-en/wiki/wa-gl--SMB)                                                                                 |
| [Template library](https://github.com/nxtele/http-api-document-en/wiki/wa-gl--template-library)                                                       |
| [update-template](https://github.com/nxtele/http-api-document-en/wiki/WhatsApp-API-updateTemplate)                                                    |
| [Upload template sample file](https://github.com/nxtele/http-api-document-en/wiki/WhatsApp-API-uploadTemplateFile)                                    |
| [Business account (Username) management](https://github.com/nxtele/http-api-document-en/wiki/wa-gl--username)                                         |
| [WhatsApp Group Management API Interconnection Document](https://github.com/nxtele/http-api-document-en/wiki/wa-gl--wa-group)                         |
| [Create stream](https://github.com/nxtele/http-api-document-en/wiki/wa-gl--WhatsApp-API-createFlow)                                                   |
| [Create message template asynchronously](https://github.com/nxtele/http-api-document-en/wiki/wa-gl--WhatsApp-API-createTemplateAsync)                 |
| [Delete flow draft](https://github.com/nxtele/http-api-document-en/wiki/wa-gl--WhatsApp-API-deleteFlowDraft)                                          |
| [Discard the published stream](https://github.com/nxtele/http-api-document-en/wiki/wa-gl--WhatsApp-API-deprecateFlow)                                 |
| [WhatsApp Flows Endpoint Development Guide](https://github.com/nxtele/http-api-document-en/wiki/wa-gl--WhatsApp-API-endpointFlow)                     |
| [Custom endpoint WhatsApp Flow complete access example](https://github.com/nxtele/http-api-document-en/wiki/wa-gl--WhatsApp-API-exampleFlow)          |
| [WhatsApp-API-getFlowJson](https://github.com/nxtele/http-api-document-en/wiki/wa-gl--WhatsApp-API-getFlowJson)                                       |
| [Query the stream preview address based on the stream ID](https://github.com/nxtele/http-api-document-en/wiki/wa-gl--WhatsApp-API-getPreviewByFlowId) |
| [publish stream](https://github.com/nxtele/http-api-document-en/wiki/wa-gl--WhatsApp-API-publishFlow)                                                 |
| [Query flow information based on flow ID](https://github.com/nxtele/http-api-document-en/wiki/wa-gl--WhatsApp-API-queryFlowsById)                     |
| [Query the stream list based on whatsapp number](https://github.com/nxtele/http-api-document-en/wiki/wa-gl--WhatsApp-API-queryFlowsByPhone)           |
| [Update stream](https://github.com/nxtele/http-api-document-en/wiki/wa-gl--WhatsApp-API-updateFlow)                                                   |
| [Update stream JSON](https://github.com/nxtele/http-api-document-en/wiki/wa-gl--WhatsApp-API-updateFlowJson)                                          |
| [Upload business public key](https://github.com/nxtele/http-api-document-en/wiki/wa-gl--WhatsApp-API-uploadPublicKey)                                 |

## WhatsApp Integrators

| Documentation                                                                                                                     |
| :-------------------------------------------------------------------------------------------------------------------------------- |
| [WhatsApp integrator verification code interface](https://github.com/nxtele/http-api-document-en/wiki/WhatsApp-API-checkCode)     |
| [WhatsApp-API-createApp](https://github.com/nxtele/http-api-document-en/wiki/WhatsApp-API-createApp)                              |
| [WhatsApp integrator creates client interface](https://github.com/nxtele/http-api-document-en/wiki/WhatsApp-API-createClient)     |
| [WhatsApp integrator gets verification code interface](https://github.com/nxtele/http-api-document-en/wiki/WhatsApp-API-getCode)  |
| [WhatsApp Integrator Integration Guide](https://github.com/nxtele/http-api-document-en/wiki/wa-jcs--WhatsApp-API-integratorGuide) |
| [Integrator login](https://github.com/nxtele/http-api-document-en/wiki/WhatsApp-API-login)                                        |
| [Number list for client application](https://github.com/nxtele/http-api-document-en/wiki/WhatsApp-API-phoneList)                  |

## WhatsApp Business Management

| Documentation                                                                                                        |
| :------------------------------------------------------------------------------------------------------------------- |
| [01 Overview](https://github.com/nxtele/http-api-document-en/wiki/wa-mba--01-overview)                               |
| [02 Access](https://github.com/nxtele/http-api-document-en/wiki/wa-mba--02-onboarding)                               |
| [03 Knowledge Configuration](https://github.com/nxtele/http-api-document-en/wiki/wa-mba--03-knowledge-configuration) |
| [04-connectors-and-tools](https://github.com/nxtele/http-api-document-en/wiki/wa-mba--04-connectors-and-tools)       |
| [05 Operation](https://github.com/nxtele/http-api-document-en/wiki/wa-mba--05-operations)                            |
| [06 Webhook Receipt](https://github.com/nxtele/http-api-document-en/wiki/wa-mba--06-webhook)                         |
| [07 User Case](https://github.com/nxtele/http-api-document-en/wiki/wa-mba--07-usecase)                               |

## Private Numbers

| Title                                                                                                                    | Description                                            |
| :----------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------ |
| [Bind A and B](https://github.com/nxtele/http-api-document-en/wiki/pns--PNS-BIND-AX)                                     | Submit A and B for binding                             |
| [Unbind A and B](https://github.com/nxtele/http-api-document-en/wiki/pns--PNS-API-unbind)                                | Unbind A and B by bindId                               |
| [Query the counterpart number by A or B](https://github.com/nxtele/http-api-document-en/wiki/pns--PNS-MODEL-DESCTIPTION) | Query the counterpart number by A or B                 |
| [Query AXB Relationship List](https://github.com/nxtele/http-api-document-en/wiki/pns--PNS-MODEL-DESCTIPTION)            | Query the list of current number binding relationships |
| [Webhook](https://github.com/nxtele/http-api-document-en/wiki/pns--PNS-API-webhook)                                      | Call Result Push Notification                          |
| [Error Code](https://github.com/nxtele/http-api-document-en/wiki/pns--PNS-API-Error-Code)                                | Error Code                                             |
| [Error Message Push](https://github.com/nxtele/http-api-document-en/wiki/pns--PNS-API-webhook)                           | Error Message Push                                     |

## OTA

| Title                                                                                                          | Description                                        |
| :------------------------------------------------------------------------------------------------------------- | -------------------------------------------------- |
| [One-tap Login](https://github.com/nxtele/http-api-document-en/wiki/ota--OTA-API-init)                         | URL service for obtaining authorized login via API |
| [Login Verification Status Receipt](https://github.com/nxtele/http-api-document-en/wiki/ota--OTA-API-callback) | Push Login Verification Status                     |
| [Authentication Result](https://github.com/nxtele/http-api-document-en/wiki/ota--OTA-API-verify)               | Get authentication results via API                 |

## SDK Modules

| Title                                                                                    | Description      |
| :--------------------------------------------------------------------------------------- | ---------------- |
| [SDK Overview](https://github.com/nxtele/http-api-document-en/wiki/functional--overview) | NXcloud SDK      |
| [Email Module](https://github.com/nxtele/http-api-document-en/wiki/functional--mail)     | Email Module SDK |
| [SMS Module](https://github.com/nxtele/http-api-document-en/wiki/functional--sms)        | SMS Module SDK   |
| [Voice Module](https://github.com/nxtele/http-api-document-en/wiki/functional--voice)    | Voice Module SDK |
