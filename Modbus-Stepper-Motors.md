## Hardware / Setup

Input voltage: 48 volts

Chain each motor together using the IN and OUT ports. The motor at the start of the chain should have the IN port connected to the MAX3485 chip.

Set rotary dial to be the ID of the motor (ie: arrow point at A is id 0xA).

Set DIP switch 1 and 2 to on (sets baud rate to be 57600).

Set DIP switch 3 to on **if the motor is the final one in the chain** (enables terminating resistor).


## Software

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