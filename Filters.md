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
-   `async def get_filter_data(self) -> None | FilterDataDict`: called via API. Returns the data of a filter, e.g. if a test has passed or interesting values that are interesting for a experimenter 
- `@staticmethod def name() -> str`: provide name of filter class
- `@staticmethod def id() -> str`: provide id of filter
- `@staticmethod def filter_type() -> str`: provide type of the filter (e.g. TEST or SESSION)
-   `async def process(self, original: VideoFrame | AudioFrame, ndarray: numpy.ndarray) -> numpy.ndarray`: process incoming audio or video frames, depending on the type. It receives the original input frame for reference and meta data and a parsed numpy ndarray. The TrackHandler parses the input frame into a ndarray for easy access in the filters and passes it through the pipeline.
- `@staticmethod def validate_dict(data) -> TypeGuard[FilterDict]:` validate if data is of type `FilterDict`, or, in special cases, a subclass of `FilterDict`
- `@staticmethod @abstractmethod def get_filter_json(self) -> dict[str, Any]`: called from the hub when the backend is started. Creates the filter_data.json in the frotend. Each filter returns its own data_json.
- `def validate_filter_json(filter_json) -> bool`: checks if the data object from the previous method was correct. Please check (TODO: insert correct forwarding)

<br>

# Filter Architecture (Dynamic Filters)

Please make sure to add all required functions to a Filter Class as described in [Implementing a Filter](#Implementing-a-Filter).

When the Backend is started, all filters are assembled to one JSON file and saved in the frontend folder. This is done by the following steps:

1. Backend starts
2. It creates the filter_data JSON with two sub-fields (SESSION and TEST)
3. It loops over all Filter Subclasses
	1. checks of what type the filter is -> SESSION, TEST or NONE
		1. NONE -> ignores
		2. TEST/SESSION -> adds filter to specific field
	2. gets the filter_json of each filter
	3. validates if filter_json is correct
4. Saves filter_data JSON in frontend folder in src/filters_data.json

The filter_data JSON then looks like:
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

<br>

# Implementing a Filter

Please make sure to **always** test changes & additions. Both with multiprocessing enabled and disabled, as filters are potentially executed on a subprocess.

A template filter is included in the filter folder. This is a basic filter which can be easily adapted to your needs.

## Steps to Implement a Filter

This section outlines how to implement a custom filter. Simple filters (as defined in [Simple Filter](#simple-filter)) may only need to follow the instructions in the [Adding the Filter](#adding-the-filter) section. Some steps are added to ensure a good project structure.

### Adding the Filter

0. Create a new module (folder with `__init__.py`) in `backend/filters` named after the purpose of the new filter. 
1. Extend `Filter` to implement custom Filter. Filters should be in the filters package. See sections bellow for examples. For the name method, pick a name that is not yet being used by other filters.
2. Import the filter class implemented in step 1 in `backent/filters/new_module/__init__.py`, e.g. `from .new_file_name import NewFilterClass`
3. Import the filter class implemented in step 1 in `backend/filters/__init__.py`. Import the filter class in place where all other subclasses of filter are imported.
4. To add the filter to the frontend, please start the backend

### Custom Config

If the experimenter wants to dynamically change values of a filter, the filter requires optional variables. If not, skip this section.

Adding dynamic variables:

In the `get_filter_json` method edit the config part of the filter. There are two option of dynamic values:
- Dropdown List: this includes several pre-determined values in an array. This type needs a defaultValue (an array of options), a value (one value of defaultValue array) and requiresOtherFilter (boolean, required to handle filter dependencies)
- Number Input: a number requires a min and max value, the number step (can be also decimal), value and a defaultValue (the values need to be a number)

All fields are required and need to be there. The `validate_filter_json` will check if all fields are correct and will throw an error if not.

For an example, take a look at the `RotationFilter` in `backend/filters/rotate/rotate_filter.py`.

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

	@staticmethod
    def filter_type(self) -> str:
        return "NONE"

	@staticmethod
    def get_filter_json(self) -> object:
        name = self.name(self)
        id = name.lower()
        id = id.replace("_", "-")
        return {
            "name": name,
            "id": id,
            "channel": "video",
            "groupFilter": False,
            "config": {},
        }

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

We could extend this filter by adding a variable to the filter config which specify the position, size and contents of the text. This variable can then be dynamically configured by the experimenter.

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

	@staticmethod
    def filter_type(self) -> str:
        return "SESSION"

	@staticmethod
    def get_filter_json(self) -> object:
        name = self.name(self)
        id = name.lower()
        id = id.replace("_", "-")
        return {
            "name": name,
            "id": id,
            "channel": "video",
            "groupFilter": False,
            "config": {},
        }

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
        buffer_filter_id = self._config["config"]["filterId"]["value"]
        buffer_filter = self.video_track_handler.filters[buffer_filter_id]
        self._frame_buffer = buffer_filter

    @staticmethod
    def name(self) -> str:
        return "ANOTHER"

	@staticmethod
    def filter_type(self) -> str:
        return "SESSION"

	@staticmethod
    def get_filter_json(self) -> object:
        name = self.name(self)
        id = name.lower()
        id = id.replace("_", "-")
        return {
            "name": name,
            "id": id,
            "channel": "video",
            "groupFilter": False,
            "config": {
                "filterId": {
                    "defaultValue": ["buffer"],
                    "value": "buffer", # <-- this will be later replaced by the frontend with the correct id
                    "requiresOtherFilter": True
                },
            },
        }

    async def process(self, original: VideoFrame, ndarray: numpy.ndarray) -> numpy.ndarray:

        # Execute algorithm that requires the data from the other filter using
        foo(frame_buffer=self._frame_buffer)

        return ndarray
```

## Further Examples

Further examples can be found in the filters module. These include:

-   `EdgeOutlineFilter`: Edge outline using opencv canny edge detector algorithm ([wiki](http://en.wikipedia.org/wiki/Canny_edge_detector))
-   `RotationFilter`: Rotates the video track by given direction and angle. The direction and angle can be set in the filter config.
-   `DelayFilter`: Artificially delays audio or video frames by a set amount. The delay can be set in the filter config.
-   `FilterAPITestFilter`: Filter intended to test the FilterAPI. Currently sends messages to the client every 300 frames (about 10 seconds, assuming 30fps)
-   `Mute Filters`: Muting users is done using classes extending Filter. They are not used inside the filter pipeline (for performance reasons), but could be.
- `AudioSpeakingTimeFilter`: counts the seconds a participant has spoken. In connection with `DisplaySpeakingTimeFilter` the seconds can be displayed on the canvas.
- `SimpleGlassesDetectionFilter`: detects if a participant wears glasses through computer vision. This runs only in the first 30 seconds, since it adds a huge coputational overhead