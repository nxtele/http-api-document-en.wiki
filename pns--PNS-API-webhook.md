# PNS Call Result Webhook

## Overview

- Push call results.

### Request URL

- Provide the webhook URL to the development team for configuration.

### Request method

- Method: POST
- Content-Type: application/json

### Retry policy

Call detail records are generally pushed to the configured URL after the call ends. An HTTP 200 OK response confirms receipt and completes the request. For a non-200 response, NXCloud retries every five minutes. After two failed retries, it stops pushing this record.

#### Request body

```json
{
  "bindId": "cfb3d939d1ccbb7d5ae0df2b5908d093",
  "customerBindId": "axeyb_axeyb",
  "callId": "c70b8863b4fae7d3a186db050f54dfa2",
  "caller": "+62895001924553",
  "did": "6289500***4551",
  "didX": "6289500***4551",
  "didY": "6289500***4550",
  "extensionX": "0193",
  "callee": "6289500***4555",
  "pnsType": "axeyb",
  "callStatus": "1",
  "callStatusMsg": "Call Connected",
  "ext": "test_AXEYB",
  "legList": [
    {
      "callType": 1,
      "caller": "+6289500***4553",
      "callee": "6289500***4550",
      "callStartAt": 1727419285,
      "callRingAt": 0,
      "callAnswerAt": 1727419286,
      "callFinishAt": 1727419339,
      "duration": 53,
      "callRecordFile": "",
      "hangupType": 0,
      "hangupCause": "NORMAL_CLEARING",
      "hangupCode": 16,
      "uuid": "feb54df1-d5e3-4b4d-a5b2-196f963071fd",
      "ringDuration": 1,
      "fsCallStatus": 1,
      "fsCallStatusMsg": "Call Connected",
      "vosCallId": "a30ce767b63616c6c0268cd54%4034.142.222.91",
      "allExtension": "x,2233,0193"
    },
    {
      "callType": 2,
      "caller": "6289500***4551",
      "callee": "6289500***4555",
      "callStartAt": 1727419285,
      "callRingAt": 0,
      "callAnswerAt": 1727419286,
      "callFinishAt": 1727419339,
      "duration": 53,
      "callRecordFile": "",
      "hangupType": 1,
      "hangupCause": "NORMAL_CLEARING",
      "hangupCode": 16,
      "uuid": "fc1edf83-ee17-4ce5-a07d-f4adfbdc8ff2",
      "ringDuration": 1,
      "fsCallStatus": 1,
      "fsCallStatusMsg": "Call Connected",
      "vosCallId": "c70b8863b4fae7d3a186db050f54dfa2",
      "allExtension": ""
    }
  ]
}
```

**Callback fields**

| Parameter         | Type   | Description                                                                  |
| ----------------- | ------ | ---------------------------------------------------------------------------- |
| bindId            | string | System binding ID.                                                           |
| customerBindId    | string | Customer binding ID.                                                         |
| callId            | string | Call ID.                                                                     |
| caller            | string | Caller number.                                                               |
| did               | string | DID number. This field will be deprecated; use `didX` in AXB and AXEB modes. |
| didX              | string | X number.                                                                    |
| didY              | string | Y number.                                                                    |
| extensionX        | string | E extension number in AXEYB, NXEYB, and AXEB modes.                          |
| callee            | string | Callee number.                                                               |
| pnsType           | string | Binding type: `axb`, `axyb`, `axeb`, `axeyb`, `xyb`, or `nxeyb`.             |
| callStatus        | string | Call status code.                                                            |
| **callStatusMsg** | string | Detailed call status.                                                        |
| ext               | string | Customer extension field, optionally supplied when binding.                  |
| **legList**       | object | Per-leg call details.                                                        |

**legList** has the following structure:

| Parameter       | Type   | Description                                                                                                                                              |
| --------------- | ------ | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| callType        | int64  | Call direction: `1` inbound, `2` outbound.                                                                                                               |
| caller          | string | Caller number for this leg.                                                                                                                              |
| callee          | string | Callee number for this leg.                                                                                                                              |
| callStartAt     | int64  | Call start timestamp, in seconds.                                                                                                                        |
| callRingAt      | int64  | Ring timestamp, in seconds.                                                                                                                              |
| callAnswerAt    | int64  | Answer timestamp, in seconds.                                                                                                                            |
| callFinishAt    | int64  | Call end timestamp, in seconds.                                                                                                                          |
| duration        | int64  | Call duration, in seconds.                                                                                                                               |
| callRecordFile  | string | Call recording file.                                                                                                                                     |
| hangupType      | int64  | Hanging-up party: `0` caller, `1` callee.                                                                                                                |
| hangupCode      | int64  | Q.850 error cause; see https://www.nxcloud.com/document/nxphone/hang-up-explained                                                                        |
| hangupCause     | string | Hangup cause; see https://www.nxcloud.com/document/nxphone/hang-up-explained                                                                             |
| uuid            | string | Unique call identifier.                                                                                                                                  |
| ringDuration    | int64  | Ring duration, in seconds.                                                                                                                               |
| fsCallStatus    | int64  | Call status code.                                                                                                                                        |
| fsCallStatusMsg | string | Detailed call status.                                                                                                                                    |
| vosCallId       | string | Billing-related call ID.                                                                                                                                 |
| allExtension    | string | In scenarios with extensions, the entered extension numbers, separated by commas. `x` means the customer entered no number during a collection interval. |

The `call_status` and `call_status_msg` values are:

| **call_status** | **call_status_msg**                                                              |
| --------------- | -------------------------------------------------------------------------------- |
| 1               | Call succeeded.                                                                  |
| 2               | Call failed.                                                                     |
| 3               | Other.                                                                           |
| 4               | Caller canceled.                                                                 |
| 5               | Rang without answer.                                                             |
| 6               | Callee busy.                                                                     |
| 7               | User rejected the call.                                                          |
| 8               | Temporarily unreachable due to line or callee.                                   |
| 9               | Binding does not exist.                                                          |
| 10              | Invalid extension (three missing or incorrect entries both count as an error).   |
| 11              | Abnormal callee number (invalid B in AXB; no B exists).                          |
| 12              | Y numbers exhausted (only when Y is dynamically assigned on inbound calls).      |
| 13              | X numbers exhausted (only when one binding supports multiple inbound A callers). |
| 14              | Customer abandons or hangs up while entering an extension.                       |
| 15              | System error.                                                                    |
