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

Arduino code
'''cpp
int leftSensor = 2;

int rightSensor = 3;

int IN1 = 8;

int IN2 = 9;

int IN3 = 10;

int IN4 = 11;

void setup() {

  pinMode(leftSensor, INPUT);
  
  pinMode(rightSensor, INPUT);

  pinMode(IN1, OUTPUT);
  
  pinMode(IN2, OUTPUT);
  
  pinMode(IN3, OUTPUT);
  
  pinMode(IN4, OUTPUT);

}

void loop() {

  int left = digitalRead(leftSensor);
  
  int right = digitalRead(rightSensor);

  if(left == 0 && right == 0) {
    digitalWrite(IN1, HIGH);
    
    
    digitalWrite(IN2, LOW);
    
    digitalWrite(IN3, HIGH);
    
    digitalWrite(IN4, LOW);
  }

  else if(left == 1 && right == 0) {
    
    digitalWrite(IN1, LOW);
    
    digitalWrite(IN2, LOW);
    
    digitalWrite(IN3, HIGH);
    
    digitalWrite(IN4, LOW);
  }

  else if(left == 0 && right == 1) {
    
    digitalWrite(IN1, HIGH);
    
    digitalWrite(IN2, LOW);
    
    digitalWrite(IN3, LOW);
    
    digitalWrite(IN4, LOW);
  }

  else {
    
    digitalWrite(IN1, LOW);
    
    digitalWrite(IN2, LOW);
    
    digitalWrite(IN3, LOW);
    
    digitalWrite(IN4, LOW);
  }

}
