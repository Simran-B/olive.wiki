# Common
### Frame
A single image.
### Sequence
A series of still frames.
### Directed Acyclic Graph (DAG)
An internal software-specific model defining the structure of stored variables and entities within the application. Contains a flow chart-like description of entities at the software model level. Does not loop back upon itself, hence "acyclic".
## Pixel / Colour Management
### Display
Describes the display colorimetry that a particular window / GUI component is being displayed on.
### View
A particular rendering of the internal data or colour representation, designed for the display chosen above.
### Look
A creative / aesthetic twist on the view above.
## Editorial / Post Production
### Conform
The process of collecting, assembling, and ordering images from a list.
### Offline
In editorial / post production terminology, a lower quality version of the internal data that reasonably approximates how the data will look when rendered for final. Trade offs are made to accommodate realtime interaction needs over highest possible quality. This is opposite to the terminology laid out by rendering engines, where offline indicates highest, non-realtime quality.
### Online
In editorial / post production terminology, the highest possible quality version of the internal data. Trade offs are made to accommodate the highest possible quality over realtime design needs. This is opposite to the terminology laid out by rendering engines, where online indicates a lower quality, realtime quality approximation.
# Internal Software Architecture - Directed Acyclic Graph
### Edge
Edges describe the flows between Vertices in the DAG
### Vertex
A single entity at the software model level.
# Graphical User Interface
## Panel
A specific representation of the internal software model data, according to a specific need.
### Flow Panel
Audience-facing graphical representation of relevant attributes of the internal DAG structure. Contains all lower-level exposed DAG elements. Primary view purpose is to reveal a topographical high-level view of flows between software entities.
#### Pipe
A UI element in the Flow View which shows how information flows between two Nodes
#### Node
A UI element in the Flow View which represents a singular entity.
### Timeline Panel
Audience-facing graphical representation of relevant DAG vertices. Contains Channels and Strips. Primary view purpose is to reveal temporal relationships between Strips and Channels.
#### Strip
Graphical representation of an interactive element in the Timeline. It can be manipulated along time left and right, as well as changed in length, and other such interactive needs.
#### Channel
Graphical representation of a single track upon which strips can be placed and manipulated.
### Display Panel
Visual output of imagery.