
# Arduino LED Blinking System

## 1. Introduction

The Arduino LED Blinking System is a basic embedded system project developed using an Arduino Uno microcontroller. The project demonstrates digital output control by switching an LED ON and OFF at regular time intervals.

This project helps understand microcontroller programming, digital input/output configuration, timing operations, and serial communication.

## 2. Project Objectives

- Understand Arduino microcontroller programming.
- Configure digital pins as output.
- Control an LED using the digitalWrite() function.
- Implement timing operations using delay().
- Monitor program execution through the Serial Monitor.
- Apply quality assurance practices using GitHub.

## 3. Hardware Requirements

| Component | Quantity | Purpose |
|---|---|---|
| Arduino Uno | 1 | Main controller |
| LED | 1 | Output indicator |
| 220 Ohm Resistor | 1 | Limits LED current |
| Breadboard | 1 | Circuit connections |
| Jumper Wires | As required | Electrical connections |
| USB Cable | 1 | Programming and power |

## 4. Software Requirements

- Arduino IDE
- Arduino C/C++ Programming
- GitHub for version control and documentation

## 5. Working Principle

The Arduino digital pin is configured as OUTPUT using the pinMode() function.

The digitalWrite() function is used to turn the LED ON by providing HIGH output and turn it OFF by providing LOW output.

The delay() function introduces a one-second delay between the ON and OFF states.

Serial communication displays debugging messages through the Serial Monitor.

## 6. Project Features

- Digital LED control.
- Configurable blinking intervals.
- Serial Monitor debugging.
- Structured source code.
- GitHub-based QA tracking.

## 7. Repository Structure

- LED_Blink.ino - Arduino source code.
- README.md - Project introduction.
- TESTING.md - Testing documentation.
- QA_Report.md - Quality assurance report.

## 8. Conclusion

This project demonstrates the basic working of an embedded system using Arduino. It also provides practical experience in source code management, quality assurance, issue tracking, and project documentation using GitHub.
