# Contents

-   [Introduction](#introduction)
-   [Approach](#approach)
-   [Establishing an Initial Connection](#establishing-an-initial-connection)
    -   [Description](#description)
    -   [Protocol](#protocol)
-   [Adding a Sub Connection](#adding-a-sub-connection)
    -   [Description](#description-1)
    -   [Protocol](#protocol-1)

<br>

# Introduction

This page documents the protocol used for client-server connections. This includes sending and receiving messages, sending a stream to the server and receiving streams from the server.

In case you are unfamiliar with WebRTC, a good entry point to get a basic understanding can be:

-   [WebRTC.org](https://webrtc.org/getting-started/overview): _Getting started with WebRTC_ - a good overview over a typical WebRTC application flow
-   [WebRTC on mdn](https://developer.mozilla.org/en-US/docs/Glossary/WebRTC): WebRTC documentation on mdn

<br>

# Approach

To allow the experiment hub to modify the streams (audio and or video tracks) of its users, all streams must be send to the Server.
For the connection, this means that all streams must be send to and received from the Server. This can be donne using one of the following approaches:

-   Using a single connection to send multiple streams from the server to the client
-   Using one connection per stream to send the streams from the server to the client

The first approach requires renegotiation of the WebRTC connection every time a stream is added or removed (e.g. if a participant joins or leaves). The second approach avoids this by simply adding or removing (sub) connections.

For more details, take a look at Tsahi Levent-Levi's article: [WebRTC RTCPeerConnection. One to rule them all, or one per stream?](https://bloggeek.me/webrtc-rtcpeerconnection-one-per-stream/).

There are arguments for both approaches, but we decided to use the second, _multi connection_, approach.

However, the Connection classes on server and client side are designed in a way that hides the specific approach and allows the interchangeability of them. They can provide the same interface independently of the used approach.

<br>

# Establishing an Initial Connection

## Description

In this step, the initial connection is established.

The initial connection provides the following features:

-   Sending _local_ tracks to the backend
-   Receiving _remote_ tracks based on the ones send
-   Communications using a datachannel

## Protocol

1. **[Client]** Initialize new RTCPeerConnection

    - Create new RTCPeerConnection
    - Add a data channel
    - Add local (audio and video) tracks
    - Add required [event handlers](https://developer.mozilla.org/en-US/docs/Web/API/RTCPeerConnection#events) to RTCPeerConnection here

2. **[Client]** Create offer and send request to Server

    - Create new WebRTC offer
    - Set offer as local description
    - Pack offer and additional parameters into request object:
        - `sdp`: Session Description Protocol [(SDP)](https://developer.mozilla.org/en-US/docs/Glossary/SDP) of offer created in previous step
        - `type`: type of the offer created in previous step
        - `user_type`: "participant" or "experimenter"
        - If `user_type` is `participant`
            - `participant_id`
            - `session_id`
        - Else `user_type` is `experimenter`:
            - **TODO**: Experimenter authentication
    - Send request object to `<server address>/offer`
        - Body: stringified request object
        - Method: `POST`
        - Mode: If Environment is DEVELOPMENT, `CORS`.

3. **[Server]** Handle offer and respond with answer

    - Ensure that contents of offer comply with the above definitions
    - Additional checks, e.g. if `session_id` exists or if `participant_id` is part of `session_id`.
    - Create new RTCPeerConnection
    - Add [event handlers](https://developer.mozilla.org/en-US/docs/Web/API/RTCPeerConnection#events) to RTCPeerConnection here
    - Set remote description of RTCPeerConnection to received offer
    - Create WebRTC answer
    - Set answer as local description
    - Send response to client:
        - _On Error_: [Message](./Data-Types#message) containing [Error](./Data-Types#error)
        - _On Success_: [Message](./Data-Types#message) with type `SESSION_DESCRIPTION`:
            - `sdp`: Session Description Protocol [(SDP)](https://developer.mozilla.org/en-US/docs/Glossary/SDP) of the answer
            - `type`: type of the answer
            - Optional: `participant_summary`: [Participant Summary](./Data-Types#participantsummary) object

4. **[Client]** Handle response

    - _On Error_: abort connection establishment -> connection failed
    - _On Success_: Set remote description to answer in response
        - The connection is now established

5. **[Server]** Handle incoming datachannel & tracks

    - This step refers to event handlers that should be set in step 3, after the RTCPeerConnection is initialized in the Server
    - Handle incoming datachannel
    - Handle incoming tracks and send them back to the client

6. **[Client]** Handle incoming tracks

    - This step refers to event handlers that should be set in step 1, after the RTCPeerConnection is initialized in the Client
    - Tracks send to the backend should be send back now. Handlers for the `track` event set in step 1 will be called now

<br>

# Adding a Sub Connection

## Description

When the client needs to receive an additional stream, a sub connection is started.

A sub connection provides the following features:

-   Receiving tracks from the backend

Sub connections should not include a datachannel, the initial connection is used for communication.

## Protocol

1. **[Server]** Initialize new RTCPeerConnection

    - Create new RTCPeerConnection
    - Add (audio and video) tracks
    - Add required [event handlers](https://developer.mozilla.org/en-US/docs/Web/API/RTCPeerConnection#events) to RTCPeerConnection here

2. **[Server]** Create and send `CONNECTION_OFFER` to client

    - Create new WebRTC offer
    - Set offer as local description
    - Create [ConnectionOffer](./Data-Types#connectionoffer) [Message](./Data-Types#message) and send it to the client
        - Endpoint / message type: `CONNECTION_OFFER`

3. **[Client]** Respond with `CONNECTION_ANSWER`

    - Create new RTCPeerConnection
    - Add required [event handlers](https://developer.mozilla.org/en-US/docs/Web/API/RTCPeerConnection#events) to RTCPeerConnection now
    - Set remote description to offer
    - Create answer
    - Set local description to answer
    - Create [ConnectionAnswer](./Data-Types#connectionanswer) [Message](./Data-Types#message) and send it to the server
        - Endpoint / message type: `CONNECTION_ANSWER`

4. **[Server]** Handle answer

    - Set remote description to answer
