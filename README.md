# 🚀 STM32 Finite State Machine-Based Control System

## 📌 Overview

This project implements a **multi-mode embedded control system** on an STM32 microcontroller using a **Finite State Machine (FSM) architecture**.

The system demonstrates how complex embedded behavior can be structured using:

* **States**
* **Events**
* **Non-blocking design**

It integrates multiple subsystems including:

* UART communication (Bluetooth & Keyboard)
* ADC with DMA (Potentiometer input)
* PWM motor control
* Ultrasonic distance sensing (non-blocking FSM)
* GPIO interrupts (button control)

> The goal of this project is to transition from **blocking, sequential code** to a **fully event-driven and state-based embedded system**. 

---

## 🧠 Core Concept: Finite State Machine (FSM)

The system is structured around two main FSM layers:

### 1. 🔄 Mode FSM (High-Level Control)

Controls the **operating mode** of the system:

```c
typedef enum {
    BLUETOOTH_MODE = 0,
    KEYBOARD_MODE,
    POT_MODE,
    BUTTONS_MODE
} Current_mode;
```

Each mode defines how the system behaves and which inputs control the motor.

---

### 2. ⚡ Event-Driven Execution

Events are generated asynchronously via:

* UART interrupts
* ADC DMA completion
* GPIO interrupts

```c
typedef enum {
    EVENT_NONE,
    UART_BLUETOOTH,
    UART_KEYBOARD,
    ADC_POT_MODE,
    GPIO_BUTTONS_MODE
} Event_t;
```

The main loop reacts only when events occur:

```c
if(event == UART_BLUETOOTH){
    event = EVENT_NONE;
    // handle event
}
```

---

## 📡 Ultrasonic Sensor FSM (Non-Blocking)

A dedicated FSM replaces traditional blocking delay-based measurement.

### States:

```c
typedef enum {
    US_Idle,
    US_Trigger_Low,
    US_Trigger_High,
    US_Rising_Wait,
    US_Falling_Wait,
    US_Done
} Us_State;
```

### Key Features:

* No `HAL_Delay()` used
* Uses timer-based microsecond tracking
* Fully non-blocking
* Runs alongside other system tasks

---

## ⚙️ System Modes

### 🔵 Bluetooth Mode

* Receives PWM duty cycle via UART1
* Updates motor speed

---

### ⌨️ Keyboard Mode

* Receives numeric input via UART2
* Parses and applies duty cycle

---

### 🎛️ Potentiometer Mode

* Uses ADC + DMA for analog input
* Adjusts motor speed
* Integrates ultrasonic distance feedback

---

### 🔘 Buttons Mode

* GPIO interrupts control duty cycle increment/decrement
* Fully interrupt-driven

---

## 🔁 Main Loop Behavior

The system runs a **non-blocking infinite loop**:

```c
while(1)
{
    switch(current_mode)
    {
        // Handle modes based on events
    }
}
```

### Key Properties:

* ❌ No blocking delays
* ✅ Event-driven execution
* ✅ Responsive system behavior

---

## ⚡ Interrupt Usage

| Peripheral        | Purpose                  |
| ----------------- | ------------------------ |
| UART RX Interrupt | Receive commands         |
| ADC DMA Complete  | Signal new data          |
| GPIO EXTI         | Mode switching & buttons |
| Timer             | Microsecond timing       |

---

## 🧩 Design Highlights

### ✅ Non-Blocking Architecture

* No `HAL_Delay()` in runtime logic
* Timing handled via counters and FSM states

---

### ✅ Event-Driven Design

* Interrupts generate events
* Main loop reacts accordingly

---

### ✅ Modular FSM Design

* Separate FSM for:

  * Mode control
  * Ultrasonic sensing

---

### ✅ Real-Time Responsiveness

* System continues running while waiting
* Multiple subsystems operate concurrently

---

## ⚠️ Known Considerations

* `duty` is unsigned → underflow must be handled carefully
* UART receive is re-triggered inside control functions
* ADC DMA is started dynamically (can be optimized)

---

## 🚀 Learning Outcomes

This project demonstrates:

* Transition from **blocking → non-blocking design**
* Practical use of **Finite State Machines**
* Integration of **interrupt-driven systems**
* Real-world embedded system structuring

---

## 🔮 Future Improvements

* Convert ultrasonic to **Input Capture-based FSM**
* Refactor into modular files:

  * `fsm.c`, `ultrasonic.c`, `control.c`
* Introduce **FreeRTOS (task + FSM hybrid)**
* Add power optimization (sleep modes)

---

## 🎯 Conclusion

This project showcases how FSMs can be used to:

> Transform embedded systems from simple loops into **scalable, responsive, and professional designs**.

It forms a strong foundation for:

* Real-time systems
* RTOS-based architectures
* Advanced embedded applications

---
