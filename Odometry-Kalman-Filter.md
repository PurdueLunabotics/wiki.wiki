## Goal

SLAM algorithms output the 6D pose of the robot to be used by our navigation and control stack. Often, this can be slow (10hz). We can use a kalman filter to upsample the odometry estimate to something like 50hz and output our robot state, allowing faster reactivity for the robot.

> IMPORTANT FYI: Our robot state is only (x,y,theta_z) since we reduce our state to only 2D. SLAM will give you [odometry](http://docs.ros.org/en/noetic/api/nav_msgs/html/msg/Odometry.html)

## Tips
- Grab a rosbag from our existing robot rosbag datasets [from here](https://drive.google.com/drive/u/3/folders/1mKunJSXfkZoZpcb5wquxZ0kDi1KP8ySz)
- Visualize the odometry estimates [using webviz](https://webviz.io/app/)
- Understand the intuition behind a kalman filter
- Understand the math behind a kalman filter
- To develop this you have a few options:
  - ROS approach:
    - you need install ROS in order to run `rosbag play <rosbag>` to play the input, slow SLAM odometry estimate
    - you need to write a ROS node to subscribe to the slam odometry estimate topic `/odom` and then output your `/state` (x,y,theta_z)
  - No-ROS approach:
    - use [bagpy](https://www.perplexity.ai/search/bagpy-kdsgdbteQMCNR7x1coJy8A?s=c) to output a timestamped csv of the /odom 
    - load the csv and add measurements to your kalman filter algorithm at the correct time
    - make sure you write your python (or C++ if you want to be hardcore) kalman filter algorithm in a way such that it can easily be transferred to a ROS node (separate any input/output code from your actual kalman filter algorithm)

