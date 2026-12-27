# IoT Based Respiratory Ventilator Prototype for Ambulance

A Raspberry Pi 4 prototype that monitors heart rate, SpO2 and ECG, shows readings remotely on Blynk, raises alerts through an MIT App Inventor app, and compresses an Ambu bag with a DC motor.

> **Academic prototype only.** It is not clinically validated and must not be used on patients.

Electronics and Communication Engineering, Bearys Institute of Technology, Mangaluru (2026-27).

## Features
- Heart rate and SpO2 from a MAX30102 sensor
- ECG from an AD8232 sensor through an ADS1115 converter
- Remote dashboard on Blynk
- Alerts when readings cross preset limits (SpO2 below 95%, heart rate outside 60-100 BPM)
- Motor-driven Ambu bag compression
- Demo mode with predefined values

## Hardware
- Raspberry Pi 4 Model B
- MAX30102, AD8232, ADS1115
- L293D motor driver and DC motor
- Ambu bag with compression linkage
- Battery pack

## Photos
![Ventilator prototype](ventilator-prototype.jpg)

![System flow chart](ventilator-flowchart.jpg)

![Ventilator prototype](iot%20ventilator.jpeg)

## Software
- Raspberry Pi OS and Python (Thonny)
- Blynk IoT
- MIT App Inventor

## How it works
1. The Pi reads the sensors.
2. It sends the readings to Blynk.
3. It compares them with the preset limits.
4. If a reading is outside the limits, it raises an alert and runs the motor.

## How to run
1. Wire the components and enable I2C on the Pi.
2. Install the Python libraries imported by the program.
3. Enter your own Blynk token.
4. Run the main Python file.


## Team
- Ayshath Muneeza
- Sahina
- Varsha M
- Zainabath Afra

## My role
I helped assemble and connect the components, set up the MIT App Inventor app for the alert system, assisted with programming, and worked on the PPT and presentation.

## Publication
Our team published a paper on this project at SURF 2026.

> Note: The source code is not uploaded yet.
