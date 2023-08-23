- **Lunabotics Fall 2023 Info** - [here](https://github.com/PurdueLunabotics/wiki/wiki/Lunabotics-Fall-2023-Info)
- Lunabotics Fall 2022 Info - [here](https://github.com/PurdueLunabotics/wiki/wiki/Lunabotics-Software-Fall-2022-Information)

We are the Purdue Lunabotics Software team!

![auton_homing](https://github.com/PurdueLunabotics/wiki/assets/41026849/f4d4dd5a-b5da-4cf7-998a-1d12bedebce2)
![drive-autonomy-5x-speed](https://github.com/PurdueLunabotics/wiki/assets/41026849/503fce3a-bc77-47e3-85e4-b6013a0d1108)


## Firmware

### Low-level interface (!!!)
- Teensy 4.1
  - Fast control interface to actuators 
    - Sabertooth 2x25 motor controllers (Serial)
  - Fast feedback interface from sensors
    - 16bit current sensors (I2C), 19bit encoders (Synchronous Serial Interface - SSI)
- RawHID between Teensy and Jetson

### Safety Constraints (!!)
- Field testing improves robustness. In order to test a lot, we need to design our firmware/hardware to ensure the robot doesn't break often.

### Telemetry (!)
- We want to learn as much possible from every test. To do so, we need to record/analyze as much data from each test to measure performance metrics. Our infrastructure allows us answers questions like:
  - "Did algorithm X improve localization performance?"
  - "This sensor failed or this motor failed. Why?"
  - "How much current/torque/speed do we need this motor to go at?"
- Examples
  - replay data from tests in time-series visualization GUI to triage failure modes
  - collect a dataset with a ground truth localization to benchmark various SLAM algorithms

## Autonomy
### Hardware
- Jetson Orin
- [Ultra-WideBand (UWB) beacons < 10cm accuracy](https://docs.m5stack.com/en/unit/uwb)
- [Intel Realsense D455 Depth Camera](https://www.intelrealsense.com/depth-camera-d455/)


### SLAM

#### What we have now
- We currently use RTABMap SLAM using stereo+imu data from a D455

#### Goals for 2023-2024
- Remove dependency on visual markers (Apriltags)
  - UWB to trilaterate 2D pose of robot for global localization and improving SLAM loop closure 
- Add crater detection using computer vision and machine learning

### MPC
- 


### Task-specific control**
#### Currently
- 
- Algorithms to build hills! More details TBD!