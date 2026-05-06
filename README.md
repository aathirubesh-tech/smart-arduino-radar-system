📡 Arduino Ultrasonic Radar System
🚀 Project Overview

This project is a simple Radar System using Arduino, ultrasonic sensor, and servo motor. It scans the surrounding area from 0° to 180° and detects nearby objects by measuring distance in real time.

🎯 Features
180° area scanning using servo motor
Real-time distance measurement
Object detection using ultrasonic sensor
Serial Monitor output (angle + distance)
Simple and low-cost radar simulation



🛠 Components Used
Arduino UNO
Ultrasonic Sensor (HC-SR04)
Servo Motor (SG90 or MG996R)
Jumper wires
Breadboard
USB cable



⚙️ Working Principle
Servo motor rotates the ultrasonic sensor from 0° to 180°
At each angle, ultrasonic sensor sends a pulse
Distance is calculated using time of echo return
Data (angle + distance) is sent to Serial Monitor



🔌 Circuit Connections
Ultrasonic Sensor
VCC → 5V
GND → GND
TRIG → D9
ECHO → D10
Servo Motor
Signal → D6
VCC → 5V
GND → GND


💻 How to Run
Connect Arduino to PC
Upload the code using Arduino IDE
Open Serial Monitor (9600 baud)
Observe angle and distance data


📊 Output Format
Angle, Distance
10, 45
11, 44
12, 43


🔥 Applications
Obstacle detection system
Robotics navigation
Surveillance system model
IoT learning project


📌 Future Improvements
LCD display integration
Real-time graphical radar UI (Processing)
ESP32 + IoT cloud dashboard
Mobile app monitoring
