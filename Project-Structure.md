The Unity project main structure is the following:

- Assets
    - ARViz
        - Audio
        - Materials
        - Plugins
        - Prefabs
        - Scenes
        - Scripts
        - Textures
    - HoloToolkit
        - ...
    - ...

## ARViz sub-folders
### Audio folder
The `Audio` file here is used from Marker_Detector component as a signal to identify when the system recognizes the calibration pattern (ArUco markers).

### Material folder
`Material` files here are used for some objects design.

### Plugins folder
This folder should include the binary files generated on the ROS2-for-UWP compilation process (see [Pre-requisites & installation](https://github.com/IntelligentRoboticsLabs/ARViz/wiki/Installation)).

This folder should also include the OpenCV DLL files that allow HoloLens to detect ArUco patterns.

### Prefabs folder
`Prefabs` files here are used for some objects design.

### Scenes folder
Several `Scene` files created to form different scenarios.

### Scripts folder
`Script` files here are used to manage and program every behavior. They are organized in different sub-folders corresponding to the scene in which they are used.

### Textures folder
Texture files here are images used to apply different textures to some objects. Here is also present a `Markers` subfolder containing several ArUco generated images.
