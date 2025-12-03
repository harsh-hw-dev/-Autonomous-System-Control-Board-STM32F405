🛰️ Autonomous System Control Board – STM32F405

A high-performance autonomous control board designed for robotics, UAVs, automation, and embedded control applications. Built around the powerful STM32F405RG microcontroller, this board integrates robust power management, rich peripheral interfaces, and multiple sensor connections for reliable real-time operation.

🔍 Key Features

✅ STM32F405RG (Cortex-M4 @ 168 MHz)

✅ USB Type-C Interface with ESD & Overcurrent Protection

✅ Wide Input Power Range (8V – 24V, 2S–5S Battery Support)

✅ High-Efficiency 5V Buck Regulator (MP1584EN)

✅ Low-Noise 3.3V LDO (ME6211C33M5G)

✅ MPU-9250 9-Axis IMU

✅ BMP280 Temperature, Humidity & Pressure Sensor

✅ External SPI EEPROM (25LC1024 – 1Mbit)

✅ 4× ESC PWM Outputs

✅ 4× Servo Outputs

✅ GPS, Telemetry & User UART Ports

✅ SWD Debug Interface + Reset Button

✅ Status LEDs + Buzzer Output

⚡ Power Architecture
Rail	Source	Purpose
VIN (8–24V)	Battery / External Supply	Main Input
5V	MP1584 Buck Converter	ESCs, Servos, USB
3.3V	ME6211C33 LDO	MCU, Sensors, EEPROM

USB-C protected using USBLC6 ESD diode + fuse

Power-on indicator LED included

🧠 Microcontroller – STM32F405

ARM Cortex-M4 with FPU

External crystal oscillator

Full SWD debugging interface

Boot configuration jumper

Proper decoupling capacitors on all VDD & VCAP pins

🛰️ Sensor Interfaces
✅ IMU – MPU-9250

I2C Interface

Interrupt pin connected to MCU

Dedicated 3.3V filtering

✅ Environmental Sensor – BMP280

I2C Interface

Measures:

Temperature

Pressure

Humidity

💾 External Memory

25LC1024 SPI EEPROM

Connected via:

SPI1_CS

SPI1_SCK

SPI1_MOSI

SPI1_MISO

Used for permanent parameter storage

🎮 Motor & Actuator Control
ESC Outputs (PWM – 5V Logic)

ESC1

ESC2

ESC3

ESC4

Servo Outputs (PWM – 5V Logic)

SERVO1

SERVO2

SERVO3

SERVO4

📡 Communication Ports
Interface	Purpose
USB Type-C	Firmware upload & data
USART2	GPS
USART3	Telemetry
UART5	External device
I2C1	IMU + BMP280
I2C3	User expansion
🛠️ Debugging & User Interface

✅ SWD Programming Header

✅ NRST Push Button

✅ 4 Status LEDs

Red

Green

Blue

Yellow

✅ Active Buzzer Output

✅ User I2C Connector

✅ GPIO Expansion Header

📂 Project Status

✅ Schematic Design — Completed

⏳ PCB Layout & Routing — In Progress

⏳ Fabrication & Testing — Pending

🧪 Applications

🛩️ UAV Flight Controller

🤖 Autonomous Robotics

🚗 Mobile Robots

🏭 Industrial Automation

🔬 Embedded Research Platforms

👨‍💻 Designed By

Harsh Saini
Electronics & Embedded Systems Engineer
India 🇮🇳
