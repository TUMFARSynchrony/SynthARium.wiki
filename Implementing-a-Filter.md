-   [Steps to Implement a Filter](#steps-to-implement-a-filter)
    -   [Namine your Filter](#naming-your-filter)
    -   [Filter Configuration](#filter-configuration)
    -   [Custom Config](#custom-config)
    -   [Additions to the Filter API](#additions-to-the-filter-api)
-   [Troubleshooting FAQ](#troubleshooting-faq)
-   [Examples](#examples)
    -   [Simple Filter](#simple-filter)
    -   [Group Filter](#group-filter)
    -   [Accessing other Filters](#accessing-other-filters)
    -   [Further Examples](#further-examples)

Please make sure to **always** test changes & additions. Both with multiprocessing enabled and disabled, as filters are potentially executed on a subprocess.

A template filter is included in the filter folder. This is a basic filter which can be easily adapted to your needs.

## Steps to Implement a Filter

This section outlines 7 steps for how to implement a custom filter depending on your intended filter functionality. Some steps are added to ensure a good project structure.

1. In `backend/filters`, copy and paste the template folder to create a new filter module (folder with `__init__.py`). Choose a descriptive and unique name for your filter, not yet being used by other filters. Rename the folder to this name, the name convention should be lowercase and underscore separated if multiple words. 
Note: If not using the template to create a new folder, make sure to extend `Filter` to implement a custom Filter (i.e. from filters import Filter).

### Naming your Filter

2. Rename the .py file to what you intend your filter to do. The naming convention is that it describes ‘*process*_*channel*_filter.py’ where: <br>
&emsp; `process`: is the task the filter is supposed to perform. <br>
&emsp; `channel`:  is if it performs the task on audio, video, or both channels. If a filter does more than one task, chain the various processes it performs. For example: “display_speaking_time_audio_filter.py”. In this case, even if the objective of the filter is to display the speaking time, the main way speaking time is derived is from the audio and not the video so *audio* is specified. <br>
3. Change the filter class name to your filter name in camel case (i.e. TemplateFilter - no spaces and the first letter of each word is capitalized). Filters should be in the filters directory. 
4. Import the filter class implemented in step 0 in `backend/filters/*new_module*/__init__.py`, e.g. `from .new_file_name import NewFilterClass`

### Filter Configuration
5. Before implementing your filter in ‘process’,   some required changes are needed in the `name`, `type`, `channel`, and `default_config` static functions. <br>
&emsp; `name`: change this function to return a unique name of your filter as it will appear in the frontend. The name needs to be unique as it is used to identify the filter in the backend. The naming convention is to have it be all caps without spaces. <br>
&emsp; `type` : change this to either SESSION or TEST or NONE. A SESSION filter enables the filter both during the lobby room and the main experiment page once the experiment is started. (most likely you are implementing a SESSION filter). A TEST filter is a filter that only runs during the lobby page (i.e. if you want to implement a pre-experiment filter that detects if the participant is wearing glasses or not - this feature can be extended from the glasses_detection_filter as shown in the demo in the development branch).
&emsp; `channel`: change the `channel` attribute to either “video”, “audio”, or “both” depending on which channel (or trackhandler) your filter will be processing to analyze/manipulate the stream of. <br>
&emsp; `default_config`: If your filter needs to have some parameters/options/or inputs when applying it to a participant, you have the option of creating input fields through this config. Currently we offer a drop down selection of strings and a number/integer text input. After linking and defining the default configs here, the font end elements will automatically be created. This function is also responsible for sending the whole filter structure (i.e. name, type, groupFilter, channel, config) to be displayed and included in the front end. <br>  

6. Import the filter class implemented in step 2 in `backend/filters/__init__.py` e.g. place `from .new_file_name import NewFilterClass`  after where all other subclasses of filter are imported in this __init__.py file.
7. Celebrate! You have just added a filter you can use in experiments to the experimental-hub! You can now implement your filters logic in the process which modifies or analyzes the ndarray. Don’t see your filter in the frontend? Please see the troubleshooting FAQ below. Would you like to make a contribution of your filter to the main branch, please see our [guidelines](https://github.com/TUMFARSynchrony/experimental-hub/blob/main/CONTRIBUTING.md).

### Custom Config

If the experimenter wants to dynamically change values of a filter from the frontend when applying a filter to a participant, optional variables can be set in the `default_config`to dynamically add a string dropdown or integer text field. If no inputs are required for your filter, skip this section.

Adding dynamic variables:

In the `default_config` method, there are two option of dynamic values:
- Dropdown List: this includes several pre-determined values in an array. This type needs a defaultValue (an array of options), a value (one value of defaultValue array) and requiresOtherFilter (boolean, required to handle filter dependencies)
- Number Input: a number requires a min and max value, the number step (can be also decimal), value and a defaultValue (the values need to be a number)

For each type of dynamically added inputs to the frontend, all fields are required and need to be there. The `validate_filter_json` will check if all fields are correct and will throw an error if not.

For an example, take a look at the `RotationFilter` in `backend/filters/rotate/rotate_filter.py`.

### Additions to the Filter API

If the filter requires access to data or functionality not yet provided by the FilterAPI, the Filter API must be extended.

The filter API is also required if a filter wants to access filters from other tracks, since their TrackHandler may run on a separate subprocess. We are working on documentation about how multiprocessing is handled by the server, in the meantime, please consult our backend architecture.

1. Define new abstract function in `FilterSubprocessAPI` at `backend/modules/filter_api_interface.py`
2. Implement function in `FilterAPI` at `backend/modules/filter_api.py`, which handles the requests on the main process with direct access to the data
3. Implement function in `FilterSubprocessAPI` at `backend/modules/filter_subprocess_api.py`, which is used if multiprocessing is enabled
    - `FilterSubprocessAPI` sends the requests to the main process, where a `FilterSubprocessReceiver` must handle the requests. So also handle the command in `FilterSubprocessReceiver` at `backend/modules/filter_subprocess_receiver.py`.
    - Please take a look at the code documentation and the [Backend Architecture](./Backend-Architecture.md) before

## Troubleshooting FAQ

Q: My filter didn’t show up in the drop down when I went to add it to a participant!

A: 

Q: Adding my filter crashes/freezes the participant stream.

A: Unfortunately there is some error in the newly implemented filter logic. If you would like some help debugging your filter, you can use the logging library to confirm the code is working as expected. To print to the console, you can add self._logger.info(“PRINT ME!”) to your code. 

Q: My filter runs with too much latency! What can I do about it?

A: Everything that runs in the asynchronous process() method gets executed for every frame/ndarray. Reducing unnecessary variable instantiations, print functions to the console, or to the image, are a few simple ways you can try and optimize your code and minimize lag. However, some filters simply demand high computational load, especially if required to send frames back and to another program through either ZMQ (like for our adapted OpenFace filter) or Spout (Like to communicate to Touch Designer or Unity on Windows). Other than the obvious of using a more powerful computer, we will link some reports about methods we used that could potentially inspire a solution for your needs (todo: link Norma’s and Aykut’s thesis). It could also be a network connection (TODO: link to latency test tool)

# Examples
## Simple Filter

A simple filter does not need to access outside data, including other filters. It simply processes the frames it receives without additional data.

As an example, we will take a filter adding a simple text to a video track using opencv.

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
    def channel(self) -> str:
        return "video"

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

## Group Filters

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
    def channel(self) -> str:
        return "audio"

    async def process(self, _, ndarray: numpy.ndarray) -> numpy.ndarray:
        # Add frame to buffer:
        self.frame_buffer.append(ndarray)
        # Return unmodified frame:
        return ndarray
```

To access this buffer filter, the second filter needs to know its id. Therefore we need to add a variable to its config, lets call it `buffer`.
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
    def channel(self) -> str:
        return "video"

    @staticmethod
    def default_config(self) -> dict:
        return {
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
