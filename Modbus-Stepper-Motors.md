## Hardware / Setup

Input voltage: 48 volts

Chain each motor together using the IN and OUT ports. The motor at the start of the chain should have the IN port connected to the MAX3485 chip.

Set rotary dial to be the ID of the motor (ie: arrow point at A is id 0xA).

Set DIP switch 1 and 2 to on (sets baud rate to be 57600).

Set DIP switch 3 to on **if the motor is the final one in the chain** (enables terminating resistor).


## Software

### MotionStudio

Motion studio is a program distributed by the motor manufacturer to assist with the testing of motors. It can be downloaded from the motor downloads page [here](https://www.omc-stepperonline.com/200w-integrated-dc-servo-motor-0-64nm-90-63oz-in-3000rpm-24-70vdc-with-modbus-rs485-isv2-60tr-48v200a).

To use: 
1. Connect the motor to power (either battery or power supply).
2. Connect the RS232 cable to the RS232 port on the motor. The other end connects to a computer using an RS232 to USB adapter.
3. Open motion studio and connect to the motor. The connect button is in the top left of the screen and looks like a cable in the shape of a sideways S.
4. Adaptive baud rate should work, if it doesn't match the baud rate to that set with the dip switches.
5. Open the running menu under Run-> trial run.
6. Set the desired speed and acceleration, then turn the servo on. 
7. Press and hold the forward or backwards button to make the motor spin in that direction at the given speed.  

### StepperLib

Author: Robert Nies

Sample Code:

```cpp
#include "StepperLib.hpp"

StepperMotor MyMotor_1(0x1);

void setup(void) {
  Serial.begin(115200);
  Serial.println("Serial connected");

  MyMotor_1.begin();
  MyMotor_1.move_at_speed(600);
}

void loop(void) {
  Serial.println("Velocity (RPM): ");
  Serial.println(MyMotor_1.read_velocity());
  Serial.println();
  delay(500);
}
```

The StepperMotor constuctor allow for specifying defaults for velocity and acceleration. These can also be configured in the movement commands. Feedback, including position and velocity, can be read back from the motor.

Note: currently motor alarms and error codes are not fully handled.


### ModbusLight

Author: Robert Nies

A simplified library for interacting with Modbus. Calling begin() initializes the Serial interface. From there, parameters can be written and read. Various read errors will be returned if the expected packet is not received.