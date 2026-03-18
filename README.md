# morerobot_docking

## Overview
`morerobot_docking` is a ROS 2 package for docking workflows using Nav2/OpenNav docking and AprilTag-based dock pose inputs.

## Repository Structure
- `src/dock_pose_publisher.cpp` – converts AprilTag detections to `detected_dock_pose`
- `launch/docking_with_apriltag.launch.py` – starts docking server + lifecycle manager
- `launch/isaac_apriltag_detection_pipeline.launch.py` – AprilTag detection pipeline launch
- `params/morerobot_docking.yaml` – docking server configuration and dock definitions
- `demo.py` – action client demo for docking tests