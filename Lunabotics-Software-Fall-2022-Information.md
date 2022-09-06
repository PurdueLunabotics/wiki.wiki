# Current Semester Projects
For the fall, we have 3 main projects to work on: **perception**, **localization & mapping**, and **navigation**.

## Perception
There are two main goal of the perception project this semester. The first goal is to be able to detect rocks and craters in the sandpit and determine their 3d positions as pointcloud for processing. The second goal is to use bluetooth sensors to localize our starting position relative to the apriltags at the beginning.

![Lunabot Pit](http://www.nasa.gov/sites/default/files/thumbnails/image/ksc-20170524-ph_kls01_0175_large.jpg)

Although we are not sure whether the same rocks or craters will be used in the 2023 competition, having working perception code that could be adapted to new data will be essential in autnomously moving.

Object detection methods:
- Color Filtering
- Model Training (ex. Yolov5)
- Thermal Cameras (heat signatures)

## Localization & Mapping
Tha goal of the Localization & Mapping project is to determine the position of the robot and all the obstacles surrounding the robot in real time.

![SLAM](https://www.societyofrobots.com/images/sensors_IRSLAM.gif)

Last year we had an integrated sensor to localize for us, but this year we have to solve this problem from scratch.

**Sensors we currently have:**
- Depth Camera (x2)
- IMU (x2)
- Lidar (x1)
- Encoders (x1 per wheel)
- Bluetooth (x1)
- Apriltags (x1 bundle)

**Localization Methods:**
- Kalman Filter
- Particle Filter

**Mapping Methods:**
- Occupancy Grids

**SLAM (Simultaneous Localization & Mapping) Methods**:
- EKF SLAM
- GraphSLAM

## Navigation
The goal of the navigation project is to plan a path for the robot to go from point A to point B and successfully follow the path.

![Astar](https://upload.wikimedia.org/wikipedia/commons/5/5d/Astar_progress_animation.gif)

Currently we have a working RRT path planning algorithm, and have implemented a semi-functional MPC (Model Predictive Control), but both methods / implementations need improvement to be usable by competition time. Below are some methods and resources to consider using for solving the problem of navigation.

**Path Planning Methods:**
- A*
- RRT*
- Hermite Splines
- Bezier Curves

**Path Following Methods:**
- MPC
- LQR
- Ramsete
- Pure Pursuit
## General Resources
 - [ROS](https://wiki.ros.org/Documentation) - Communication / Network Library
 - [Eigen](https://eigen.tuxfamily.org/dox/) - C++ Linear Algebra Library
 - [Numpy](https://numpy.org/doc/stable/) - Python Math Library (Should be used over regular math libraries, computes much faster)
 - [Stachniss Lab](https://www.ipb.uni-bonn.de/msr1-2021/) - Detailed Robotics Lectures