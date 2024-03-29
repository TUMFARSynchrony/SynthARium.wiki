# Contents:

-   [General](#general)
-   [All Users](#all-users)
    -   [PING](#ping)
    -   [GET_FILTERS_DATA](#get_filters_data)
-   [Experimenter](#experimenter)
    -   [GET_SESSION_LIST](#get_session_list)
    -   [SAVE_SESSION](#save_session)
    -   [DELETE_SESSION](#delete_session)
    -   [CREATE_EXPERIMENT](#create_experiment)
    -   [JOIN_EXPERIMENT](#join_experiment)
    -   [LEAVE_EXPERIMENT](#leave_experiment)
    -   [START_EXPERIMENT](#start_experiment)
    -   [STOP_EXPERIMENT](#stop_experiment)
    -   [ADD_NOTE](#add_note)
    -   [CHAT](#chat)
    -   [KICK_PARTICIPANT](#kick_participant)
    -   [BAN_PARTICIPANT](#ban_participant)
    -   [MUTE](#mute)
    -   [SET_FILTERS](#set_filters)
    -   [SET_GROUP_FILTERS](#set_group_filters)
    -   [GET_FILTERS_DATA_SEND_TO_PARTICIPANT](#get_filters_data_send_to_participant)
    -   [GET_FILTERS_CONFIG](#get_filters_config)
-   [Participant](#participant)
    -   [CHAT](#chat-1)

<br>

# General

-   API endpoints depend on the user type. Endpoints available for experimenters are listed in the [Experimenter](#Experimenter) section, endpoints for participants in [Participant](#Participant). Endpoints in [All Users](#all-users) are exempt from this and available to all users.
-   The following endpoints refer to the API provided over the WebRTC data channels.
-   All requests are made using [Message](./Data-Types#message) JSONs.
-   Besides the responses listed bellow, all endpoint responses also include:
    type `ERROR`, data: [Error](./Data-Types#error) JSON.

<br>

# All Users

## PING

### Description

Send a echo request / ping message. Server will respond with a pong message including the original data from the ping as well as a server timestamp.

### Request

| Type   | Data                             |
| ------ | -------------------------------- |
| `PING` | `{ ...optional arbitrary data }` |

### Response

| Type    | Data                           |
| ------- | ------------------------------ |
| `PONG` | [Pong](./Data-Types#pong) JSON |

<br>

## GET_FILTERS_DATA

### Description

Get all data for a requested filter (match filter name, channel and id) for all participants or only a specific (if request is made from Participant side). Server will respond with a message that contains all data of a filter.

If you want to receive data from a filter, the filter itself needs to implement the `get_filter_data` method.

BE CAUTIOUS: call from participant does not work (look at [issue 154](https://github.com/TUMFARSynchrony/experimental-hub/issues/154))

### Request

| Type   | Data                             |
| ------ | -------------------------------- |
| `GET_FILTERS_DATA` | [GetFiltersDataRequest](./Data-Types#getfiltersdatarequest) JSON |

### Response

| Type    | Data                           |
| ------- | ------------------------------ |
| `FILTERS_DATA` | dict of \[str, [FiltersData](./Data-Types#filtersdata)\] JSON |

<br>

# Experimenter

## GET_SESSION_LIST

### Description

Get all sessions saved on the server.

### Request

| Type               | Data |
| ------------------ | ---- |
| `GET_SESSION_LIST` | `{}` |

### Response

| Type           | Data                                          |
| -------------- | --------------------------------------------- |
| `SESSION_LIST` | List of [Session](./Data-Types#session) JSONs |

<br>

## SAVE_SESSION

### Description

Save a session JSON on the server. Can be a new session (without any ID's) or an updated session (with session_id).

### Request

| Type           | Data                                 |
| -------------- | ------------------------------------ |
| `SAVE_SESSION` | [Session](./Data-Types#session) JSON |

### Response

A `SAVED_SESSION` message is send to the caller and `SESSION_CHANGE` to all other experimenters connected to the hub.

| Type             | Data                                 |
| ---------------- | ------------------------------------ |
| `SAVED_SESSION`  | [Session](./Data-Types#session) JSON |
| `SESSION_CHANGE` | [Session](./Data-Types#session) JSON |

<br>

## DELETE_SESSION

### Description

Permanently delete a session on the server.

### Request

| Type             | Data                                                   |
| ---------------- | ------------------------------------------------------ |
| `DELETE_SESSION` | [SessionIdRequest](./Data-Types#sessionidrequest) JSON |

### Response

The response contains the id of the deleted session and is broadcasted to all experimenters.

| Type               | Data                                                   |
| ------------------ | ------------------------------------------------------ |
| `DELETED_SESSION ` | [SessionIdRequest](./Data-Types#sessionidrequest) JSON |

<br>

## CREATE_EXPERIMENT

### Description

Create an experiment based on a session stored in the backend.
The experiment will be in waiting state and participants can join.

If successful, a `EXPERIMENT_CREATED` message will be send to all experimenters connected to the hub.

### Request

| Type                | Data                                                   |
| ------------------- | ------------------------------------------------------ |
| `CREATE_EXPERIMENT` | [SessionIdRequest](./Data-Types#sessionidrequest) JSON |

### Response

If successful, the backend sends a `EXPERIMENT_CREATED` message to all experimenters and a `JOIN_EXPERIMENT` to the caller.

| Type                 | Data                                                   |
| -------------------- | ------------------------------------------------------ |
| `JOIN_EXPERIMENT`    | [Success](./Data-Types#success) JSON                   |
| `EXPERIMENT_CREATED` | [SessionIdRequest](./Data-Types#sessionidrequest) JSON |

<br>

## JOIN_EXPERIMENT

### Description

Join an existing experiment.
Required for other API calls, that interact with an experiment. E.g. [START_EXPERIMENT](#START_EXPERIMENT) and [STOP_EXPERIMENT](#STOP_EXPERIMENT).

### Request

| Type              | Data                                                   |
| ----------------- | ------------------------------------------------------ |
| `JOIN_EXPERIMENT` | [SessionIdRequest](./Data-Types#sessionidrequest) JSON |

### Response

| Type              | Data                                 |
| ----------------- | ------------------------------------ |
| `JOIN_EXPERIMENT` | [Success](./Data-Types#success) JSON |

<br>

## LEAVE_EXPERIMENT

### Description

Leave the experiment the experimenter is currently connected to. Returns an error if not connected to an experiment.

### Request

| Type               | Data |
| ------------------ | ---- |
| `LEAVE_EXPERIMENT` | `{}` |

### Response

| Type               | Data                                 |
| ------------------ | ------------------------------------ |
| `LEAVE_EXPERIMENT` | [Success](./Data-Types#success) JSON |

<br>

## START_EXPERIMENT

### Description

Start the experiment the experimenter is currently connected to.
Use [CREATE_EXPERIMENT](#CREATE_EXPERIMENT) or [JOIN_EXPERIMENT](#JOIN_EXPERIMENT) to connect to an experiment.

If successful, a `EXPERIMENT_STARTED` message will be send to all experimenters connected to the experiment.

### Request

| Type               | Data |
| ------------------ | ---- |
| `START_EXPERIMENT` | `{}` |

### Response

| Type               | Data                                 |
| ------------------ | ------------------------------------ |
| `START_EXPERIMENT` | [Success](./Data-Types#success) JSON |

<br>

## STOP_EXPERIMENT

### Description

Stop the experiment the experimenter is currently connected to.
Use [CREATE_EXPERIMENT](#CREATE_EXPERIMENT) or [JOIN_EXPERIMENT](#JOIN_EXPERIMENT) to connect to an experiment.

If successful, a `EXPERIMENT_ENDED` message will be send to all experimenters connected to the experiment.

### Request

| Type              | Data |
| ----------------- | ---- |
| `STOP_EXPERIMENT` | `{}` |

### Response

| Type              | Data                                 |
| ----------------- | ------------------------------------ |
| `STOP_EXPERIMENT` | [Success](./Data-Types#success) JSON |

<br>

## ADD_NOTE

### Description

Add a note to the experiment the experimenter is currently connected to.
Use [CREATE_EXPERIMENT](#CREATE_EXPERIMENT) or [JOIN_EXPERIMENT](#JOIN_EXPERIMENT) to connect to an experiment.

### Request

| Type       | Data                           |
| ---------- | ------------------------------ |
| `ADD_NOTE` | [Note](./Data-Types#note) JSON |

### Response

| Type       | Data                                 |
| ---------- | ------------------------------------ |
| `ADD_NOTE` | [Success](./Data-Types#success) JSON |

<br>

## CHAT

### Description

Send a chat message to all or a single participant in the experiment the experimenter is currently connected to.
Use [CREATE_EXPERIMENT](#CREATE_EXPERIMENT) or [JOIN_EXPERIMENT](#JOIN_EXPERIMENT) to connect to an experiment.

### Request

| Type   | Data                                         |
| ------ | -------------------------------------------- |
| `CHAT` | [ChatMessage](./Data-Types#chatmessage) JSON |

-   `author` must be `experimenter`

### Response

| Type   | Data                                 |
| ------ | ------------------------------------ |
| `CHAT` | [Success](./Data-Types#success) JSON |

<br>

## KICK_PARTICIPANT

### Description

Kick a participant in the current experiment.
Use [CREATE_EXPERIMENT](#CREATE_EXPERIMENT) or [JOIN_EXPERIMENT](#JOIN_EXPERIMENT) to connect to an experiment.

### Request

| Type               | Data                                         |
| ------------------ | -------------------------------------------- |
| `KICK_PARTICIPANT` | [KickRequest](./Data-Types#kickrequest) JSON |

### Response

| Type               | Data                                 |
| ------------------ | ------------------------------------ |
| `KICK_PARTICIPANT` | [Success](./Data-Types#success) JSON |

<br>

## BAN_PARTICIPANT

### Description

Ban a participant in the current experiment.
Use [CREATE_EXPERIMENT](#CREATE_EXPERIMENT) or [JOIN_EXPERIMENT](#JOIN_EXPERIMENT) to connect to an experiment.

### Request

| Type              | Data                                         |
| ----------------- | -------------------------------------------- |
| `BAN_PARTICIPANT` | [KickRequest](./Data-Types#kickrequest) JSON |

### Response

| Type              | Data                                 |
| ----------------- | ------------------------------------ |
| `BAN_PARTICIPANT` | [Success](./Data-Types#success) JSON |

<br>

## MUTE

### Description

Set the muted state for a participant in the current experiment.
Use [CREATE_EXPERIMENT](#CREATE_EXPERIMENT) or [JOIN_EXPERIMENT](#JOIN_EXPERIMENT) to connect to an experiment.

### Request

| Type   | Data                                         |
| ------ | -------------------------------------------- |
| `MUTE` | [MuteRequest](./Data-Types#muterequest) JSON |

### Response

| Type   | Data                                 |
| ------ | ------------------------------------ |
| `MUTE` | [Success](./Data-Types#success) JSON |

<br>

## SET_FILTERS

### Description

Modify the filters for a participant in the current experiment. See [SetFiltersRequest](./Data-Types#setfiltersrequest) for details about the request contents.

A `SUCCESS` message is send to the caller and `SESSION_CHANGE` to all experimenters connected to the hub.

### Request

| Type          | Data                                                     |
| ------------- | -------------------------------------------------------- |
| `SET_FILTERS` | [SetFiltersRequest](./Data-Types#setfiltersrequest) JSON |

### Response

| Type             | Data                                 |
| ---------------- | ------------------------------------ |
| `SET_FILTERS`    | [Success](./Data-Types#success) JSON |
| `SESSION_CHANGE` | [Session](./Data-Types#session) JSON |

<br>

## SET_GROUP_FILTERS

### Description

Modify the group filters for the experiment. See [SetGroupFiltersRequest](./Data-Types#setgroupfiltersrequest) for details about the request contents.

A `SUCCESS` message is send to the caller and `SESSION_CHANGE` to all experimenters connected to the hub.

### Request

| Type                | Data                                                     |
| ------------------- | -------------------------------------------------------- |
| `SET_GROUP_FILTERS` | [SetGroupFiltersRequest](./Data-Types#setgroupfiltersrequest) JSON |

### Response

| Type               | Data                                 |
| ------------------ | ------------------------------------ |
| `SET_GROUP_FILTERS`| [Success](./Data-Types#success) JSON |
| `SESSION_CHANGE`   | [Session](./Data-Types#session) JSON |

<br>

## GET_FILTERS_DATA_SEND_TO_PARTICIPANT

### Description

Sends a message to the participants or only a specific participant. The server collects all statuses for the requested filter (match filter name, channel and id)

If you want to receive data from a filter, the filter itself needs to implement the `get_filter_data` method.

### Request

| Type   | Data                             |
| ------ | -------------------------------- |
| `GET_FILTERS_DATA_SEND_TO_PARTICIPANT` | [GetFiltersDataSendToParticipantRequest](./Data-Types#getfiltersdatasendtoparticipantrequest) JSON |

### Response

| Type    | Data                           |
| ------- | ------------------------------ |
| `FILTERS_DATA` | dict of \[str, [FiltersData](./Data-Types#filtersdata)\] JSON |

<br>

## GET_FILTERS_CONFIG

### Description

This API call gets all the filters configurations which means how dynamic filters are implemented in frontend. It retuns an object of Filter arrays

### Request

| Type   | Data                             |
| ------ | -------------------------------- |
| `GET_FILTERS_CONFIG` | {} |

### Response

| Type    | Data                           |
| ------- | ------------------------------ |
| `FILTERS_CONFIG` | [FilterConfigDict](./Data-Types#filterconfig) |

<br>

# Participant

## CHAT

### Description

Send a chat message to the experimenters connected to the experiment the participant is part of.

### Request

| Type   | Data                                         |
| ------ | -------------------------------------------- |
| `CHAT` | [ChatMessage](./Data-Types#chatmessage) JSON |

-   `target` must be `experimenter`
-   `author` must be the participant ID

### Response

| Type   | Data                                 |
| ------ | ------------------------------------ |
| `CHAT` | [Success](./Data-Types#success) JSON |

<br>
