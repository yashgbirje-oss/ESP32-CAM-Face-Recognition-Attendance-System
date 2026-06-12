# ESP32-CAM Face Recognition Attendance System

## Overview

This project is a smart attendance system that uses ESP32-CAM and Python-based face recognition to automatically mark student attendance.

The ESP32-CAM captures images and streams them over Wi-Fi. Python processes the images using OpenCV and the Face Recognition library, identifies registered students, and records attendance automatically.

## Features

* Real-time face detection
* Face recognition using Python
* Automatic attendance marking
* Duplicate attendance prevention
* CSV-based attendance storage
* Wireless image streaming through ESP32-CAM
* Low-cost IoT solution

## Technologies Used

### Hardware

* ESP32-CAM
* ESP32-CAM MB

### Software

* Python
* OpenCV
* Face Recognition Library
* Arduino IDE
* Pandas
* NumPy

## System Workflow

1. ESP32-CAM captures image.
2. Image is streamed over Wi-Fi.
3. Python receives image stream.
4. Face detection and recognition are performed.
5. Student identity is verified.
6. Attendance is stored automatically in CSV file.

## Applications

* Smart Classroom Attendance
* College Attendance Management
* Office Employee Attendance
* Contactless Attendance Systems

## Future Enhancements

* Cloud Database Integration
* Web Dashboard
* Mobile Application Support
* Multiple Camera Support

## Author

Yash Ganesh Birje
B.Tech Artificial Intelligence and Data Science
