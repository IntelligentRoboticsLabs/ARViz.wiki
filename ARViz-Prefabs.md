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

This prefab is composed of a coloured sphere and some components, including an attached script `TopicsGroupBehaviour.cs`, which manages the whole behaviour of this prefab (see more about this script [here]()).

<p align="center"> 
<figure>
<img align="center" src="https://github.com/IntelligentRoboticsLabs/ARViz/blob/master/ARViz_ROS2/img/InteractionZones_prefab.png" 
    alt="arviz_interactionzones_prefab_img">
<figcaption>TopicsInteractionZone prefab representation and its components</figcaption>
</figure>
</p>

<p align="center"> 
<img align="center" src="https://github.com/IntelligentRoboticsLabs/ARViz/blob/master/ARViz_ROS2/img/PoseArrow_prefab.png" 
    alt="arviz_posearrow_prefab_img">
</p>