#### Running robot manual control

laptop:
```
source ~/set_ip.sh
# launch manual control
roslaunch lunabot_bringup computer.launch
```

jetson:
```
# launch manual control
ssh 192.168.0.105
roslaunch lunabot_bringup robot.launch
```

#### Running cameras

- Top view usb camera launch code
```
roslaunch lunabot_bringup overhead.launch
```
- Realsense Stereo cam & imu launch
```
roslaunch lunabot_perception cameras.launch
```

#### Debugging/Sanity checks
- Check hz of topic
```
rostopic list 
rostopic hz <topic>
```

- 

- Check which hardware device is associated with each camera

```
v412-ctl —-list-devices
```

- get details of a ros topic (where topic is pubbed/subbed from and msg for topic)

```
rostopic info <topic>
```

- View a ROS image from command line
```
rosrun image_view image_view image:=/name_of_topic
```

- View time series data (either from rosbag or live stream)
```
rosrun plotjuggler plotjuggler
```

- get transform between two frames (specifically the transform of the TARGET_FRAME expressed in the REFERENCE_FRAME, [read more here](https://manipulation.mit.edu/pick.html#monogram))
```
# get specific transform
rosrun tf tf_echo REFERENCE_FRAME TARGET_FRAME

# get pdf of current frames in a tree diagram
rosrun tf view_frames
```

#### Linux/OS Commands
- get ip addresses
```
ifconfig
```
- copy files from one computer to another

```
# make ~/mount folder
mkdir ~/mount
sudo sshfs -o allow_other,default_permissions USER@UP_ADDRESS:REMOTE_MOUNT_DIR_PATH ~/mount
```

#### Git commands

- create new branch
```
git checkout -b <branch>
```
- see recent commits in current branch
```
git log
```
- temporarily stash changes
```
git stash
```



```
roslaunch lunabot_bringup overhead.launch
roslaunch lunabot_perception cameras.launch

rosrun image_transport republish in:=/d455_back/camera/color/image_rect_color raw out:=/d455_back/camera/color/image_rect_color compressed
rosrun image_transport republish in:=/d455_back/camera/aligned_depth_to_color/image_raw raw out:=/d455_back/camera/aligned_depth_color/image_raw compressedDepth
rosrun dynamic_reconfigure dynparam set /d455_back/camera/color/image_rect_color/compressed format png
rosbag record -o slam_gt /imu /d455_back/camera/color/image_rect_color/compressed /d455_back/camera/aligned_depth_to_color/image_raw/compressed /d455_back/camera/aligned_depth_to_color/camera_info /d455_back/camera/color/camera_info /usb_cam/tag_detections --split --duration 15
```


