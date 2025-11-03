# 🎮 Joystick-Controlled Bidirectional DC Motor System

An **Arduino-based project** that controls a **DC motor’s speed and direction** using an **analog joystick** and **L293D motor driver**. The system translates joystick movement into **PWM signals** for smooth and proportional motor control, supporting **real-time direction reversal** and **gradual acceleration**.

---

## 🚀 Features

- 🕹️ **Joystick Control:** Real-time motor control through analog joystick input.  
- 🔁 **Bidirectional Motion:** Forward and reverse operation using L293D H-Bridge.  
- ⚙️ **PWM Speed Regulation:** Smooth and proportional control based on joystick deflection.  
- 📡 **Serial Monitoring:** Live feedback for joystick values and motor speed response.  
- 🧭 **Dynamic Mapping:** Converts joystick range to motor speed dynamically for precise control.  

---

## 🧠 Concepts Used

- PWM (Pulse Width Modulation) for analog speed control  
- Analog joystick interfacing with Arduino  
- H-Bridge configuration using L293D motor driver  
- Mapping analog input range to PWM output  
- Serial communication for data monitoring  

---

## 🧩 Components

| Component | Description |
|------------|-------------|
| 🟦 **Arduino Uno** | Microcontroller for reading joystick input and generating PWM |
| ⚙️ **L293D Motor Driver IC** | Dual H-Bridge driver for bidirectional control |
| 🔄 **DC Motor** | Load to test direction and speed control |
| 🎮 **Joystick Module** | Provides analog X-axis values for speed and direction |
| 🔌 **Power Supply** | External 9V/12V source for motor operation |
| 💻 **Serial Monitor** | Displays live joystick and PWM values |

---

## 🔧 Working Principle

> The joystick provides an analog voltage on the X-axis that determines both **direction** and **speed**. The Arduino reads this input, maps it into PWM values, and sends control signals to the L293D driver to rotate the motor forward or backward. The further the joystick moves from center, the faster the motor runs.


