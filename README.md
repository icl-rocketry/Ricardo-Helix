# Helix — Stepper Controller Board
ESP32-S3 board on the Ricardo bus designed to drive a bipolar stepper motor for workshop winding applications, with adjustable motor current and configurable microstepping.

- Motor power: +16.8 V supply directly connected to the motor driver
- Stepper driver: DRV8434A, integrated dual H-bridges with STEP/DIR control
- Current regulation: PWM-controlled VREF via an RC low-pass filter, targeting a maximum full-scale current of 2.5 A
- Microstepping: configurable microstepping resolution
- Motor interface: 4-pin connector for a two-phase bipolar stepper motor