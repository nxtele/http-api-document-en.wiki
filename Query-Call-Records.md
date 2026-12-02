# NXPhone Paginated Call Record Query API

## Overview

- Query call records through the API with pagination.
- Each IP address may fetch CDRs only once every two seconds.
- Only CDRs from the last 15 days can be queried. Query them promptly and store them in your own database.

## Request

- URL：`https://api.nxcloud.com/api/voiceSms/getSipCdr`
- Method：`POST` Submit form fields; do not send a JSON body.
- Content-Type: `application/x-www-form-urlencoded`

## Request parameters

| Parameter  | Required | Type   | Description                                                                                                                                                    |
| :--------- | :------- | :----- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| appkey     | Yes      | string | Approval-form appkey, available in the approval-form list.                                                                                                     |
| secretkey  | Yes      | string | Approval-form secretkey, available in the approval-form list.                                                                                                  |
| username   | No       | string | Softphone username                                                                                                                                             |
| start_time | Yes      | string | Start of the call-start-time interval, in `yyyy-MM-dd HH:mm:ss` format, for example `2018-12-10 10:00:00`.                                                     |
| end_time   | Yes      | string | End of the call-start-time interval, in `yyyy-MM-dd HH:mm:ss` format, for example `2018-12-10 20:00:00`. Records from at most the last 15 days can be queried. |
| direction  | No       | string | Call direction: `0` inbound, `1` outbound.                                                                                                                     |
| page_size  | Yes      | string | Records per page, from 1 to 1,000.                                                                                                                             |
| page       | Yes      | string | Page number, starting at 1.                                                                                                                                    |

Note: If `username` is empty, all call records for the registered user are returned. To query a specific softphone, enter its username.  
The interval between `start_time` and `end_time` must not exceed 24 hours.

## Request example

```shell
curl --location --request POST 'https://api.nxcloud.com/api/voiceSms/getSipCdr' \
--data-urlencode 'appkey=asdf' \
--data-urlencode 'secretkey=xxx' \
--data-urlencode 'username=asdf' \
--data-urlencode 'start_time=2018-12-10 10:00:00' \
--data-urlencode 'end_time=2018-12-10 10:00:01' \
--data-urlencode 'direction=1' \
--data-urlencode 'page_size=10' \
--data-urlencode 'page=1'
```

## Response examples

```
**Successful response**
{
    "code": "1",
    "info": {
        "total": 5,
        "page": 1,
        "pageSize": 2,
        "rows": [
            {
                "phone": "81314382782",
                "direction": "0",
                "hangup_cause": "NORMAL_CLEARING",
                "answer_time": "2019-01-25 12:41:57",
                "country_code": "62",
                "id": 636597,
                "sipid": 1055014,
                "duration": 0,
                "username": "6282215699804",
                "mobile_name": "name",
                "end_time": "2019-01-25 12:42:26",
                "effective_called_number": "626281314382782",
                "start_time": "2019-01-25 12:42:26",
                "orderid": "FLNK-FLNK-maqKSi_IDW0hXGl-FO0xjE_FLNK-1548391358819-QgNuzM",
                "record_url": null,
                "show_phone": "6282215699804"
            },
            {
                "phone": "878828666",
                "direction": "0",
                "hangup_cause": "NORMAL_CLEARING",
                "answer_time": "2019-01-25 12:40:42",
                "country_code": "62",
                "id": 636600,
                "sipid": 1055015,
                "duration": 0,
                "username": "6282215699803",
                "mobile_name": "name",
                "end_time": "2019-01-25 12:42:29",
                "effective_called_number": "626287882866266",
                "start_time": "2019-01-25 12:42:29",
                "orderid": "FLNK-FLNK-vpHnoi_ID2l3NgE-YPsthe_FLNK-1548391367271-RPC1U0",
                "record_url": null,
                "show_phone": "6282215699803"
            }
        ]
    }
}
```

```
**Failed response**
  {
    "code": "0",
    "info": "appkey or secretkey invalid"
  }
```

## Response parameters

| Parameter               | Required | Type   | Description                                                         |
| :---------------------- | :------- | :----- | ------------------------------------------------------------------- |
| total                   | Yes      | string | Total number of records in this query.                              |
| page                    | Yes      | string | Current page number.                                                |
| pageSize                | Yes      | string | Records per page.                                                   |
| sipid                   | Yes      | string | SIP ID; can be ignored.                                             |
| id                      | Yes      | string | Unique call record ID; can be used to detect duplicate retrieval.   |
| username                | Yes      | string | Softphone username                                                  |
| mobile_name             | Yes      | string | Softphone display name                                              |
| duration                | Yes      | string | Call duration in seconds.                                           |
| phone                   | Yes      | string | Original called number.                                             |
| start_time              | Yes      | string | Call start time.                                                    |
| end_time                | Yes      | string | Call end time.                                                      |
| orderid                 | Yes      | string | orderid                                                             |
| show_phone              | Yes      | string | Displayed caller number.                                            |
| record_url              | Yes      | number | Recording file URL; no recording exists when call duration is zero. |
| answer_time             | Yes      | string | Call answer time.                                                   |
| direction               | Yes      | string | Call direction: `0` inbound, `1` outbound.                          |
| effective_called_number | Yes      | string | Normalized called number.                                           |
| hangup_cause            | Yes      | string | Call hangup cause                                                   |

## Failure reasons

| info                            | Description                                  |
| :------------------------------ | -------------------------------------------- |
| appkey or secretkey invalid     | Registered account or password is incorrect. |
| mobile no exist                 | Softphone does not exist.                    |
| page_size or page_index invalid | Invalid pagination parameters.               |
| time invalid                    | Invalid time interval.                       |

## Call hangup cause

| Returned hangup cause            | Detailed description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| _UNSPECIFIED_                    | This is usually given by the router when none of the other codes apply. This cause usually occurs in the same type of situations as cause 1, cause 88, and cause 100.                                                                                                                                                                                                                                                                                                                                                                |
| _UNALLOCATED_NUMBER_             | This cause indicates that the called party cannot be reached because, although the called party number is in a valid format, it is not currently allocated (assigned).                                                                                                                                                                                                                                                                                                                                                               |
| _NO_ROUTE_TRANSIT_NET_           | This cause indicates that the equipment sending this cause has received a request to route the call through a particular transit network, which it does not recognize. The equipment sending this cause does not recognize the transit network either because the transit network does not exist or because that particular transit network, while it does exist, does not serve the equipment which is sending this cause.                                                                                                          |
| _NO_ROUTE_DESTINATION_           | This cause indicates that the called party cannot be reached because the network through which the call has been routed does not serve the destination desired. This cause is supported on a network dependent basis.                                                                                                                                                                                                                                                                                                                |
| _CHANNEL_UNACCEPTABLE_           | This cause indicates that the channel most recently identified is not acceptable to the sending entity for use in this call.                                                                                                                                                                                                                                                                                                                                                                                                         |
| _CALL_AWARDED_DELIVERED_         | This cause indicates that the user has been awarded the incoming call, and that the incoming call is being connected to a channel already established to that user for similar calls (e.g. packet-mode x.25 virtual calls).                                                                                                                                                                                                                                                                                                          |
| _NORMAL_CLEARING_                | This cause indicates that the call is being cleared because one of the users involved in the call has requested that the call be cleared. Under normal situations, the source of this cause is not the network.                                                                                                                                                                                                                                                                                                                      |
| _USER_BUSY_                      | This cause is used to indicate that the called party is unable to accept another call because the user busy condition has been encountered. This cause value may be generated by the called user or by the network. In the case of user determined user busy it is noted that the user equipment is compatible with the call.                                                                                                                                                                                                        |
| _NO_USER_RESPONSE_               | This cause is used when a called party does not respond to a call establishment message with either an alerting or connect indication within the prescribed period of time allocated.                                                                                                                                                                                                                                                                                                                                                |
| _NO_ANSWER_                      | This cause is used when the called party has been alerted but does not respond with a connect indication within a prescribed period of time. Note - This cause is not necessarily generated by Q.931 procedures but may be generated by internal network timers.                                                                                                                                                                                                                                                                     |
| _SUBSCRIBER_ABSENT_              | This cause value is used when a mobile station has logged off, radio contact is not obtained with a mobile station or if a personal telecommunication user is temporarily not addressable at any user-network interface. Sofia SIP will normally raise USER_NOT_REGISTERED in such situations.                                                                                                                                                                                                                                       |
| _CALL_REJECTED_                  | This cause indicates that the equipment sending this cause does not wish to accept this call, although it could have accepted the call because the equipment sending this cause is neither busy nor incompatible. The network may also generate this cause, indicating that the call was cleared due to a supplementary service constraint. The diagnostic field may contain additional information about the supplementary service and reason for rejection.                                                                        |
| _NUMBER_CHANGED_                 | This cause is returned to a calling party when the called party number indicated by the calling party is no longer assigned, The new called party number may optionally be included in the diagnostic field. If a network does not support this cause, cause no: 1, unallocated (unassigned) number shall be used.                                                                                                                                                                                                                   |
| _REDIRECTION_TO_NEW_DESTINATION_ | This cause is used by a general ISUP protocol mechanism that can be invoked by an exchange that decides that the call should be set-up to a different called number. Such an exchange can invoke a redirection mechanism, by use of this cause value, to request a preceding exchange involved in the call to route the call to the new number.                                                                                                                                                                                      |
| _EXCHANGE_ROUTING_ERROR_         | This cause indicates that the destination indicated by the user cannot be reached, because an intermediate exchange has released the call due to reaching a limit in executing the hop counter procedure. This cause is generated by an intermediate node, which when decrementing the hop counter value, gives the result 0.                                                                                                                                                                                                        |
| _DESTINATION_OUT_OF_ORDER_       | This cause indicates that the destination indicated by the user cannot be reached because the interface to the destination is not functioning correctly. The term "not functioning correctly" indicates that a signal message was unable to be delivered to the remote party; e.g. a physical layer or data link layer failure at the remote party, or user equipment off-line.                                                                                                                                                      |
| _INVALID_NUMBER_FORMAT_          | This cause indicates that the called party cannot be reached because the called party number is not in a valid format or is not complete.                                                                                                                                                                                                                                                                                                                                                                                            |
| _FACILITY_REJECTED_              | This cause is returned when a supplementary service requested by the user cannot be provide by the network.                                                                                                                                                                                                                                                                                                                                                                                                                          |
| _RESPONSE_TO_STATUS_ENQUIRY_     | This cause is included in the STATUS message when the reason for generating the STATUS message was the prior receipt of a STATUS INQUIRY.                                                                                                                                                                                                                                                                                                                                                                                            |
| _NORMAL_UNSPECIFIED_             | This cause is used to report a normal event only when no other cause in the normal class applies.                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| _NORMAL_CIRCUIT_CONGESTION_      | This cause indicates that there is no appropriate circuit/channel presently available to handle the call.                                                                                                                                                                                                                                                                                                                                                                                                                            |
| _NETWORK_OUT_OF_ORDER_           | This cause indicates that the network is not functioning correctly and that the condition is likely to last a relatively long period of time e.g. immediately re-attempting the call is not likely to be successful.                                                                                                                                                                                                                                                                                                                 |
| _NORMAL_TEMPORARY_FAILURE_       | This cause indicates that the network is not functioning correctly and that the condition is not likely to last a long period of time; e.g. the user may wish to try another call attempt almost immediately.                                                                                                                                                                                                                                                                                                                        |
| _SWITCH_CONGESTION_              | This cause indicates that the switching equipment generating this cause is experiencing a period of high traffic.                                                                                                                                                                                                                                                                                                                                                                                                                    |
| _ACCESS_INFO_DISCARDED_          | This cause indicates that the network could not deliver access information to the remote user as requested, i.e. user-to-user information, low layer compatibility, high layer compatibility or sub-address as indicated in the diagnostic. It is noted that the particular type of access information discarded is optionally included in the diagnostic.                                                                                                                                                                           |
| _REQUESTED_CHAN_UNAVAIL_         | This cause is returned when the other side of the interface cannot provide the circuit or channel indicated by the requesting entity.                                                                                                                                                                                                                                                                                                                                                                                                |
| _FACILITY_NOT_SUBSCRIBED_        | This cause indicates that the user has requested a supplementary service, which is available, but the user is not authorized to use.                                                                                                                                                                                                                                                                                                                                                                                                 |
| _OUTGOING_CALL_BARRED_           | This cause indicates that although the calling party is a member of the CUG for the outgoing CUG call, outgoing calls are not allowed for this member of the CUG.                                                                                                                                                                                                                                                                                                                                                                    |
| _INCOMING_CALL_BARRED_           | This cause indicates that although the called party is a member of the CUG for the incoming CUG call, incoming calls are not allowed to this member of the CUG.                                                                                                                                                                                                                                                                                                                                                                      |
| _BEARERCAPABILITY_NOTAUTH_       | This cause indicates that the user has requested a bearer capability that is implemented by the equipment which generated this cause but the user is not authorized to use.                                                                                                                                                                                                                                                                                                                                                          |
| _BEARERCAPABILITY_NOTAVAIL_      | This cause indicates that the user has requested a bearer capability which is implemented by the equipment which generated this cause but which is not available at this time.                                                                                                                                                                                                                                                                                                                                                       |
| _SERVICE_UNAVAILABLE_            | This cause is used to report a service or option not available event only when no other cause in the service or option not available class applies.                                                                                                                                                                                                                                                                                                                                                                                  |
| _BEARERCAPABILITY_NOTIMPL_       | This cause indicates that the equipment sending this cause does not support the bearer capability requested.                                                                                                                                                                                                                                                                                                                                                                                                                         |
| _CHAN_NOT_IMPLEMENTED_           | This cause indicates that the equipment sending this cause does not support the channel type requested                                                                                                                                                                                                                                                                                                                                                                                                                               |
| _FACILITY_NOT_IMPLEMENTED_       | This cause indicates that the equipment sending this cause does not support the requested supplementary services.                                                                                                                                                                                                                                                                                                                                                                                                                    |
| _SERVICE_NOT_IMPLEMENTED_        | This cause is used to report a service or option not implemented event only when no other cause in the service or option not implemented class applies.                                                                                                                                                                                                                                                                                                                                                                              |
| _INVALID_CALL_REFERENCE_         | This cause indicates that the equipment sending this cause has received a message with a call reference which is not currently in use on the user-network interface.                                                                                                                                                                                                                                                                                                                                                                 |
| _INCOMPATIBLE_DESTINATION_       | This cause indicates that the equipment sending this cause has received a request to establish a call which has low layer compatibility, high layer compatibility or other compatibility attributes (e.g. data rate) which cannot be accommodated.                                                                                                                                                                                                                                                                                   |
| _INVALID_MSG_UNSPECIFIED_        | This cause is used to report an invalid message event only when no other cause in the invalid message class applies.                                                                                                                                                                                                                                                                                                                                                                                                                 |
| _MANDATORY_IE_MISSING_           | This cause indicates that the equipment sending this cause has received a message which is missing an information element which must be present in the message before that message can be processed.                                                                                                                                                                                                                                                                                                                                 |
| _MESSAGE_TYPE_NONEXIST_          | This cause indicates that the equipment sending this cause has received a message with a message type it does not recognize either because this is a message not defined of defined but not implemented by the equipment sending this cause.                                                                                                                                                                                                                                                                                         |
| _WRONG_MESSAGE_                  | This cause indicates that the equipment sending this cause has received a message such that the procedures do not indicate that this is a permissible message to receive while in the call state, or a STATUS message was received indicating an incompatible call state.                                                                                                                                                                                                                                                            |
| _IE_NONEXIST_                    | This cause indicates that the equipment sending this cause has received a message which includes information element(s)/parameter(s) not recognized because the information element(s)/parameter name(s) are not defined or are defined but not implemented by the equipment sending the cause. This cause indicates that the information element(s)/parameter(s) were discarded. However, the information element is not required to be present in the message in order for the equipment sending the cause to process the message. |
| _INVALID_IE_CONTENTS_            | This cause indicates that the equipment sending this cause has received and information element which it has implemented; however, one or more fields in the I.E. are coded in such a way which has not been implemented by the equipment sending this cause.                                                                                                                                                                                                                                                                        |
| _WRONG_CALL_STATE_               | This cause indicates that a message has been received which is incompatible with the call state.                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| _RECOVERY_ON_TIMER_EXPIRE_       | This cause indicates that a procedure has been initiated by the expiration of a timer in association with error handling procedures. This is often associated with NAT problems. Ensure that "NAT Mapping Enable" is turned on in your ATA. If it is not NAT related it can sometimes be provider related, make sure to ensure another outbound provider does not solve the problem.FreeSWITCH also returns this when the remote party sends a 408 for call expired.                                                                 |
| _MANDATORY_IE_LENGTH_ERROR_      | This cause indicates that the equipment sending this cause has received a message which includes parameters not recognized because the parameters are not defined or are defined but not implemented by the equipment sending this cause. The cause indicates that the parameter(s) were ignored. In addition, if the equipment sending this cause is an intermediate point, then this cause indicates that the parameter(s) were passed unchanged.                                                                                  |
| _PROTOCOL_ERROR_                 | This cause is used to report a protocol error event only when no other cause in the protocol error class applies.                                                                                                                                                                                                                                                                                                                                                                                                                    |
| _INTERWORKING_                   | This cause indicates that an interworking call (usually a call to SW56 service) has ended.                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| _ORIGINATOR_CANCEL_              |
| _CRASH_                          |
| _SYSTEM_SHUTDOWN_                |
| _LOSE_RACE_                      |
| _MANAGER_REQUEST_                | This cause is used when you send an api command to make it hangup. For example uuid_kill <uuid>                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| _BLIND_TRANSFER_                 |
| _ATTENDED_TRANSFER_              |
| _ALLOTTED_TIMEOUT_               | This cause means that the server canceled the call because the destination channel took too long to answer.                                                                                                                                                                                                                                                                                                                                                                                                                          |
| _USER_CHALLENGE_                 |
| _MEDIA_TIMEOUT_                  |
| _PICKED_OFF_                     | This cause means the call was picked up by intercepting it from another extension (i.e. dialing \*\*ext_number from another extension).                                                                                                                                                                                                                                                                                                                                                                                              |
| _USER_NOT_REGISTERED_            | This means you tried to originate a call to a SIP user who forgot to register.                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| _GATEWAY_DOWN_                   | Gateway is down (not answering on OPTIONS or SUBSCRIBE)                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
