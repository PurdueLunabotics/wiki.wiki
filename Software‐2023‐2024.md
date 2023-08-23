# Fall 2023 Semester Projects

We now have two subteams within software: Firmware and Autonomy

Across Firmware and Autonomy, we have 5 projects.

Firmware
- Safety Constraints
- Telemetry

Autonomy
- Localization and Mapping
- Perception
- Model-Predictive-Control (MPC)

### Current State
#### Hardware
- 1 x Working robot with current feedback and encoders and an onboard Jetson Orin
- 4 x [Ultra-WideBand (UWB) beacons < 10cm accuracy](https://docs.m5stack.com/en/unit/uwb)
- 2 x [Intel Realsense D455 Depth Camera](https://www.intelrealsense.com/depth-camera-d455/)
- 2 x Raspberry PIs for building test rigs
#### Firmware
- We currently have a low-level interface for last-year's robot
#### Autonomy
- We currently use RTABMap SLAM using stereo+imu data from a D455

### Projects
- Remove dependency on visual markers (Apriltags)
  - UWB to trilaterate 2D pose of robot for global localization and improving SLAM loop closure 
- Add crater detection using computer vision and machine learning