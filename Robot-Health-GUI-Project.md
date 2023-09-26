## Goal

Build a robot health monitor to make it easier to develop on the robot. This is some information we will need from this health monitor:

1. Sensor health 
  - Is the jetson connected?
  - List all the sensors and show a checkmark or an X with each sensor that is streaming data and if checked, how fast is the data being sent (in Hz)?

2. Actuator health
  - which actuators are active and are there any actuator faults?

## Tips
- You have a few options (from easiest to hardest):
  - Use an existing visualizer and build on top of it: [Foxglove](https://github.com/foxglove/studio)
    - [make custom panels](https://foxglove.dev/docs/studio/extensions/getting-started) to display our needed information
  - Visualize it custom using PyQt
     - Learn [PyQt](https://realpython.com/python-pyqt-gui-calculator/)
     - [how to write a gui using PyQt and ROS](https://www.perplexity.ai/search/how-to-write-46GHfJYoSNemWp.9k6eqew?s=c)
  - Visualize it in a [command-line GUI](https://github.com/commaai/openpilot/blob/master/tools/replay/ui.py)
    - the most seamless option, would allow for visualizing things on any device and doesn't require any dependancies or installation, while giving us information needed
- Use a yaml file to keep all of your constants and assumptions to make it easier to change in the future

