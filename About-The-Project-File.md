Before reading, keep in mind that Olive is still in rapid development, therefore this page may not be accurate by the time you read this.

Also, this page itself still has a lot of things to be written, so watch this space.

# About the OVE project file

This is a standard, XML v.1.0 file that represents a project file written and read by the [Olive Video Editor](https://github.com/olive-editor/).

The project data are contained within a single `<project>` XML element which houses all the links to the media files and all the sequence data, and other project data.

This file has a MIME type of `org.olivevideoeditor.Olive`.

# XML Elements

## &lt;project&gt;
__Atrributes__

None

__Contents__

This element contains all the project data as its child elements.

### &lt;version&gt;
__Atrributes__

None

__Contents__

The version of Olive that the file was saved with in the form of an integer. To be precise, this number is the version of the Olive file specification that the Olive editor works with.

Its value denotes the date of the specification, for example `190201` means the file is using the specification last modified on February 1st, 2019 (2019-02-01).

If the project is opened in a newer version of Olive that has a differing number than what the project file contains, it will warn the user about compatibility.

This value corresponds to [kSaveVersion](https://github.com/olive-editor/olive/blob/456ae63efcb28290ca7dd4dcc03f2449cf3c2620/io/config.h#L40), currently `190219`.

### &lt;url&gt;
__Atrributes__

None

__Contents__

A string containing the path to the project file. This path is usually an absolute path to the project.

### &lt;folders&gt;
__Atrributes__

(to be written)

__Contents__

(to be written)

### &lt;media&gt;
__Atrributes__

(to be written)

__Contents__

(to be written)

### &lt;sequences&gt;
__Atrributes__

(to be written)

__Contents__

(to be written)