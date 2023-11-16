This page outlines what filters are and how you can implement a custom filter.

# Contents

-   [Filter Definition & Capabilities](#filter-definition--capabilities)
    -   [Capabilities](#capabilities)
    -   [Pipeline](#pipeline)
-   [Filter Class](#filter-class)
-   [Implementing a Filter](./implementing-a-filter)
    -   [Steps to Implement a Filter](#steps-to-implement-a-filter)
        -   [Adding the Filter](#adding-the-filter)
        -   [Custom Config](#custom-config)
        -   [Additions to the Filter API](#additions-to-the-filter-api)
    -   [Simple Filter](#simple-filter)
    -   [Group Filter](#group-filter)
    -   [Accessing other Filters](#accessing-other-filters)
    -   [Further Examples](#further-examples)

<br>

# Filter Definition & Capabilities

Filters are audio or video manipulators and / or analyzers. They extend the abstract Filter class and implement its `process` function, which receives each frame transmitted by a client. Filters are initiated according to the [Filter](./Data-Types#filter) in [Participant Data](./Data-Types#participant).

## Capabilities

A single filter can:

-   Edit and or analyze audio or video
    -   A filter is either a audio or video filter. When a filter concept requires audio and video input, two filters are required. This can be as simple as one filter buffering the frames and the other filter simply using the buffer. See [Accessing other Filters](#accessing-other-filters) for this example
    -   The modification and analysis is not limited in any specific way. It can e.g. include ML, libraries like OpenFace, ...
-   Store data
    -   E.g. frame counter, analysis results, frame buffer, ...
-   Access data from other filters
-   Use the FilterAPI to access data and functionality from any other part of the server, including:
    -   Sending data to the client
    -   _Other, not yet implemented functionality can include:_ accessing and modifying session data, interacting with users (kicking, banning, muting, chatting, ...) or experiments (creating, starting, stopping, ...)

## Pipeline

Each frame received by the participant is passed through the filter pipeline. The pipeline then executes the filters in order, so the next filter always receives the output frame from the previous filter. Therefore, the order in which filters are configured can have an impact on the output. Finally, the final output frame is returned and distributed to the clients.

[Simplified Filter Pipeline](./images/FilterPipelineSimplified.svg)

![Simplified Filter Pipeline](./images/FilterPipelineSimplified.svg)

In case the track is muted, only filters with the `run_if_muted` variable set to `True` are executed. This saves resources, as filters only modifying the frame have no effect on the muted frame and can therefore be skipped. However, analysis on the input frame is still possible.

[Detailed Filter Pipeline](./images/FilterPipelineDetailed.svg)

![Detailed Filter Pipeline](./images/FilterPipelineDetailed.svg)

<br>

# Filter Class

Each filter must extend the `Filter` class located in `backend/filters/filter.py`.

This base class provides basic functionality, only the process and the name methods are to be implemented. However, some methods are intended to be overwritten for more extensive filters.

The following list gives a short overview over important functions. Please take a look at the code documentation for more details.

-   `audio_track_handler` and `video_track_handler` variables: `TrackHandler`s for the stream a Filter is part of. If the filter is used for video tracks, it is handled by `video_track_handler`, otherwise `audio_track_handler`. Both can be used for direct access to other audio or video filters for the same stream / user.
-   `run_if_muted` variable: bool indicating if `TrackHandler` should execute this filter even if the track is muted. Default `False`.
-   `async set_config(config: FilterDict) -> None`: setter for config, called if a [SET_FILTERS](./Backend-API#setfilters) request updates an existing filter (same `id` and `type`). Can be overwritten in case the filter should react to config changes
-   `async def complete_setup(self) -> None`: called after setup of all filters in the pipeline is complete. Can be used to access other filters (other filters may not be initialized when a filter is initialized itself) or complete asynchronous setup tasks
-   `async def cleanup(self) -> None`: cleanup function called if a filter is no longer needed. If the filter created asyncio Tasks, they should be stopped and awaited in `cleanup`.
-   `async def get_filter_data(self) -> None | FilterDataDict`: called via API. Returns the data of a filter, e.g. if a test has passed or interesting values that are interesting for a experimenter 
- `@staticmethod def name() -> str`: provide name of filter class
- `@staticmethod def id() -> str`: provide id of filter
- `@staticmethod def filter_type() -> str`: provide type of the filter (e.g. TEST or SESSION)
- `@staticmethod def channel() -> str`: provide channel of filter (video, audio or both)
- `@staticmethod def default_config() -> dict`: provide the default config (by default: empty dictionary)
-   `async def process(self, original: VideoFrame | AudioFrame, ndarray: numpy.ndarray) -> numpy.ndarray`: process incoming audio or video frames, depending on the type. It receives the original input frame for reference and meta data and a parsed numpy ndarray. The TrackHandler parses the input frame into a ndarray for easy access in the filters and passes it through the pipeline.
- `@staticmethod def validate_dict(data) -> TypeGuard[FilterDict]:` validate if data is of type `FilterDict`, or, in special cases, a subclass of `FilterDict`

<br>

# Filter Architecture (Dynamic Filters)

Please make sure to add all required functions to a Filter Class as described in [Implementing a Filter](#Implementing-a-Filter).

The filters configurations are automatically fetched and stored in a JSON object. The frotend can request the JSON via an API call [GET_FILTERS_CONFIG](./Backend-API#get_filters_config). The steps are as following:

1. Start Backend
2. Create new experiment
3. Filter Data is fetched via API
4. In backend: It creates the filter_data JSON with two sub-fields (SESSION and TEST) and returns the data
5. In detail: It loops over all Filter Subclasses
	1. checks of what type the filter is -> SESSION, TEST or NONE
		1. NONE -> ignored
		2. TEST/SESSION -> adds filter to specific field
	2. gets the filter_json of each filter by collecting the required values from each filter
	3. validates if filter_json is correct
5. Experimenter can add new participants with dynamic filters

The filter_data JSON looks like:
```JSON
{
  "TEST": [],
  "SESSION": [
	  {
		  "name": "ROTATION",
		  "id": "rotation",
		  "channel": "video",
		  "groupFilter": false,
		  "config": {
			  "direction": {
				  "defaultValue": ["clockwise", "anti-clockwise"], --> rendered as dropdown list
				  "value": "clockwise",
				  "requiresOtherFilter": false
			  },
			  "angle": {
				  "min": 1,
				  "max": 180,
				  "step": 1,
				  "value": 45,
				  "defaultValue": 45 --> rendered as input value
			  }
		  }
	  }
  ]
}	
```
