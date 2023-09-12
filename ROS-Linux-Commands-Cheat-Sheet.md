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

#### Debugging/Sanity checks
- Check hz of topic
```
rostopic list
rostopic hz <topic>
```

- View a ROS image from command line
```
rosrun image_view image_view image:=/name_of_topic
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

