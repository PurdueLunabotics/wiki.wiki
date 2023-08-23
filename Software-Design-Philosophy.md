Over the years, we have learned many lessons across electrical, hardware, and software. Choosing the correct abstractions and prioritizing certain functionality saved us lots of time. Here's a list of our current thought processes.

## Firmware 

### Low-level interface (!!!)
- Fast read/write to each actuator on the robot mechanism
  - read: includes current draw, position of a motor (from an encoder) with ideally 12+bit precision
  - write: generally controls speed/position of actuator (actuator types: DC motor, Servo, Stepper, Brushless DC, etc)
- To build this, it requires a strong understanding of both electrical and firmware (concepts generally taught in ECE 362 and ECE 2k1 at Purdue)
  - Ability to read component datasheets (i.e for sensor, motor controller) and understand protocols (I2C, Serial, SSI) to interface with them via peripherals on a microcontroller
  - General Workflow for a new interface
     1. Make a simple breadboard prototype to test the specific read/write capability (have standalone code that **ONLY** includes logic for that specific capability
     2. Prepare interface for integration:
        - Hardware: Integrate learnings to a PCB design or smaller form-factor for testing on the robot
        - Software: Transfer standalone logic to C++/Teensyduino functional logic to be called by Timers or in the main control loop
  - Sanity Checks
     - Electrical: 
        - Use [continuity checks](https://www.fluke.com/en-us/learn/blog/digital-multimeters/how-to-test-for-continuity) with a multimeter to ensure grounds are all connected, VCCs is all connected, there are no shorts between VCC and GND, device 1's TX is connected to device 2's RX, etc
        - Ensure VCC for microcontrollers and sensitive electronics are electrically disconnected from VCC for a motor or high-current component (use separate battery, DC-DC stepdown, etc)
- Microcontroller to Hardware
  - Feedback interface from sensors (read)
    - 2023: [ACS711EX Current Sensors](https://www.pololu.com/product/2452) + [ADS1115 16bit ADC](https://www.mouser.com/ProductDetail/Adafruit/1085?qs=GURawfaeGuCW8oufi8WauA%3D%3D) (I2C), [VLH-35](https://netzerprecision.com/products/vlh-35) 19bit Encoders (SSI)
  - Control interface to actuators (write)
    - 2023: [Sabertooth 2x25](https://www.dimensionengineering.com/products/sabertooth2x25) motor controllers (Serial)
- Onboard-Computer to Microcontroller
  - 100Hz RawHID with [nanopb](https://github.com/nanopb/nanopb) encode/decode between Teensy and Jetson
- This code lives in the `lunabot_embedded` ROS package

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
