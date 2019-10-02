When ARViz User Interface starts, the marker detector module is active. This module is used to find the ArUco pattern and set the system coordinates.

The process that makes this possible is based on the [Microsoft MixedRealityToolkit SpectatorView](https://github.com/microsoft/MixedRealityToolkit/tree/master/SpectatorViewPlugin) project.

In ARViz Unity project, this code is placed in `Assets - ARViz - Scripts - Marker_Detector` folder, and the main script `MarkerDetectionHololens.cs` runs when ARViz starts. This script is included into the `MarkerDetectorManager` prefab, so the user just have to include such a prefab on the scene and the detection mechanism will work.

In order to make it possible for HoloLens to perform the image processing necessary for ArUcos detection, it is required to place OpenCV DLLs into `Plugins`folder. In [Microsoft MixedRealityToolkit](https://github.com/microsoft/MixedRealityToolkit/tree/master/SpectatorViewPlugin) is explained how to generate these required DLLs, but it is also possible to get them from this [repo](https://github.com/dvargasfr/artifacts/tree/master/ArUCO_HoloLens).