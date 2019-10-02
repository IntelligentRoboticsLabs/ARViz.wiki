## Using ARViz User Interface

Some minimal prerequisites before running this app are required. For a correctly ARViz running, it is needed to place the robot in an init position, it means to place the robot in a known position respect to the world. It is also needed to place the ArUco pattern on the system coordinates origin.

When the app starts, the marker detector module is active. This module is used to find the ArUco pattern and set the system coordinates.

Once the calibration process is complete, the system displays robot information regarding to the inital robot position previously specified. The displaying consist of a set of spheric elements with panels that represents ROS/ROS2 topics and services.
These elements are displayed shaping a wheel. The user can interact with the wheel, rotating it (HoloLens tap-and-hold gesture on spheres) in order to explore and select every element displayed. Once an element is selected by the user (HoloLens air-tap gesture on topic/service panel), information about the message type of the selected topic/service is displayed in a new panel. Then, if this new panel type is selected (HoloLens air-tap gesture), ARViz starts to display the topic/service data representation over the world in a inmersive and spatially realistic way. At this moment the topics/services wheel compresses in a sphere that remains in the scene, and this sphere is used to go back to topics/services wheel (HoloLens air-tap gesture).

A demo of this user interface is shown in README section [AR UI - Topics and Types](https://github.com/IntelligentRoboticsLabs/ARViz#ar-ui---topics-and-types).

