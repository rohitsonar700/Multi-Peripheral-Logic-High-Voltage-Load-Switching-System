# Multi-Peripheral-Logic-High-Voltage-Load-Switching-System
Implemented a multi-peripheral control system on STM32 featuring finite state machine (FSM) architecture. Integrated relays, buzzers, push buttons, and LED arrays to handle debounced user inputs and execute isolated high-voltage load control safely.

An STM32 control system using Finite State Machine (FSM) architecture to manage non-blocking button debouncing, electromechanical relay switching, and audio-visual state feedback.

---

## 📸 Hardware Setup & Peripheral Interfacing
<img width="413" height="896" alt="Picture" src="https://github.com/user-attachments/assets/1141ee35-f940-471d-8cb0-8ce1e012dcad" />
<img width="600" height="277" alt="Picture2" src="https://github.com/user-attachments/assets/e93d369c-2c0e-4982-8ea5-2a4f10cc7533" />


*Figure 1: Multi-peripheral connections including push switches, status LEDs, buzzer, and relay module.*

---

## 📌 Key Features
* **Finite State Machine Architecture**: Ensures predictable state transitions and isolates control logic from hardware execution.
* **Non-Blocking Debouncing**: Implements software button debouncing to prevent trigger chatter.
* **High-Voltage Load Switching**: Safely controls electromechanical relay channels via optocoupled GPIO outputs.
* **Synchronized Feedback**: Coordinates status LEDs and buzzer alert tones during state changes.

---

## 🛠️ Hardware & Software
* **Microcontroller**: STM32 Nucleo Board
* **Peripherals**: Push Buttons, Status LEDs, Active Buzzer, Relay Module
* **Architecture**: Finite State Machine (FSM)
* **IDE**: STM32CubeIDE
* **Language**: Embedded C

---

## 🔌 Hardware Pinout
| Peripheral | STM32 Pin | Function |
| :--- | :--- | :--- |
| **Push Button** | PC13 | User State Toggle Input |
| **Relay Signal** | PB3 | High-Voltage Load Switching Output |
| **Status LED** | PB4 | Active State Indicator |
| **Buzzer** | PB5 | Audible Alert Pulse |

---

## 🚀 How to Run
1. Clone this repository:
   ```bash
   git clone [https://github.com/rohitsonar700/Multi-Peripheral-Logic-Switching-System.git](https://github.com/rohitsonar700/Multi-Peripheral-Logic-Switching-System.git)
