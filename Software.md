- **Lunabotics Fall 2023 Info** - [here](https://github.com/PurdueLunabotics/wiki/wiki/Lunabotics-Fall-2023-Info)
- Lunabotics Fall 2022 Info - [here](https://github.com/PurdueLunabotics/wiki/wiki/Lunabotics-Software-Fall-2022-Information)



### Firmware

> Software that ensure the robot is **robust**

#### How do we do this?

**Low-level interface (!!!)**
- Teensy 4.1
- Fast control interface to actuators 
  - Sabertooth 2x25 motor controllers (Serial)
- Fast feedback interface from sensors
  - 16bit current sensors (I2C), 19bit encoders (Synchronous Serial Interface - SSI)
> sensor data and control inputs are in metric units

**Safety Constraints (!!)**
- Testing improves robustness, which means we need to design our firmware/hardware to ensure the robot doesn't break often

**Telemetry (!)**
- We want to record/analyze as much data from each test to measure performance metrics. Our infrastructure allows us answers questions like:
  - "Did algorithm X improve localization performance?"
  - "This sensor failed or this motor failed. Why?"
  - "How much current/torque/speed do we need this motor to go at?"
- Examples
  - replay data from tests in time-series visualization GUI

### Autonomy
**Hardware**
- Jetson Orin


**SLAM**

- We use RTABMap SLAM using stereo+imu data from an Intel Realsense D455
- for 2023-2024, we will no longer rely on Apriltags
- Use [Ultra-WideBand (UWB) beacons](https://docs.m5stack.com/en/unit/uwb) (<10cm accuracy) to trilaterate 2D pose of robot for global localization and improving SLAM loop closure 

- detecting craters

**MPC**



**Task-specific control**

- Algorithms to build hills! TBD

