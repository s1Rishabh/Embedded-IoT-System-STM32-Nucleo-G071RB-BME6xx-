# Embedded-IoT-System-STM32-Nucleo-G071RB-BME6xx-

Overview

A low-power environmental sensing node using STM32 Nucleo-G071RB and a Bosch BME6xx (e.g., BME680/BME688) for temperature, humidity, and pressure (and gas resistance if supported). The firmware samples via I²C, applies basic calibration/compensation, and streams data over UART; optional FreeRTOS brings periodic sampling and debounced error handling.

Features

📡 I²C driver for BME6xx (addr select 0x76/0x77)

🧪 Periodic sampling with configurable ODR (e.g., 1–10 Hz)

🧮 Compensation & simple moving-average filtering

🧷 Error handling (I²C timeouts, sensor ID check, CRC if using BME680)

🔌 Data output via UART @ 115200 or USB-CDC

🔋 Low-power mode between samples (STOP mode)

🧱 Optional: FreeRTOS tasks & CLI over UART

Hardware

MCU: Nucleo-G071RB (STM32G071RBT6)

Sensor: BME6xx breakout (3.3V)

Wiring (I²C):

SCL → PB8 (I2C1_SCL), SDA → PB9 (I2C1_SDA)

VCC 3.3V, GND GND

Pull-ups: 4.7kΩ on SCL/SDA (often on breakout)

Firmware Stack

SDK: STM32CubeG0

HAL: I2C, UART, GPIO, PWR

RTOS (optional): FreeRTOS

Build: CMake or STM32CubeIDE project
