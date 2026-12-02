# Getting started

## Quick start

### To initialize your web server, you must use https to access it.

### Get User Account

When logging in with the JSDK, you need to use an nxlink account, which is the account and password required for the TOKEN interface in the example below (the account is for single sign-on). You can go to [NXLINK](https://nxlink.nxcloud.com/admin/#/register) to obtain and manage them.

## SDK usage

### SDK usage steps

1. Import [nxwebrtc.js](https://github.com/nxtele/nxcc/blob/main/nxcc-jssdk/lib/nxwebrtc.js).
2. Define the profile, set the attributes such as nxuser, nxpass (phone account), logLevel, playTone, etc.
3. new NxwCall(profile) creates the nxwcall object and sets the callback method based on nxwcall.myEvents.
4. nxwcall will automatically start the state machine. After successful registration, it will enter the UA_READY state and can make incoming and outgoing calls.
5. It is usually necessary to perform related processing in the callback method for the received events. The API can be called to perform the corresponding functions: initiate a call, answer a call, and end a call.

### Example

#### 1. Import nxwebrtc.js

```html
<script src="your/path/nxwebrtc.js">
```

```js
let NxwCall = NXW.default; //Declare the object type
let nxwcall = null; //Global object instance, not yet initialized
```

#### 2. Obtain TOKEN and phone registration information

https://nxlink.nxcloud.com//admin/saas_plat/user/login API request to obtain Token (Token expires after 5 hours if no action is taken; it will be continuously renewed with interface requests)

```
Request body
curl --location --request PUT 'https://nxlink.nxcloud.com/admin/saas_plat/user/login' \
--header 'lang: zh_CN' \
--header 'User-Agent: apifox/1.0.0 (https://www.apifox.cn)' \
--header 'Content-Type: application/json' \
--data-raw '{
	loginMethod: 0, // 0: sign in by email; 1: sign in by phone
	email: "email", // For email login, use email; for phone login, use phone: "phone",
	password: "password",
    graphVerificationCode: "", // Required; use an empty string
    key: ""   // Required; use an empty string
}'
Response body
{
    "code": 0,
    "message": "",
    "data": {
        "token": "eyJhbGciOiJIUzI1NiJ9.eyJ1SWQiOjEsInV1SWQiOiI2NGMyMjBjNmIxYmMyNjUyM2NjMTIyZmQifQ.uMMrkXVSAXht0AN_KlxN2LHhS9GwlmTYYp61Rm0QXGk",
        "lang": "zh_CN",
        "time_zone_id": 105,
        "time_zone": "UTC+08:00"
    },
    "traceId": "f062fc22055bd86f236ea63032fed48e"
}

```

https://nxlink.nxcloud.com/cc/fs/webCall/register API request to obtain registration information

```
Request body
curl --location --request POST 'https://nxlink.nxcloud.com/cc/fs/webCall/register' \
--header 'usertoken: eyJhbGciOiJIUzI1NiJ9.eyJ1SWQiOjEsInV1SWQiOiI2NGMxY2I2Y2IxYmNlYzE0NjM1ZTIyMGUifQ.rYlUFXIqTnP9vCAkkHIU_jGl5SO_oBJq4nzKp8Ivx7g' \
--header 'lang: zh_CN' \
--header 'Authorization;' \
--header 'User-Agent: apifox/1.0.0 (https://www.apifox.cn)' \
--header 'Content-Type: application/json' \
--data-raw '{
    "agentName": "8618344031797"
}'
Response body
{
    "reqId": "41aa5b571b66b33c028c1ef1b1204ecf",
    "code": 0,
    "msg": "Request successful",
    "data": {
        "domain": "domain", // Domain
        "groupNo": "groupNo", // Agent group
        "sipNum": "sipNum", // Agent account
        "url": "wssurl", // wssurl
        "email": "email", // Email
        "tenantNickName": ’tenantNickName‘,// Tenant nickname
        "company": ’company‘, // Verified company
        "tenantName": ’tenantName‘, // Tenant
        "roleName": ’roleName‘, // Role
        "utcDate": "2023/07/27", //UTC date
    }
}

```

#### 3. Define the profile

```js
let profile = {
    nxuser: “xxxxxxxx”,  // sipNum agent account from the softphone information
    nxpass:”xxxxxxx”, // Must be MD5-hashed, for example：MD5(email + ":" + domain + ":" + utcDate)
    logLevel: "error",
    playTone: 0xFF,
    nxtype: 6,
    audioElementId: "remoteAudio",
    playElementId: "playAudio",
    audioSrcPath: "https://nxcc-sgp-test-1259196162.cos.ap-singapore.myqcloud.com/static/resource/audio",
    domain: `${domain}`,  // domain from the softphone information
    wssurl: `${wssurl}`,  // wssurl from the softphone information
    ccAgent: `${email}`,  // email from the softphone information
    ccToken: `${Token}`,    //  Token returned by the login API'
    ccQueue: `${groupNo}`  // ccQueue agent group from the softphone information
  };
```

- audioElementId and playElementId are the IDs of the audio components on the page.
- If you need to customize the playTone, please refer to<a href='#audiolist'> the list</a>.

#### 4. Initialize and start the object

If the defined profile is used as a parameter for the NxwCall constructor, an nxwcall object will be automatically created, and an attempt will be made to automatically perform state transitions. First, NXAPI authentication will be performed, then a connection to the wss server will be established, and after successful registration, the UA_READY state will be entered.

```js
function initApp() {
  if (nxwcall == null) {
    nxwcall = new NxwCall(profile);
    setupEvents(nxwcall);
  }
}
```

#### 5. Write a callback function

```js
function setupEvents(nxwcall) {
    let e = nxwcall.myEvents;
    console.log("setupEvents e=", e)

    // Start a call
    e.on("placeCall", function () {
        console.log("================", "placeCall")
    });

    // Softphone registered
    e.on("onRegistered", function () {
        console.log("================", "onRegistered")
    });

    // Incoming call
    e.on("onCallReceived", function (param1) {
        console.log("================", "onCallReceived", param1)
        // Get the incoming caller number
        const numner = param1.split("@")[0]
    });

    // Answer
    e.on("onCallAnswered", function () {
        console.log("================", "onCallAnswered")
        // Get elapsed call time in seconds
        let callTimer = setInterval(() => {
          const t = nxwcall.talkingTime / 1000;
          const time = Math.floor(t);
          let isTimer = parseInt(time);
          if (isTimer > 0 && isTimer % 180 == 0) {
            changeSipStatu("Available", "In a queue call");
          }
        }, 1000);
    });

    // Get CcallId on outbound calls
    e.on("onAccept", function () {
        console.log("=====Get parameters======", "onAccept", nxwcall.lastCcCallId);
    })

    // Hang up
    e.on("onCallHangup", function () {
      console.log("=====Post-hangup actions======", "onCallHangup");
    })

    // Map hangup causes
    e.on("onReject", function (param1) {
        let code = nxwcall.lastCcCode
        switch (code) {
            case "810":
                message.error("Softphone balance is overdue");
                break;
                .... // See the table below for more hangup causes
        }
	})

    // WSS disconnected
    e.on("onServerDisconnect", function (param1) {
        console.log("=====Get parameters======", "onServerDisconnect", param1);
    })

    // WSS connected
    e.on("onServerConnect", function (param1) {
     	console.log("================", "onServerConnect", param1);
    })

    // Softphone registration failed
    e.on("onUnregistered", function () {
        console.log("=====Get parameters======", "onUnregistered");
        // After registration fails, reinitialize and start the object
        initApp()
    })
    // Error collection
    e.on("error", function (param1) {
        console.log("================", "error", param1);
        // After a registration error, reinitialize and start the object
        initApp();
    });
}

```

| Code | Reason for Disconnection                            |
| ---- | --------------------------------------------------- |
| 810  | The phone has an outstanding balance.               |
| 811  | Countries where calls are not allowed               |
| 812  | Incorrect number                                    |
| 813  | Login information has expired. Please log in again. |
| 814  | Call failed (blacklisted number)                    |
| 815  | Call failed (call limit reached)                    |
| 816  | The current number cannot be used                   |
| 800  | Network exception                                   |
| 801  | Network exception                                   |
| 817  | Today's call limit has been reached.                |
| 819  | DID number call failed.                             |

The nxwebrtc SDK library encapsulates multiple<a href='#eventlist'> event notifications</a>, which can interact with the business logic in the corresponding event callback functions.

1. ##### Distinction between inbound, outbound, and automatic dialing to agent transfer scenarios

Set Mapping Parameters

```js
// 0:inbound, 1: outbound, 2: automatic dial transfer to an agent
let direction;
```

Incoming calls, automatic dialing to agent transfer

```js
e.on("onCallReceived", function () {
  // nxwcall is the argument passed to setupEvents
  // nxDirectionType: 0: inbound, 2: automatic dial transfer to an agent
  direction = nxwcall.nxDirectionType;
});
```

Call Out

```js
// Start a call
e.on("placeCall", function () {
  direction = 1;
});
```

#### 6. Phone Status Change

##### 1. Handset Status Switching Interface

Status, state mapping value

| Page Status | status    | state           |
| ----------- | --------- | --------------- |
| Available   | Available | Waiting         |
| Busy        | On break  | Idle            |
| On a call   | Available | In a queue call |
| Ringing     | Available | Receiving       |

updateTime: Current timestamp, agentName: Current agent's email (email used for the registration interface callback)

```
   curl --location --request POST 'https://nxlink.nxcloud.com/cc/fs/ccAgent/status/change' \
   --header 'usertoken: eyJhbGciOiJIUzI1NiJ9.eyJ1SWQiOjkxLCJ1dUlkIjoiNjUwYTUxZTNiMWJjODBhMjg2NzYxNDM1In0.-8Vtg5Hc0g-		  e_1tHmXI_pSFjQuqD6t5YExoZs_cI3t4' \
   --header 'lang: zh_CN' \
   --header 'Authorization;' \
   --header 'User-Agent: apifox/1.0.0 (https://www.apifox.cn)' \
   --header 'Content-Type: application/json' \
   --data-raw '{"agentName":"fang.cheng@nxcloud.com","status":"Available","state":"Waiting","updateTime":1699344035}'
```

##### 2. Different events send different statuses

1. After successful registration, a default status (available or busy) is sent once.

   ```
   e.on("onRegistered", function () {
       const postForm = {
       	"agentName":"fang.cheng@nxcloud.com",
       	"status":"Available",
       	"state":"Waiting",
       	"updateTime":1699344035
       }
   });
   // This example defaults to Available status
   ```

2. During ringing, the ringing status is sent once. Both the placeCall and onCallReceived events need to send the status.

   ```
   e.on("placeCall", function () {
       const postForm = {
       	"agentName":"fang.cheng@nxcloud.com",
       	"status":"Available",
       	"state":"Receiving",
       	"updateTime":1699344035
       }
   });
   ```

3. Send call status once during the call

   ```
   e.on("onCallAnswered", function () {
       const postForm = {
       	"agentName":"fang.cheng@nxcloud.com",
       	"status":"Available",
       	"state":"In a queue call",
       	"updateTime":1699344035
       }
   });
   ```

4. Send the default status before an incoming or outgoing call at the end of the call

   ```
   e.on("onCallHangup", function () {
       const postForm = {
       	"agentName":"fang.cheng@nxcloud.com",
       	"status":"Available",
       	"state":"Waiting",
       	"updateTime":1699344035
       }
   });
   // This example restores the previous Available status
   ```

To maintain consistency between the backend and the client, it is recommended to report the current idle or busy status of the agent every five minutes. There is no need to report when the phone is ringing or during a call.

#### 7. Start the test

Outgoing calls and incoming requests can only be processed after the onRegistered callback is completed.
Local Microphone Test:

```js
nxwcall.placeCall("9196");
```

Remote Server Test:

```js
nxwcall.placeCall("4444");
```

Once the test is complete, it means your phone channel is ready.

#### 8. Relevant Information Interface

1. Call log callback

   [](https://www.nxcloud.com/document/nxcc/nxccCdr)

2. Obtain the outbound caller ID

   ```
   curl --location --request POST 'https://nxlink.nxcloud.com/cc/api/ccDidNumber/v1/myUsefulNumber' \
   --header 'usertoken: eyJhbGciOiJIUzI1NiJ9.eyJ1SWQiOjkxLCJ1dUlkIjoiNjUwYTUxZTNiMWJjODBhMjg2NzYxNDM1In0.-8Vtg5Hc0g-e_1tHmXI_pSFjQuqD6t5YExoZs_cI3t4' \
   --header 'lang: zh_CN' \
   --header 'Authorization;' \
   --header 'User-Agent: apifox/1.0.0 (https://www.apifox.cn)'
   --header 'Content-Type: application/json' \
   ```

3. Get the list of countries where the service is available

   ```
   curl --location --request POST 'https://nxlink.nxcloud.com/cc/api/ccCountry/v1/allForMe' \
   --header 'usertoken: eyJhbGciOiJIUzI1NiJ9.eyJ1SWQiOjkxLCJ1dUlkIjoiNjUwYTUxZTNiMWJjODBhMjg2NzYxNDM1In0.-8Vtg5Hc0g-e_1tHmXI_pSFjQuqD6t5YExoZs_cI3t4' \
   --header 'lang: zh_CN' \
   --header 'Authorization;' \
   --header 'User-Agent: apifox/1.0.0 (https://www.apifox.cn)'
   --header 'Content-Type: application/json' \
   ```

4. Get the last 30 calls

   ```
   curl --location --request POST 'https://nxlink.nxcloud.com/cc/api/ccCdr/v/recent' \
   --header 'usertoken: eyJhbGciOiJIUzI1NiJ9.eyJ1SWQiOjkxLCJ1dUlkIjoiNjUwYTUxZTNiMWJjODBhMjg2NzYxNDM1In0.-8Vtg5Hc0g-e_1tHmXI_pSFjQuqD6t5YExoZs_cI3t4' \
   --header 'lang: zh_CN' \
   --header 'Authorization;' \
   --header 'User-Agent: apifox/1.0.0 (https://www.apifox.cn)' \
   --header 'Content-Type: application/json' \
   --data-raw '{"direction":null,"answered":null}'
   ```

5. Disconnect the current handset

   ```
   nxwcall.disconnect();
   nxwcall = null;
   ```

6. Interface for logging out of the currently logged-in account

   ```
   curl --location --request PUT 'https://nxlink.nxcloud.com/admin/saas_plat/user/logout' \
   --header 'Authorization: eyJhbGciOiJIUzI1NiJ9.eyJ1SWQiOjkxLCJ1dUlkIjoiNjUwYTUxZTNiMWJjODBhMjg2NzYxNDM1In0.-8Vtg5Hc0g-e_1tHmXI_pSFjQuqD6t5YExoZs_cI3t4' \
   --header 'lang: zh_CN' \
   --header 'User-Agent: apifox/1.0.0 (https://www.apifox.cn)'
   --header 'Content-Type: application/json' \
   ```

## Main methods

#### Make a Call

Outbound Call with Caller ID

```js
let hdrs = new Array(
  `X-NXCC-Out-Caller-Number:  ${selectedOutboundCallerNumber}`,
  // callCountry is the country of the current number
  `X-Callee-Country-Code: ${callCountry == undefined ? "" : callCountry}`
);
nxwcall.placeCall(
  `${callCountry == undefined ? "" : callCountry}${state.numberText}`,
  hdrs
);
```

Random Caller ID Outgoing Call

```js
let hdrs = new Array(、
  // callCountry is the country of the current number
  `X-Callee-Country-Code: ${
    callCountry == undefined ? "" : callCountry
  }`
);
nxwcall.placeCall(`${callCountry == undefined ? "" : callCountry}${state.numberText}`, hdrs);
```

#### Answer Incoming Call

```js
nxwcall.answerCall();
```

#### End Call

```js
nxwcall.hangupCall(); //Locally hang up an answered inbound or outbound SIP call.
```

### Other methods

#### Register and deregister accounts

Manual registration and deregistration of accounts are generally not required during normal use. This SDK automatically maintains the state machine and strives to ensure the registered state.

```js
register(); // Register the softphone account.

unregister(); // Unregister the softphone account.
```

#### Disconnect WSS connection

When creating NxwCall, an attempt will be made to automatically connect to the wss server. This function is used to actively disconnect the wss connection. If the account has already been registered, the account will be logged out first. It can be used to switch accounts or to pre-close pages.

```js
disconnect();
```

#### Play Alert Sound

```js

Signature: play(action: string, filename?: string)

Example: nxwcall.play('start','my-music.wav') //Play a custom prompt tone

     nxwcall.play('end') //Stop all prompt tones
```

- action: start or end, to start and stop playback.
- filename Audio file name.

**Note: If there is no mouse or keyboard interaction on the current page, the background audio of the page will be automatically muted by the browser.**

#### Send DTMF key information

When a call is connected, DTMF information is sent, usually through an INFO message, and may also be transmitted in-band via RTP.

```js

Signature: sendDTMF(tonestr: string)

Example: nxwcall.sendDTMF('1'); //Send DTMF key 1

```

#### Mute microphone, local mute

```js

muteCall(checked: boolean)

```

#### Audio control: Whether to play the other party's voice

```js

silentCall(checked: boolean)

```

#### Set Local Playback Volume

Set the local playback volume. The parameter "volume" represents the percentage of the maximum volume. The selectable values are [0,1] or (1,100].

```js

Signature: setVolume(volume: number)

Example: nxwcall.setVolume(0.8); //Set to 80% of maximum volume

     nxwcall.setVolume(80); //Set to 80% of maximum volume

```

### Customize playTone

From the start of a call until its end, NXCLOUD defines a total of 5 default tones. If you do not want to modify the tone playback mechanism at all, set playTone=0xFF. If you do not want to play any tones, set playTone=0x00. If you want to play custom tones exclusively, set playTone=0x80.
The following are several values for controlling the playback of prompts. They are in a "bitwise AND" relationship:

| Value | Meaning                                                                                          |
| ----- | :----------------------------------------------------------------------------------------------- |
| 0xFF  | ALL: Play All                                                                                    |
| 0x01  | RINGIN: Allow the SDK to automatically play the ringtone prompt                                  |
| 0x02  | RINGOUT: Allow the SDK to automatically play the ringback tone                                   |
| 0x04  | CONNECTED: Allow the SDK to automatically play the connection prompt tone                        |
| 0x08  | HANGUP: Allows the SDK to automatically play the hang-up tone                                    |
| 0x10  | ONLINE: Allow the SDK to automatically play the online notification sound                        |
| 0x80  | CUSTOM: Allows the SDK to play your custom voice files in wav or mp3 format, mono, 8kHz or 16kHz |

#### 5 default prompts of NXCLOUD SDK:

Specify the directory of the prompt tone through the audioSrcPath parameter of the profile

<h2 id='audiolist'></h2>

| File Name     | Purpose                   |
| ------------- | :------------------------ |
| ringin.wav    | Ringing tone              |
| ringout.wav   | Ringback tone             |
| connected.wav | Connected tone            |
| hangup.wav    | Hang-up prompt tone       |
| online.wav    | Online notification sound |

## Nxwebrtc User Guide

### NxwAppConfig

| Attribute            | Type     | Required | Description                                                                   |
| -------------------- | :------- | :------- | :---------------------------------------------------------------------------- |
| nxuser               | string   | M        |
| nxpass               | string   | M        |
| nxtype               | number   | M        | NX Voice Call Production Environment set to 6                                 |
| audioElementId       | string   | M        | ID of the HTML component that plays the other party's audio                   |
| playElementId        | string   | M        | Audio component ID for playing ringtones, ringback tones, and hang-up prompts |
| logLevel             | LogLevel | M        | debug: Debug, warn: Warning, error: Error                                     |
| playTone             | number   | O        | Prompt tone playback control                                                  |
| audioSrcPath         | string   | O        | Path to the WAV file for the prompt sound; defaults to audio                  |
| video                | boolean  | O        | Whether to enable video, default is false                                     |
| videoLocalElementId  | string   | O        | ID of the local video component                                               |
| videoRemoteElementId | string   | O        | ID of the remote video component                                              |
| autoAnswer           | boolean  | O        | Whether to automatically answer incoming calls, default is false              |

### Status of Nxwebrtc

| Status          | Description                                      | Events that may trigger this status |
| --------------- | :----------------------------------------------- | ----------------------------------- |
| UA_INIT=0       | Initial state                                    |
| UA_NXAPI        | Query NXAPI, authenticate based on nxuser/nxpass |
| UA_CONNECTING   | Trying to connect to NX's WSS server             |
| UA_CONNECTED    | Successfully connected to WSS server             | onServerConnect                     |
| UA_REGISTERING  | Trying to register                               |
| UA_READY        | Registration successful. Ready to finish.        | onRegistered                        |
| UA_CALLING_OUT  | Outbound Call Status                             | onCallCreated                       |
| UA_INCOMING     | Incoming Status                                  | onCallReceived                      |
| UA_TALKING      | Connected                                        | onCallAnswered                      |
| UA_CALL_ENDING  | Call ending                                      |
| UA_CALL_END     | Call completely ended                            | onCallHangup                        |
| UA_DISCONNECTED | Disconnected from WSS server                     | onServerDisconnect                  |
| UA_ERROR        | Various SDK exceptions                           | error                               |

<h2 id='eventlist'></h2>

### EventEmitter Event Notification

Nxwebrtc encapsulates the call-related events of the SIP underlying protocol stack. It uses the EventEmitter object for service interaction, and the service layer can register callback functions.
Event|Parameter Description|Description
--|:--|:--
onCallCreated|RemoteNumber|Call creation initiated successfully, caller mode
onCallAnswered|RemoteNumber|Call connected, caller or called party
onCallReceived|RemoteNumber|Call request received, called mode
onCallHangup|RemoteNumber|Call ended. The caller or recipient hung up first.
onServerConnect|-|Connect to NX's WSS server
onServerDisconnect|-|Disconnect|from NX's WSS server
onRegistered|-|Registration successful
onUnregistered|-|Registration failed, or deregistration succeeded,
onCallDTMFReceived|tone+":"+duration|DTMF key information and duration
onMessageReceived|message|Text of the MESSAGE message
Error|Msg|Description of the exceptional event

### Properties of Nxwebrtc

It can be associated with the data of the business layer through the properties of the nxwebrtc object, and there is corresponding data in the CDR callback of the call.
Parameter|Read/Write|Description
--|:--|:--
myState|R|Read-only state of the current NxwCall state machine
myOrderId|RW|Set this orderId information before initiating a call
comingOrderId|RW|OrderId information already carried at the time of incoming call

## SDK Compatibility Requirements

### Browser Requirements

#### PC Browser (Win/Linux/macOS)

- Mobile browser (Android/iOS)
- Chrome 56+
- Edge 79+
- Safari 16+
- Firefox 44+
- Opera 43+
- **IE browser not supported**

#### Mobile browser (Android/iOS)

- Chrome Android 105+
- Dafari iOS 11+
- UC Android 13.4+
- Android Browser 105+
- Firefox Android 104+
- QQ browser 13.1+
- Baidu Browser 13.18+
- KaiOS Browser 2.5+
