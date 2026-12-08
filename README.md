![Jaisree K. G. | Robotics software engineer | Field robotics](assets/navigation-profile.svg)

# Hi, I’m Jaisree 👋

**Robotics Engineer II · Chennai, India**

I develop and validate software for outdoor robots, from sensor integration to navigation and field diagnostics. When a vehicle cuts a corner, I compare the planned route, steering response and recorded trajectory to understand whether the deviation began in planning, control or localization.

[LinkedIn](https://www.linkedin.com/in/jaisree-k-g-940643208/) · [Email me](mailto:jaisreegopal6@gmail.com) · [Repositories](https://github.com/Jaisree-K-G?tab=repositories) · [GitHub achievements](https://github.com/Jaisree-K-G?tab=achievements)

## On my workbench

**How much travel happens between coverage rows?** My Python demo lays parallel rows across a synthetic rectangular field. It draws an alternating route and computes a second visiting order. My next experiment is to plot both orders on the same field, check that each visits every row once, and compare the distance spent connecting them.

![Illustrative vehicle following six coverage rows and rounded turns within a synthetic field boundary](assets/coverage-replay.gif)

*Concept animation with rounded turns. The current Python demo connects rows with straight segments.*

## Project notebook

| Engineering question | Project |
| --- | --- |
| How does diagonal movement change the shortest route? | **A* grid search** · Python reference implementation study with a Dijkstra cost comparison. |
| How can a robot react to a blocked path? | **Free-roam autonomy** · ROS 2 prototype translating LiDAR sector observations into Ackermann motion requests. Command forwarding and return-home behaviour are still open. |
| Is the vehicle off its path, or are the map layers misaligned? | **QGIS route review** · A guide to coordinate systems, waypoint spacing and route overlays. |
| How do you keep tracking the same face when several people are visible? | **Computer vision prototype** · A stationary OpenCV and MediaPipe study of face association, tracking loss and head-pose estimation. |
| Where is the terrain evidence too sparse to draw a conclusion? | **Terrain perception and traversability** · A documentation study of sensor timing, map alignment and candidate terrain layers. |

## Tools I work with

**Build** · C++ · Python · ROS 1 Noetic · Linux · Docker · Git  
**Plan and track** · Coverage geometry · Ackermann steering · Pure Pursuit  
**Inspect** · GNSS/RTK · LiDAR · rosbag · RViz · Gazebo · QGIS · Foxglove · Grafana

I’m extending my ROS 2 Humble and Nav2 experience and studying how Hybrid A* accounts for heading and turning constraints.

<details>
<summary><strong>Experience, education and professional development</strong></summary>

I started as a robotics intern in August 2022 and moved into a full-time engineering role in August 2023. My work includes coverage planning, path tracking and mission recovery.

- **B.E. in Computer Science and Engineering**, R.M.K. College of Engineering and Technology, 2023 · CGPA 9.02/10.
- **Indoor Autonomous Vehicles**, NITTTR Chennai · Professional Development Programme, 17–21 August 2026 · 30 notional learning hours.
- **Computer Vision Onramp**, MathWorks Training Services · Completed 26 November 2026 · 1.5 hours.

</details>
