Prefab subfolder contains some prefabs used on User Interface:

## Topic Ball

This prefab is used to represent each topic/service of the ROS2 system. It is composed of a sphere and two panels ('topic-panel' and 'type-panel').
- Sphere: Just a small, default sphere.
- Topic-panel: This panel is composed of a button and a text, and it is always visible. Once ARViz starts, this prefabs is instantiated for each topic and service, and its text component is edited according to the name of the topic/service. The button fills the whole panel, so every point on the panel is clickable. Clicking this panel makes type-panel visible or hidden.
- Type-panel: This panel is also composed of a button and a text, and it is not visible at start. When this panel becomes visible, ARViz represents it on a different color depending on whether this data type visualization is available or not. If the topic/service type visualization is avaliable, clicking on this panel will start data visualization.

(See data types available [here](https://github.com/IntelligentRoboticsLabs/ARViz/wiki/User-Interface-rendering-manager))

<p align="center"> 
<figure>
<img align="center" src="https://github.com/IntelligentRoboticsLabs/ARViz/blob/master/ARViz_ROS2/img/TopicBall_prefab_available.png" 
    alt="arviz_topicball_available_prefab_img">
<figcaption>Prefab representation for a topic/service whose data type visualization is available</figcaption>
</figure>
</p>

<p align="center"> 
<figure>
<img align="center" src="https://github.com/IntelligentRoboticsLabs/ARViz/blob/master/ARViz_ROS2/img/TopicBall_prefab_unavailable.png" 
    alt="arviz_topicball_unavailable_prefab_img">
<figcaption>Prefab representation for a topic/service whose data type visualization is not available</figcaption>
</figure>
</p>

## Topics Interaction Zone

This prefab is composed of a coloured sphere and some components, including an attached script `TopicsGroupBehaviour.cs`, which manages the whole behaviour of this prefab (see more about this script [here](https://github.com/IntelligentRoboticsLabs/ARViz/wiki/ARViz-Scripts)).

Roughly, this prefabs is used to represent an intuitive user interaction whit the system (topics/services elements, going forward, going back, etc).

<p align="center"> 
<figure>
<img align="center" src="https://github.com/IntelligentRoboticsLabs/ARViz/blob/master/ARViz_ROS2/img/InteractionZones_prefab.png" 
    alt="arviz_interactionzones_prefab_img">
<figcaption>TopicsInteractionZone prefab representation and its components</figcaption>
</figure>
</p>

## Pose Arrow

This prefab is composed of a quad with a Material of a red arrow image. It is used to easily instantiate a lot of them in PoseArray data visualization, managed by the `RendererPoseArray.cs`script (see more about this script [here](https://github.com/IntelligentRoboticsLabs/ARViz/wiki/ARViz-Scripts)).

<p align="center"> 
<figure>
<img src="https://github.com/IntelligentRoboticsLabs/ARViz/blob/master/ARViz_ROS2/img/PoseArrow_prefab.png" 
    alt="arviz_posearrow_prefab_img"></br>
<figcaption>Arrow used for PoseArray representation</figcaption>
</figure>
</p>

## TF gizmo

This prefab is just a representation of a gizmo to visualize TF information as the original ROS viewer (`RViz`) does.

<p align="center"> 
<figure>
<img src="https://github.com/IntelligentRoboticsLabs/ARViz/blob/master/ARViz_ROS2/img/TF_gizmo_prefab.png" 
    alt="arviz_tfgizmo_prefab_img">
<figcaption> Arrow used for PoseArray representation </figcaption>
</figure>
</p>

## Managers

These prefabs are objects for scenes configuration.
- MarkerDetectorManager: set the configuration for pattern detection process. See more about this process [here](https://github.com/IntelligentRoboticsLabs/ARViz/wiki/User-Interface-marker-detection).
- SceneManager: set the configuration for User Interface scene. Get more info about User Interface settings [here](https://github.com/IntelligentRoboticsLabs/ARViz/wiki/User-Interface-settings).

## Turtle Characters

These prefabs are composed of a Turtle model and a TF gizmo (see above). They are used on `TF2ExampleTurtles` Scene in order to show an example use of ROS2 TFs in a Mixed Reality system. See a video demo [here](https://github.com/IntelligentRoboticsLabs/ARViz#tfs-performance-demonstration).

<p align="center"> 
<figure>
<img src="https://github.com/IntelligentRoboticsLabs/ARViz/blob/master/ARViz_ROS2/img/TurtleCharacter1_prefab.png" 
    alt="arviz_turtle1_prefab_img">
<img src="https://github.com/IntelligentRoboticsLabs/ARViz/blob/master/ARViz_ROS2/img/TurtleCharacter2_prefab.png" 
    alt="arviz_turtle2_prefab_img">
<figcaption>Turtle characters prefabs for ROS2 TFs demo</figcaption>
</figure>
</p>



