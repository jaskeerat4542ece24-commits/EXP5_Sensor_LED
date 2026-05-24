# STM32 Super Loop Embedded Architecture

This repository contains an embedded C project developed for the STM32 Nucleo-F446RE development board. The project demonstrates a foreground-background cooperative multitasking system using a non-blocking super loop structure to concurrently handle LED blinking, push-button polling, and analog sensor data acquisition.

---

## Project Overview

The core objective of this project is to execute multiple periodic activities sequentially without using a Real-Time Operating System (RTOS) or blocking delay structures (like `HAL_Delay()`).

* **Architecture:** Foreground-Background. The SysTick timer operates in the foreground to provide a reliable hardware timebase (`HAL_GetTick()`). The main application code runs in the background loop.
* **Concurrency Method:** Separate software counters track the elapsed time for individual tasks, allowing each routine to run at its own unique, predetermined interval.
* **Tasks Implemented:**
  * Task 1: Periodic onboard LED blinking (PA5) every 500 ms.
  * Task 2: Digital input sampling of the onboard User Push Button (PC13).
  * Task 3: Analog data acquisition via an Infrared (IR) sensor interfaced with ADC1 (PA0) sampled every 200 ms.

---

## Hardware Requirements

* Development Board: STM32 Nucleo-F446RE (ARM Cortex-M4)
* External Components: Infrared (IR) Sensor, Breadboard, and Jumper wires
* Connectivity: USB Type-A to Mini-B cable (for programming and debugging)

---

## Hardware & Peripheral Configuration

Peripherals are initialized using STM32CubeMX according to the following mapping:

| Peripheral / Component | MCU Pin | Configuration Mode | Function |
| :--- | :--- | :--- | :--- |
| **User LED (LD2)** | `PA5` | GPIO Output | Status Indicator |
| **Push Button (B1)** | `PC13` | GPIO Input (Pull-Up) | Digital Input Capture |
| **IR Sensor** | `PA0` | `ADC1_IN0` | Analog Voltage Input |

### Clock Tree Configuration
* **Clock Source:** Internal oscillator configured via RCC (Bypass Mode).
* **System Frequency:** Optimized and scaled to a stable maximum frequency of **84 MHz**.

---

## Software Architecture & Implementation

Instead of blocking the CPU execution window, separate independent timing counters handle scheduling. When a specific threshold is hit, the application executes that block of code and resets its corresponding tracking counter.

```c
/* ---------- Global handles & variables ---------- */
ADC_HandleTypeDef hadc1;
volatile uint32_t led_counter_ms = 0;
volatile uint32_t button_counter_ms = 0;

/* ---------- Background Super Loop Execution ---------- */
while (1)
{
    // Tasks run sequentially inside the while(1) loop
    // Check timing counters against preset periods to isolate tasks
    // Each task remains short and non-blocking to prevent execution starvation
}
