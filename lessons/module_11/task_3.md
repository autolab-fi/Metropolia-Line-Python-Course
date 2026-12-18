---
index: 37
module: module_11
task: visual_telemetry
previous: perimeter
next: adaptive_racing
---
# Task 3 Visual Telemetry

**Completion:** Pass **Verify on robot**. The simulator is available for practice.

Starting settings for this exercise: `sensitivity = 245`.
Sensitivity is the Octoliner setup value (0–255); the detection threshold is a separate value applied to analog readings. Check the readings if lighting or sensor position changes.

## Objective
Demonstrate your ability to combine `while True` loops, conditional logic, sensor reading, and GPIO hardware control.

![Intermediate](https://img.shields.io/badge/Difficulty-Intermediate-orange)

## Assignment
Your rover is approaching a marked hazard boundary on the Jezero-inspired test terrain (represented by a black line). It must drive forward cautiously, detect the edge, execute an emergency stop, and send a visual confirmation signal back to the base using its onboard LED.

**Requirements:**
1. **Hardware Setup:** Initialize the I2C bus, the `Octoliner` sensor, and configure the onboard LED on Pin 15 as an Output (`machine.Pin.OUT`).
2. **Active Monitoring:** Create a `while True:` loop to move forward and continuously read the central sensors (Index 3 and/or 4).
4. **Emergency Stop:** Inside the loop, use an `if` statement. If the sensor value indicates the black line, immediately stop the motors and `break` out of the loop.
5. **Visual Signal:** After exiting the loop, write code to make the LED blink exactly **3 times** (turn on, wait 1 second, turn off, wait 1 second).

## Conclusion
Excellent! You have successfully closed the loop between environmental sensing and hardware feedback. Your rover can now save itself from hazards and communicate its status!
