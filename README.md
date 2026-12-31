![Zeynel Eren Kınalı — Autonomous Systems, UAV Software and Robotics](assets/flight-deck.png)

I'm **Zeynel**, a Computer Engineering student building software for fixed-wing UAVs, multirotors and mobile robots. I work on how an aircraft chooses its next waypoint, interprets its camera feed and responds when mission conditions change.

I test flight software in **Gazebo** and **software-in-the-loop (SITL)** before taking it to hardware. My main interests are cooperative UAVs, search and rescue, and defense robotics.

## Flight log

### Search and rescue · Fixed-wing UAV + multirotor

How can two aircraft share a search when one is better at covering ground and the other can hover?

The fixed-wing UAV flies a spiral search pattern. When the onboard YOLO detector spots a person, the system passes GPS coordinates to the multirotor. The multirotor handles payload delivery and supports audio communication with people on the ground.

**My focus** · Search patterns, visual detection and coordination between aircraft

### TEKNOFEST · Autonomous fixed-wing UAV

I worked on the software that connects live telemetry, route planning and visual tracking. The planner turns a geographic mission boundary and circular no-fly zones into a grid, searches it with A\* and converts the route into GPS waypoints.

One detail I test is what happens when a restriction disappears. The planner rebuilds the grid from the original mission boundary so it can use routes that have reopened.

**My focus** · Mission logic, path planning, YOLO tracking and flight testing

### Erasmus+ · Mobile robotics in Portugal

During my robotics internship, I used LiDAR and SLAM to map the environment, ROS `move_base` to plan routes and PID control to drive the motors.

**🏆 1st place in the final competition**

## Engineering toolkit

| Where I use it | Tools |
| --- | --- |
| Flight software and simulation | ArduPilot, PX4, Gazebo, SITL |
| Robotics and perception | ROS, ROS 2, OpenCV, YOLO |
| Software development | Python, C++, Linux, Git |
| Onboard computing and hardware | NVIDIA Jetson, Raspberry Pi, Arduino |

## What I'm exploring

- How should two UAVs coordinate when their communication link becomes intermittent?
- Which simulation tests best predict how a navigation system will behave in flight?
- How can a mission planner account for uncertainty in visual detections?
