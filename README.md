# Gesture-Controlled Hand Drone

An ESP32-based hand-gesture-controlled drone that uses ESP-NOW wireless communication to transmit control commands from a wearable glove to the drone.

## Project Overview

The project aims to control drone movement through hand gestures using sensor data collected from MPU-9250 modules.

## Hardware Components

- 2 × ESP32-WROOM
- 2 × MPU-9250 9-axis sensors
- BMP280 barometric pressure sensor
- BLDC motors
- 1045 propellers
- LiPo battery
- Gesture-control glove

## Technologies Used

- Embedded C
- ESP32
- ESP-NOW wireless communication
- MPU-9250
- BMP280

## Working Principle

1. The glove-mounted MPU-9250 detects hand movements and orientation.
2. The glove-side ESP32 processes the sensor readings and sends control commands using ESP-NOW.
3. The drone-side ESP32 receives the commands and controls the drone.
4. The drone-mounted MPU-9250 provides orientation feedback.
5. The BMP280 measures atmospheric pressure to estimate altitude.

## Key Features

- Hand-gesture-based drone control
- ESP-NOW communication between two ESP32 boards
- Dual MPU-9250 sensor setup
- BMP280-based altitude measurement
- BLDC motor-based propulsion

## Project Structure

- `Code/` – Embedded C source code
- `Images/` – Project photographs
- `Circuit_Diagrams/` – Hardware connections
- `Documentation/` – Project details

## Team Project

This is a collaborative engineering project.

## Future Improvements

- Improved gesture recognition
- More reliable flight stabilization
- Enhanced communication reliability
