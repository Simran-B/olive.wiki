Before reading, keep in mind that Olive is still in rapid development, therefore this page may not be accurate by the time you read this.

Also, this page itself still has a lot of things to be written, so watch this space.

# About the OVE project file

This is a standard, XML v.1.0 file that represents a project file that can be written and read by the [Olive Video Editor](https://github.com/olive-editor/).

The project data are contained within a single `<project>` XML element which houses all the links to the media files and all the sequence data, and other project data.

This file has a MIME type of `org.olivevideoeditor.Olive`.

# XML Elements

## &lt;project&gt;
__Attributes__

None

__Contents__

This element contains all the project data as its child elements.

### &lt;version&gt;
__Attributes__

None

__Contents__

The version of Olive that the file was saved with in the form of an integer. To be precise, this number is the version of the Olive file specification that the Olive editor works with.

Its value denotes the date of the specification, for example `190201` means the file is using the specification last modified on February 1st, 2019 (2019-02-01).

If the project is opened in a newer version of Olive that has a differing number than what the project file contains, it will warn the user about compatibility.

This value corresponds to [kSaveVersion](https://github.com/olive-editor/olive/blob/456ae63efcb28290ca7dd4dcc03f2449cf3c2620/io/config.h#L40), currently `190219`.

### &lt;url&gt;
__Attributes__

None

__Contents__

A string containing the path to the project file. This path is usually an absolute path to the project.

### &lt;folders&gt;
__Attributes__

None

__Contents__

This element contains the Olive folder definitions. Each folder is defined as child element `<folder>`:

#### &lt;folder&gt;
__Attributes__

| Parameter  | Description                                |
| ---------- | ------------------------------------------ |
| **name**   | The name of the Olive folder.              |
| **id**     | A number by which to refer to this folder. |
| **parent** | The `id` of the parent folder. If this folder isn't contained within another folder, this should be set to "0". |

__Contents__

None

### &lt;media&gt;
__Attributes__

None

__Contents__

This contains the data for the media files used in the project file. Each media file is contained within a child element `<footage>`:

#### &lt;footage&gt;
__Attributes__

| Parameter       | Description                                 |
| --------------- | ------------------------------------------- |
| **id**          | A number by which to refer to this footage. |
| **folder**      | The `id` of the parent folder. If it has no parent folder, this should be "0".|
| **name**        | The name of the footage. |
| **url**         | The path to the file, relative to the project path. |
| **duration**    | The length of the footage, in microseconds. |
| **using_inout** | Whether or not the project uses in/out points. |
| **in**          | Where in the footage should the in point be placed. |
| **out**         | Where in the footage should the out point be placed. |
| **speed**       | Speed factor, where "1.0" or "1" means 100% speed. |
| **alphapremul** | Whether or not the alpha channel is premultiplied. |
| **startnumber** | If this is not "0", this indicates an image sequence. |
| **proxy**       | Whether or not this footage uses a proxy clip. |
| **proxypath**   | If `proxy` is "1" (for true), this is the path to the proxy clip, relative to the project path. |

__Contents__

A `<video>` and/or `<audio>` element, describing the footage's metadata.

##### &lt;video&gt;
__Attributes__

| Parameter       | Description                                 |
| --------------- | ------------------------------------------- |
| **id**          | A number by which to refer this video element. |
| **width**       | The width, or X dimensions of the video element. |
| **height**      | The height, or Y dimensions of the video element. |
| **framerate**   | The frame rate of the video, as a float number. |
| **infinite**    | Whether or not the video is "looped" for a certain amount of time. |

__Contents__

None

##### &lt;audio&gt;
__Attributes__

| Parameter       | Description                                 |
| --------------- | ------------------------------------------- |
| **id**          | A number by which to refer this audio element. |
| **channels**    | How many channels the audio element has. ("1" for mono, "2" for stereo, and so on.) |
| **layout**      | Should be "3" for stereo audio, and "4" for mono audio. |
| **frequency**   | The audio's sampling rate. |

<!-- layout might be based off this https://ffmpeg.org/doxygen/2.3/channel__layout_8h_source.html#l00049, "3" is front left+front right, "4" is center -->

__Contents__

None

### &lt;sequences&gt;
__Attributes__

(to be written)

__Contents__

(to be written)