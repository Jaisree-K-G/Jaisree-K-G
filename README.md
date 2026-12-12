# Jaisree K. G.

**Robotics Engineer II · Field autonomy · Chennai, India**

I build navigation software for outdoor robots. The part I enjoy most comes after the first field run. If a vehicle turns late at the end of a row, I line up the planned path, estimated pose and steering response. Which trace changed first? That gives me a concrete question to take into the next run.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/jaisree-k-g-940643208/) [![GitHub](https://img.shields.io/badge/GitHub-24292F?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Jaisree-K-G) [![Instagram · @jaishus_aura](https://img.shields.io/static/v1?label=Instagram&message=%40jaishus_aura&color=E4405F&style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/jaishus_aura/)

## Field notebook · Through the orchard

![Top-down animation of a four-wheel farm robot driving five orchard aisles, steering around a rock in each aisle and making four alternating headland turns before reaching the finish.](assets/orchard.gif)

*An original, synthetic route illustration. The pale line shows the itinerary, amber marks the driven path, and each rust-coloured rock requires a detour. The robot follows a precomputed route through all five aisles.*

## Experience

<details open>
<summary><strong>Robotics Engineer II</strong> · August 2023–present · Chennai</summary>

I work with software and field-test teams across the navigation cycle, from generating a route to reproducing a deviation and checking the fix.

- **Coverage planning.** Check how row spacing, obstacle clearance and available turning room interact at the end of each pass. A row can fit inside a boundary even when the turn into the next row cannot.
- **Path tracking.** Investigate how lookahead, vehicle speed and steering limits affect cross-track error, particularly at transitions between straights and turns.
- **Mission execution.** Review pause, resume and recovery behaviour and investigate unexpected stops using recorded sensor data and vehicle state.
- **Field validation.** Turn observations into reproducible cases, compare planned and driven trajectories, and work with engineering and test teams to verify changes.

</details>

<details>
<summary><strong>Robotics Intern</strong> · August 2022–July 2023 · Chennai</summary>

Supported ROS software development and sensor integration. During route tests I helped collect recordings, inspect topic data and investigate Linux runtime issues. Working with vehicle recordings gave me a practical foundation for the navigation and controls work I took on full time.

</details>

## Project notebook

| Engineering question | Project |
| --- | --- |
| How much travel happens between working passes? | **Coverage path planner** · A Python prototype generates parallel passes and an alternative visiting order. My next experiment is to measure the distance between passes for each order. |
| How does diagonal movement change the shortest route? | **`A*` grid search** · Python reference implementation study with a Dijkstra cost comparison. |
| How can a robot react to a blocked path? | **Free-roam autonomy** · ROS 2 prototype translating LiDAR sector observations into Ackermann motion requests. Command forwarding and return-home behaviour are still open. |
| Can a robot reach its final waypoint after leaving the mission boundary? | [QGIS route review](https://github.com/Jaisree-K-G/robotics-qgis-workflows) · Reproduce a boundary crossing with five synthetic GNSS fixes. |
| How do you keep tracking the same face when several people are visible? | **Computer vision prototype** · A stationary OpenCV and MediaPipe study of face association, tracking loss and head-pose estimation. |
| Where is the terrain evidence too sparse to draw a conclusion? | **Terrain perception and traversability** · A documentation study of sensor timing, map alignment and candidate terrain layers. |

## Engineering toolkit

**Currently learning** · ROS 2 Humble and Nav2 for modular navigation software, and Hybrid A* for planning with heading and turning constraints.

### Programming and scripting

![Python](https://img.shields.io/badge/Python-356D97?style=for-the-badge&logo=python&logoColor=white) ![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white) ![Bash](https://img.shields.io/badge/Bash-375742?style=for-the-badge&logo=gnubash&logoColor=white)

**Data analysis**

![SQL](https://img.shields.io/badge/SQL-336791?style=for-the-badge) ![MATLAB (coursework)](https://img.shields.io/badge/MATLAB%20%28coursework%29-A64B24?style=for-the-badge)

**Web development · learning**

![HTML5 · Learning](https://img.shields.io/badge/HTML5%20%E2%80%94%20Learning-E34F26?style=for-the-badge&logo=html5&logoColor=white) ![CSS3 · Learning](https://img.shields.io/badge/CSS3%20%E2%80%94%20Learning-1572B6?style=for-the-badge&logo=css&logoColor=white)

### Robotics and development tools

**Robotics frameworks & middleware**

![ROS 1 Noetic](https://img.shields.io/badge/ROS%201%20Noetic-22314E?style=for-the-badge&logo=ros&logoColor=white) ![ROS 2 Humble](https://img.shields.io/badge/ROS%202%20Humble-22314E?style=for-the-badge&logo=ros&logoColor=white) ![MAVROS](https://img.shields.io/badge/MAVROS-405567?style=for-the-badge) ![Nav2 (learning)](https://img.shields.io/badge/Nav2%20%28learning%29-425779?style=for-the-badge)

**Simulation & visualization**

![Gazebo](https://img.shields.io/badge/Gazebo-A65B21?style=for-the-badge) ![RViz](https://img.shields.io/badge/RViz-43556D?style=for-the-badge) ![Foxglove](https://img.shields.io/badge/Foxglove-6742A5?style=for-the-badge)

**Mapping & geospatial**

![QGIS](https://img.shields.io/badge/QGIS-48752C?style=for-the-badge&logo=qgis&logoColor=white) ![CloudCompare](https://img.shields.io/badge/CloudCompare-326E83?style=for-the-badge) ![GeoJSON](https://img.shields.io/badge/GeoJSON-586B37?style=for-the-badge) ![PCD / LAS / LAZ](https://img.shields.io/badge/PCD%20%2F%20LAS%20%2F%20LAZ-405567?style=for-the-badge) ![LIO-SAM (exploring)](https://img.shields.io/badge/LIO--SAM%20(exploring)-326E83?style=for-the-badge)

**Perception & scientific computing**

![OpenCV](https://img.shields.io/badge/OpenCV-4B539D?style=for-the-badge&logo=opencv&logoColor=white) ![MediaPipe](https://img.shields.io/badge/MediaPipe-147B75?style=for-the-badge) ![NumPy](https://img.shields.io/badge/NumPy-356D97?style=for-the-badge&logo=numpy&logoColor=white) ![Matplotlib](https://img.shields.io/badge/Matplotlib-426E80?style=for-the-badge)

**Diagnostics & data analysis**

![Rosbag](https://img.shields.io/badge/Rosbag-22314E?style=for-the-badge) ![MCAP](https://img.shields.io/badge/MCAP-455B73?style=for-the-badge) ![Grafana](https://img.shields.io/badge/Grafana-984A16?style=for-the-badge&logo=grafana&logoColor=white)

**Development & infrastructure**

![Ubuntu](https://img.shields.io/badge/Ubuntu-A63D20?style=for-the-badge&logo=ubuntu&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-39434A?style=for-the-badge&logo=linux&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-176EAA?style=for-the-badge&logo=docker&logoColor=white) ![Git](https://img.shields.io/badge/Git-AD3925?style=for-the-badge&logo=git&logoColor=white) ![GitHub](https://img.shields.io/badge/GitHub-24292F?style=for-the-badge&logo=github&logoColor=white) ![Catkin](https://img.shields.io/badge/Catkin-405567?style=for-the-badge)

## Education and professional development

**B.E. in Computer Science and Engineering**  
R.M.K. College of Engineering and Technology · Graduated 2023 · **CGPA 9.02/10**

<details>
<summary><strong>Indoor Autonomous Vehicles</strong> · NITTTR Chennai · August 2026</summary>

Participated in the five-day Professional Development Programme on Indoor Autonomous Vehicles, 17–21 August 2026. The participation certificate records 30 notional learning hours.

</details>

<details>
<summary><strong>Computer Vision Onramp</strong> · MathWorks Training Services · November 2026</summary>

Completed the 1.5-hour self-paced MATLAB course on 26 November 2026. Coursework covered video data, image features, object detection and object tracking.

</details>
