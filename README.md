# STM32-Based Two-Axis Gimbal

**Individual Project | ETH Zurich – Embedded Systems | October – December 2026**
## Project Demo
[Watch the project demonstration on YouTube](https://youtu.be/pTVfNcekO6E)

## Overview

Design and implementation of a two-axis gimbal for active roll and pitch stabilization, combining mechanical design, embedded systems, sensor fusion and feedback control. The project serves as a foundation for future integration into a custom quadcopter platform.

## Technical Highlights

- Mechanical design and assembly in Onshape
- Rapid prototyping using 3D printing
- STM32-based real-time embedded control in C
- Integration of two IMUs via SPI and I2C
- Accelerometer-only and complementary filter-based orientation estimation
- Feedforward and PID feedback control
- PWM servo actuation using a PCA9685
- Energy optimization through sleep mode and DMA
- Experimental performance evaluation and CPU profiling

## Mechanical Design

The two-axis mechanism was designed in Onshape, manufactured using 3D printing and assembled with two micro servos.

<img width="1620" height="1112" alt="Gimbal CAD assembly" src="https://github.com/user-attachments/assets/dc22fe65-432b-439a-b95b-86b19e9b2b56" />

<img width="1364" height="910" alt="Gimbal roll axis" src="https://github.com/user-attachments/assets/8f5d3654-03c8-4813-be3a-217e96dbc3ee" />

## Embedded Systems & Electronics

- STM32L476 microcontroller with PBL-Shield (from Project Based Learning lab)
- Onboard IMU via SPI
- External IMU mounted on the end-effector via I2C
- PCA9685 PWM controller
- Timer-triggered control loop at 100 Hz
- Interrupt-based scheduling
- DMA-based sensor data acquisition
- CPU sleep mode
- DWT cycle counter for performance profiling

## Control & Orientation Estimation

Two orientation estimation algorithms were implemented and compared:

1. **Accelerometer-only estimation**
2. **Complementary filter combining accelerometer and gyroscope measurements**

The estimated orientations of the base and end-effector are used for feedforward and PID feedback control.

## Performance Evaluation

Both implementations were evaluated under static and dynamic conditions using the RMS angular velocity of the end-effector as a stabilization metric.

| Condition | ACC Only | Complementary | RMS Reduction |
|---|---:|---:|---:|
| Static | 284.99 °/s | 1.25 °/s | 99.6% |
| Dynamic | 271.81 °/s | 28.60 °/s | 89.5% |

<img width="2197" height="1333" alt="gimbal_raw_comparison" src="https://github.com/user-attachments/assets/5843ec58-91cd-48a9-b3bd-f21bfc950941" />

The complementary filter significantly improved stabilization and reduced unwanted oscillations.

## Energy Optimization

CPU execution times were measured using the DWT cycle counter. MCU energy consumption was estimated over a sampling period of 10 ms.

<img width="1359" height="516" alt="energy" src="https://github.com/user-attachments/assets/f2e8468c-8623-421f-b10a-a08679ed1152" />

<img width="1345" height="538" alt="DMA_energy" src="https://github.com/user-attachments/assets/b74a8e44-07fd-49a2-9658-78b7c54cde43" />

| Implementation | Energy per Cycle | Energy Saving |
|---|---:|---:|
| Always Active | 400.00 µJ | – |
| ACC + Sleep | 84.39 µJ | 78.90% |
| Complementary + Sleep | 116.89 µJ | 70.78% |
| Complementary + Sleep + DMA | 48.99 µJ | 87.75% |

Combining DMA and sleep mode reduced estimated MCU energy consumption by almost 88% compared to always-active operation.

## Project Status

**Completed – December 2026**

- Mechanical prototype manufactured and assembled
- Embedded control implemented and experimentally validated
- Orientation estimation algorithms compared
- Energy optimization and performance analysis completed
