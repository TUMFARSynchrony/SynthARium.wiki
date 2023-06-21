This page outlines what filters are and how you can implement a custom filter.

# Contents

-   [Filter Definition & Capabilities](#filter-definition--capabilities)
    -   [Capabilities](#capabilities)
    -   [Pipeline](#pipeline)
-   [Filter Class](#filter-class)
-   [Implementing a Filter](#implementing-a-filter)
    -   [Steps to Implement a Filter](#steps-to-implement-a-filter)
        -   [Adding the Filter](#adding-the-filter)
        -   [Custom Config](#custom-config)
        -   [Additions to the Filter API](#additions-to-the-filter-api)
    -   [Simple Filter](#simple-filter)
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
- `@staticmethod def name() -> str`: provide name of filter class
-   `async def process(self, original: VideoFrame | AudioFrame, ndarray: numpy.ndarray) -> numpy.ndarray`: process incoming audio or video frames, depending on the type. It receives the original input frame for reference and meta data and a parsed numpy ndarray. The TrackHandler parses the input frame into a ndarray for easy access in the filters and passes it through the pipeline.
- `@staticmethod def validate_dict(data) -> TypeGuard[FilterDict]:` validate if data is of type `FilterDict`, or, in special cases, a subclass of `FilterDict`

<br>

# Implementing a Filter

Please make sure to **always** test changes & additions. Both with multiprocessing enabled and disabled, as filters are potentially executed on a subprocess.

## Steps to Implement a Filter

This section outlines how to implement a custom filter. Simple filters (as defined in [Simple Filter](#simple-filter)) may only need to follow the instructions in the [Adding the Filter](#adding-the-filter) section. Some steps are added to ensure a good project structure.

### Adding the Filter

0. Create a new module (folder with `__init__.py`) in `backend/filters` named after the purpose of the new filter. 
1. Extend `Filter` to implement custom Filter. Filters should be in the filters package. See sections bellow for examples. For the name method, pick a name that is not yet being used by other filters.
2. Import the filter class implemented in step 1 in `backent/filters/new_module/__init__.py`, e.g. `from .new_file_name import NewFilterClass`
3. Import the filter class implemented in step 1 in `backend/filters/__init__.py`. Import the filter class in place where all other subclasses of filter are imported.
4. To add the filter to the frontend, import the filter in `frontend/filters.json` as well as in `frontend/ParticipantDataModel/ParticipantDataModal.js` in `handleFilterSelect`

### Custom Config

If the filter required optional variables, it requires a custom config ([TypedDict](https://docs.python.org/3/library/typing.html#typing.TypedDict)). If not, skip this section.

Adding a custom config [TypedDict](https://docs.python.org/3/library/typing.html#typing.TypedDict) with additional variables (based on the basic [Filter](./Data-Types#filter)
dict):

1. Add a new file with a TypedDict based on [Filter](./Data-Types#filter) to `backend/filters/new_module`. Custom configs may not remove or modify variables in the base filter config.
2. Add a `validate_dict(data) -> TypeGuard[NewTypedDict]:` to the previously implemented filter class that checks if the new dictionary is valid.
2. Add the new TypedDict to the [Data Types Wiki](./Data-Types), possibly bellow the [Filter](./Data-Types#filter) section.

For an example, take a look at the `DelayFilter` in `backend/filters/delay/delay_filter.py` and its config type `DelayFilterDict` in `backend/filters/delay/delay_filter_dict.py`.

### Additions to the Filter API

If the filter requires access to data or functionality not yet provided by the FilterAPI, the Filter API must be extended.

The filter API is also required if a filter wants to access filters from other tracks, since their TrackHandler may run on a separate subprocess. Please make sure to understand how multiprocessing is handled by the server.

1. Define new abstract function in `FilterSubprocessAPI` at `backend/modules/filter_api_interface.py`
2. Implement function in `FilterAPI` at `backend/modules/filter_api.py`, which handles the requests on the main process with direct access to the data
3. Implement function in `FilterSubprocessAPI` at `backend/modules/filter_subprocess_api.py`, which is used if multiprocessing is enabled
    - `FilterSubprocessAPI` sends the requests to the main process, where a `FilterSubprocessReceiver` must handle the requests. So also handle the command in `FilterSubprocessReceiver` at `backend/modules/filter_subprocess_receiver.py`.
    - Please take a look at the code documentation and the [Backend Architecture](./Backend-Architecture.md) before

## Simple Filter

A simple filter does not need to access outside data, including other filters. It simply processes the frames it receives without additional data.

As an example, we will take at a filter adding a simple text to a video track using opencv.

```python
# ... Imports

class SimpleExampleFilter(Filter):
    """A simple example filter printing `Hello World` on a video Track."""

    @staticmethod
    def name(self) -> str:
        return "SIMPLE_FILTER"

    async def process(self, _, ndarray: numpy.ndarray) -> numpy.ndarray:
        # Parameters for cv2.putText
        origin = (50, 50)
        font = cv2.FONT_HERSHEY_SIMPLEX
        font_size = 1
        color = (0, 0, 0)

        # Put text on image
        ndarray = cv2.putText(ndarray, "Hello World", origin, font, font_size, color)

        # Return modified frame
        return ndarray
```

We could extend this filter by adding a variable to the filter config which specify the position, size and contents of the text.

## Accessing other Filters

Filters can access other filters using the `audio_track_handler` and `video_track_handler` variables of the `Filter` base class. The variables contain a reference to the audio and video `TrackHandler` respectively.

For this example, we will use a simple buffer filter that buffers the last n frames and another filter that will access the buffer.

```python
# ... Imports

class BufferFilter(Filter):
    """Filter saving the last 60 frames in `frame_buffer`."""

    frame_buffer: collections.deque

    def __init__(self, ...) -> None:
        super().__init__(...)
        self.frame_buffer = collections.deque(maxlen=60)
        # To run this filter in the muted state:
        self.run_if_muted = True

    @staticmethod
    def name(self) -> str:
        return "BUFFER"

    async def process(self, _, ndarray: numpy.ndarray) -> numpy.ndarray:
        # Add frame to buffer:
        self.frame_buffer.append(ndarray)
        # Return unmodified frame:
        return ndarray
```

To access this buffer filter, the second filter needs to know its id. Therefore we need to add a variable to its config, lets call it `buffer_filter_id`.
For this example we will assume that the buffer is a video buffer and neglect error handling.

```python
# ... Imports

class AnotherExampleFilter(Filter):
    """Filter accessing BufferFilter to execute a secret algorithm."""

    _frame_buffer: BufferFilter | None = None

    async def complete_setup(self) -> None:
        # Get frame buffer
        buffer_filter_id = self._config["buffer_filter_id"]
        buffer_filter = self.video_track_handler.filters[buffer_filter_id]
        self._frame_buffer = buffer_filter.frame_buffer

    @staticmethod
    def name(self) -> str:
        return "ANOTHER"

    async def process(self, original: VideoFrame, ndarray: numpy.ndarray) -> numpy.ndarray:

        # Execute algorithm that requires the data from the other filter using
        foo(frame_buffer=self._frame_buffer)

        return ndarray
```

## Further Examples

Further examples can be found in the filters module. These include:

-   `EdgeOutlineFilter`: Edge outline using opencv canny edge detector algorithm ([wiki](http://en.wikipedia.org/wiki/Canny_edge_detector))
-   `RotationFilter`: Rotates the video track.
-   `DelayFilter`: Artificially delays audio or video frames by a set amount. The delay can be set in the filter config.
-   `FilterAPITestFilter`: Filter intended to test the FilterAPI. Currently sends messages to the client every 300 frames (about 10 seconds, assuming 30fps)
-   Mute Filters: Muting users is donne using classes extending Filter. They are not used inside the filter pipeline (for performance reasons), but could be.
