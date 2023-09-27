### Data
- [rosbags](https://drive.google.com/drive/u/3/folders/1mKunJSXfkZoZpcb5wquxZ0kDi1KP8ySz)
- more coming soon!

### Goal

- Analyze the rosbags to find approaches to detect obstacles from both vision and pointcloud data
- obstacles are both negative height (craters) and positive height (rocks)

### Rosbag Notes
- unfortunately, not many craters are visible from this past year's competition, so more rosbags will be added from our pit soon
- `drive-autonomy.bag`
  - includes RTABMap odometry, MPC, and D* planner data
  - includes one 'crater' made from mining in the end of the bag
  - includes multiple rocks

- `half_traverse_manual_1.bag`
  - traverse from the start to the mining area using manual control
  - includes RTABMap odometry
  - includes multiple rocks

- `half_traverse_manual_2.bag`
  - traverse from the mining area to the start using manual control
  - includes RTABMap odometry
  - includes multiple rocks

### Useful tips
- know what data is in the rosbag, gets number of messages and ROS message types for each topic in rosbag
```
rosbag info <path-to-rosbag>
```
- [visualize rosbag using webviz](https://webviz.io/app/)
- [tips to get started](https://www.perplexity.ai/search/how-to-get-LnfCrSXtSvaq.7eYZGb9GQ?s=c)