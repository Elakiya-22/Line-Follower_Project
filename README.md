# Line-Follower_Project
Line Follower Robot Using Sensors

Project Description
A Line Follower Robot is an autonomous robot that follows a black line on a white surface using IR sensors. The sensors detect the line and send signals to the microcontroller, which controls the motors to move the robot along the path.

Components Used
- Arduino Uno
- 2 IR Sensor Modules
- L298N Motor Driver Module
- 2 DC Gear Motors (6V–12V)
- Robot Chassis
- 2 Wheels
- 1 Caster Wheel
- 9V Battery
- Jumper Wires
- 
Working Principle
The IR sensors detect the difference between black and white surfaces. 
White surfaces reflect infrared light while black surfaces absorb it. 
When the robot moves over the line, the sensors send signals to the controller. 
Based on the sensor values, the controller adjusts the motor direction so the robot follows the line.

 Algorithm
1. Start the robot.
2. Read the values from the left and right IR sensors.
3. If both sensors detect white, move forward.
4. If the left sensor detects black, turn left.
5. If the right sensor detects black, turn right.
6. Repeat the process continuously.
