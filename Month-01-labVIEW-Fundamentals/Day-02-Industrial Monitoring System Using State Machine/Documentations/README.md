Day 02 – Industrial Monitoring System Using State Machine

Project Overview

This project implements a simulated Industrial Temperature Monitoring System using LabVIEW's State Machine architecture. The objective is to understand structured program execution, state transitions, data storage using shift registers, threshold-based monitoring, and alarm handling.

The system simulates temperature acquisition and compares the measured value against a configurable temperature limit.

Objectives

- Understand State Machine architecture in LabVIEW.
- Implement state management using an Enum.
- Use While Loop and Case Structure.
- Understand Shift Register data storage.
- Simulate temperature acquisition.
- Implement temperature threshold monitoring.
- Handle alarm conditions.
- Control loop execution timing using Wait (ms).

States Implemented

State| Description
INIT| Initializes the monitoring system
ACQUIRE| Generates a simulated temperature measurement
PROCESS| Compares temperature against the configured limit
DISPLAY| Updates measurement and status indicators
ALARM| Handles high-temperature conditions
STOP| Handles system shutdown

State Machine Flow

INIT → ACQUIRE → PROCESS → DISPLAY

- Normal condition: DISPLAY → ACQUIRE
- High temperature: DISPLAY → ALARM
- Alarm condition persists: ALARM → ALARM
- Temperature returns to normal: ALARM → ACQUIRE
- Stop request: → STOP

Front Panel Components

- Temperature Limit (°C) – Numeric Control
- Measured Temperature – Numeric Indicator
- System Status – String Indicator
- Current State – String Indicator
- Stop Monitoring – Boolean Control

LabVIEW Concepts Practiced

- While Loop
- Case Structure
- Enum (Enumeration)
- Shift Registers
- Numeric functions
- Boolean logic
- Comparison functions
- Select function
- State transitions
- Loop timing using Wait (ms)

Simulation Details

The temperature value is generated using a random number function and scaled to simulate a temperature range of approximately 0–100 °C.

The generated temperature is compared against the configured temperature limit to determine whether the system is operating normally or should enter an alarm state.

Note: This is a software simulation. No physical temperature sensor or DAQ hardware is connected at this stage.

Current Development Status

- [x] State Machine architecture setup
- [x] Enum-based state management
- [x] Simulated temperature generation
- [x] Temperature threshold comparison logic
- [x] Alarm state design
- [x] Loop timing configuration
- [x] Complete functional testing
- [X] Verify alarm recovery behavior
- [X] Verify Stop button and graceful shutdown
- [X] Final screenshots and documentation

Future Improvements

- Integrate a real temperature sensor or DAQ.
- Add a real-time temperature trend chart.
- Implement data logging.
- Add alarm timestamps.
- Improve fault handling.
- Add sensor disconnection detection.
- Generate measurement reports.

Repository

GitHub: https://github.com/purushothaman080/LabVIEW-Mastery-2026

---

Learning LabVIEW through practical, industry-oriented projects — one project at a time.