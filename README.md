# 🏠 Arduino-Based Smart Home Automation & Security System

## 📌 Project Overview

**Smart Home Automation System** is an Arduino UNO-based project designed to automate and monitor different home appliances and safety conditions using multiple sensors and output devices.

The system uses an **LM35 Temperature Sensor, PIR Sensor, LDR, MQ-5 Gas Sensor, Flame Sensor, and Ultrasonic Sensor** to monitor temperature, human movement, light conditions, gas leakage, fire detection, and water level.

Based on the sensor readings, the Arduino automatically controls a **DC fan, LED indicators, buzzer, and servo motor**.

A **16×2 I2C LCD Display** is used to display the water level information.

This project demonstrates how embedded systems and sensor interfacing can be used to improve home automation, security, and safety.

---

## 🎯 Objectives

* Monitor room temperature using an LM35 sensor.
* Automatically control a fan based on temperature.
* Detect human movement using a PIR sensor.
* Open and close the door automatically using a servo motor.
* Detect day and night conditions using an LDR sensor.
* Automatically control lighting based on ambient light.
* Detect gas leakage using an MQ-5 gas sensor.
* Detect fire using a flame sensor.
* Monitor water level using an ultrasonic sensor.
* Display water level information on a 16×2 I2C LCD.
* Gain practical experience in Arduino programming and sensor interfacing.

---

## 🛠️ Components Used

| Component | Purpose |
|---|---|
| Arduino UNO | Main microcontroller |
| LM35 Temperature Sensor | Measures room temperature |
| PIR Sensor | Detects human movement |
| LDR Sensor | Detects light conditions |
| MQ-5 Gas Sensor | Detects gas leakage |
| Flame Sensor | Detects fire |
| Ultrasonic Sensor (HC-SR04) | Measures water level |
| Servo Motor | Automatic door opening and closing |
| Relay Module | Controls the DC fan |
| DC Fan (12V) | Temperature-based cooling |
| Buzzer | Gas leakage alert |
| LEDs | Human, night, and fire indication |
| 16×2 I2C LCD | Displays water level |
| Jumper Wires | Circuit connections |
| Power Supply | Provides power to the circuit |

---

## 🔌 Pin Connections

| Component | Arduino Pin |
|---|---|
| LM35 Temperature Sensor | A0 |
| PIR Sensor | D8 |
| LDR Sensor | D9 |
| MQ-5 Gas Sensor | D10 |
| Flame Sensor | D11 |
| Ultrasonic Trigger | D12 |
| Ultrasonic Echo | A1 |
| Fan Relay Module | D2 |
| Human Detection LED | D3 |
| Buzzer | D4 |
| Servo Motor | D5 |
| Night Detection LED | D6 |
| Flame Detection LED | D7 |
| Water Level LED | D13 |
| LCD SDA | A4 |
| LCD SCL | A5 |

> **Note:** The I2C LCD uses the Arduino UNO's I2C communication pins: SDA = A4 and SCL = A5.

---

## ⚙️ Working Principle

The Arduino continuously monitors all connected sensors and controls the output devices according to the detected conditions.

### 1. 🌡️ Temperature-Based Fan Control

**Input:** LM35 Temperature Sensor (A0)  
**Output:** DC Fan through Relay Module (D2)

The LM35 sensor measures the surrounding temperature and sends an analog voltage to the Arduino.

The Arduino converts the analog reading into temperature.

* If the temperature is above 25°C, the fan turns ON.
* If the temperature is 25°C or below, the fan turns OFF.

This provides automatic temperature-based fan control.

### 2. 🚶 Human Detection & Automatic Door Control

**Input:** PIR Motion Sensor (D8)  
**Outputs:** LED (D3) and Servo Motor (D5)

The PIR sensor detects human movement.

* When human movement is detected:
  * The LED turns ON.
  * The servo motor rotates to 180° to open the door.
* When no movement is detected:
  * The LED turns OFF.
  * The servo motor returns to 0° to close the door.

This demonstrates automatic human detection and door automation.

### 3. 💡 Automatic Day/Night Lighting

**Input:** LDR Sensor (D9)  
**Output:** LED (D6)

The LDR sensor detects the surrounding light condition.

* When darkness is detected (LOW), the LED turns ON.
* When daylight is detected (HIGH), the LED turns OFF.

This provides automatic lighting control based on ambient light.

### 4. 🔥 Gas Leakage Detection

**Input:** MQ-5 Gas Sensor (D10)  
**Output:** Buzzer (D4)

The MQ-5 sensor is used to detect combustible gases.

* When gas is detected (LOW digital output), the buzzer turns ON.
* When no gas is detected (HIGH digital output), the buzzer turns OFF.

This provides an audible alert when gas leakage is detected.

### 5. 🚨 Flame Detection

**Input:** Flame Sensor (D11)  
**Output:** LED (D7)

The flame sensor detects fire conditions.

* When a flame is detected (HIGH), the LED turns ON.
* When no flame is detected (LOW), the LED turns OFF.

This provides a visual indication of fire detection.

### 6. 💧 Water Level Monitoring

**Input:** Ultrasonic Sensor (Trigger: D12, Echo: A1)  
**Outputs:** 16×2 I2C LCD and LED (D13)

The ultrasonic sensor measures the distance between the sensor and the water surface.

The Arduino calculates an approximate water level percentage using the measured distance.

```cpp
int water = distance / 4;
int water_percentage = 100 - water;
```

The calculated water level is displayed on the LCD.

Example:

```text
Waterlevel 75%
```

* When the calculated water level exceeds 95%, the LED on pin D13 turns ON.
* Otherwise, the LED remains OFF.

This demonstrates ultrasonic distance measurement and water level monitoring.

> **Note:** The current percentage calculation is an approximation. Accurate water level measurement requires calibration based on the actual tank dimensions and sensor mounting position.

---

## 🖥️ LCD Display

A 16×2 I2C LCD is used to display the calculated water level.

Example:

```text
Waterlevel 75%
```

The LCD uses I2C communication to reduce the number of Arduino connections.

---

## 💻 Software & Technologies

* Arduino IDE
* Embedded C/C++
* Arduino UNO
* Digital Input/Output
* Analog Input
* I2C Communication
* Sensor Interfacing
* Servo Motor Control
* Relay Control
* Ultrasonic Distance Measurement

### Libraries Used

```cpp
#include <Servo.h>
#include <Wire.h>
#include <LiquidCrystal_I2C.h>
```

---

## 🧠 Skills Demonstrated

This project helped me gain practical experience in:

* Arduino programming
* Embedded C/C++
* Microcontroller programming
* Analog and digital sensor interfacing
* LM35 temperature sensor interfacing
* PIR motion detection
* LDR-based automatic lighting
* MQ-5 gas sensor interfacing
* Flame sensor interfacing
* Ultrasonic distance measurement
* Servo motor interfacing
* Relay module control
* I2C LCD interfacing
* Hardware connections and debugging
* Combining multiple sensors and actuators in one embedded system

---

## 🔮 Future Improvements

The project can be further improved by adding:

* 📡 Wi-Fi connectivity using ESP32
* 📱 Mobile application control
* ☁️ Cloud-based monitoring
* 📲 Remote appliance control
* 📩 SMS or mobile notifications for gas and fire alerts
* 📊 Real-time temperature and water level monitoring
* 🔐 Password-based smart door access
* 🔋 Solar-powered operation
* 🏠 Integration with voice assistants

---

## 👨‍💻 Author

**Ananth Panneerselvam**

BE – Electronics & Communication Engineering

Interested in **Embedded Systems, Embedded C, Arduino Programming, Microcontrollers, and Electronics**.

GitHub: [Ananth204](https://github.com/Ananth204)

---

## ⭐ Project Highlights

> A practical Arduino-based Smart Home Automation project demonstrating **multi-sensor interfacing, automatic appliance control, human detection, gas and fire monitoring, servo motor control, and ultrasonic water level measurement**.

If you find this project useful, feel free to ⭐ the repository!

