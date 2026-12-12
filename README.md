# ESP32-Multiple-LED-Controller
ESP32-based Multiple LED Controller using Arduino C++. Controls three LEDs (Red, Green, Blue) sequentially with GPIO pins, demonstrating digital output control, timing, and embedded programming fundamentals in Wokwi.
# ESP32 Multiple LED Controller

## Project Overview
The ESP32 Multiple LED Controller is an embedded programming project developed using an ESP32 DevKit V4 and Arduino C++.

This project controls three LEDs (Red, Green, and Blue) sequentially. Only one LED remains ON at a time while the other two remain OFF.

The project demonstrates basic GPIO output control, sequential execution, variables, and timing functions.

## Project Objectives
- Understand multiple GPIO output configurations.
- Control multiple LEDs independently.
- Learn sequential execution in Arduino C++.
- Understand the `digitalWrite()` and `delay()` functions.
- Practice embedded programming using ESP32.

## Components Required
| Component | Quantity |
|---|---:|
| ESP32 DevKit V4 | 1 |
| Red LED | 1 |
| Green LED | 1 |
| Blue LED | 1 |
| 220Ω Resistors | 3 |
| Breadboard | 1 |
| Jumper Wires | As required |

## GPIO Pin Configuration

| LED | ESP32 GPIO |
|---|---:|
| Red LED | GPIO 5 |
| Green LED | GPIO 4 |
| Blue LED | GPIO 2 |

Each LED is connected to its GPIO pin through a 220Ω current-limiting resistor. All LED cathodes are connected to GND.

## Working Principle

The ESP32 controls the LEDs in the following sequence:

1. Red LED ON; Green and Blue LEDs OFF.
2. Green LED ON; Red and Blue LEDs OFF.
3. Blue LED ON; Red and Green LEDs OFF.
4. The sequence repeats continuously.

Each LED remains ON for 200 milliseconds before the controller moves to the next LED.

## Circuit Diagram

![ESP32 Multiple LED Controller Circuit](circuit%203.PNG)

## Simulation Result

![ESP32 Multiple LED Controller Simulation](simulation%203.PNG)

## Wokwi Simulation
[Open Project in Wokwi]([https://wokwi.com/](https://wokwi.com/projects/482871227750833153)

## Programming Concepts Learned
- Variable declaration using `int`.
- `setup()` and `loop()` functions.
- GPIO configuration using `pinMode()`.
- Digital output control using `digitalWrite()`.
- HIGH and LOW logic states.
- Sequential execution.
- Timing control using `delay()`.

## Development Environment
- **Microcontroller:** ESP32 DevKit V4
- **Programming Language:** Arduino C++
- **Simulation Platform:** Wokwi
- **IDE:** Wokwi Online Simulator

## Project Status
**Completed**

This project is part of my Embedded Programming learning roadmap, focused on developing practical ESP32 and firmware programming skills.
