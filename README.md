# 🔬 Microcontrollers Course: Practical Assignments and Final Project

This repository gathers all the **practical assignments** and the **final project** developed for the Microcontrollers course. The practices progressively explore the peripherals of the **STM32F103** microcontroller, from basic GPIO to PWM and serial communication. 🚀

---

## 📚 Table of Contents

- [Practice 0: Low-Power Blinking LED](#-practice-0--low-power-blinking-led)
- [Practice 1: GPIO (Polling)](#-practice-1--gpio-polling)
- [Practice 2: External Interrupts](#-practice-2--external-interrupts)
- [Practice 3: SysTick](#-practice-3--systick)
- [Practice 4: Timer](#-practice-4--timer)
- [Practice 5: PWM](#-practice-5--pwm)
- [Practice 7: PWM + USART](#-practice-7--pwm--usart)
- [Final Project](#-final-project--digital-thermometer)

---

## 💡 Practice 0: Low-Power Blinking LED

Implementation of a blinking LED using an **energy-saving strategy**. 🔋

---

## 🔘 Practice 1: GPIO (Polling)

Connect **3 push buttons** and **3 LEDs** to the STM32F103. Each push button turns on a different LED using **polling** (reading the pin state continuously).

**Concepts:** GPIO input/output, polling.

---

## ⚡ Practice 2: External Interrupts

Using again 3 push buttons and an **RGB LED** (or 3 separate LEDs), each button **toggles (XOR)** the state of one LED. Every button uses a **different external interrupt**.

**Concepts:** EXTI, interrupt handlers, bit toggling with XOR.

---

## ⏱️ Practice 3: SysTick

Use the **SysTick** timer to alternately turn on all color combinations of an RGB LED, with a **1-second interval** between them:

`Off → Red → Green → Blue → Yellow → Cyan → Purple → White`

**Concepts:** SysTick, periodic interrupts, RGB color mixing.

---

## 🕒 Practice 4: Timer

Use a hardware **timer** to **blink twice** each color combination of an RGB LED:

`Red, Green, Blue, Yellow, Cyan, Purple, White`

**Concepts:** general-purpose timers, update interrupts.

---

## 🌈 Practice 5: PWM

Use the microcontroller's **PWM** to slowly **fade in and fade out** each color combination of an RGB LED:

`Red, Green, Blue, Yellow, Cyan, Purple, White`

> ⚠️ **Restrictions:** the use of `delay` or similar functions is **not allowed**. A **second timer** must be configured to vary the duty cycle.

**Concepts:** PWM channels, duty cycle, multiple timers.

---

## 🎛️ Practice 7: PWM + USART

Control the **duty cycle** of the PWM channels connected to an RGB LED through **USART**. The STM32 recognizes the following commands:

| Command | Description |
|---------|-------------|
| `rXX\n` or `RXX\n` | Sets the **red** channel duty cycle to `XX` (00 to 99) 🔴 |
| `gXX\n` or `GXX\n` | Sets the **green** channel duty cycle to `XX` (00 to 99) 🟢 |
| `bXX\n` or `BXX\n` | Sets the **blue** channel duty cycle to `XX` (00 to 99) 🔵 |
| `d\n` or `D\n` | **Toggles** the demonstration mode (same behavior as Practice 5) 🌈 |

**Notes:**
- Every command ends with the `\n` character.
- While in **demonstration mode**, the STM32 **ignores all other commands**.
- On **Windows**, it is suggested to add `\r` at the end of the command and use it as the terminator.

**Concepts:** USART, command parsing, PWM control.

---

## 🌡️ Final Project: Digital Thermometer

A **digital thermometer** using the **MLX90614** infrared temperature sensor, implemented with the **I2C** and **UART** protocols. 🧪

| Protocol | Purpose |
|----------|---------|
| **I2C** | Communication with the MLX90614 sensor |
| **UART** | Serial output of the temperature readings |

---

## 🧰 Tools and Concepts

- 🧠 **Microcontroller:** STM32F103
- 🔌 **Peripherals:** GPIO, EXTI, SysTick, Timers, PWM, USART, I2C
- 💡 **Components:** push buttons, LEDs, RGB LED, MLX90614 sensor

---

## 👤 Author

Developed by **Davyd J. Pinheiro** 🙋
