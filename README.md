# Custom-RC-Controller (In the works)
<img width="1040" height="591" alt="image" src="https://github.com/user-attachments/assets/1089fb8f-0767-4170-bc23-43ee4bc1c185" />
**Electrical Hardware Design is complete, firmware design & ergonomic design currently in the works**

A custom-designed radio controller for wireless drone operation, built around the STM32F405 microcontroller and ExpressLRS (ELRS) communication protocol.
The project combines embedded systems, PCB design, power management, wireless communication, and mechanical design to develop a functional RC transmitter from scratch.

## Project Overview

The transmitter is designed to provide precise, reliable, and customizable control of a quadcopter. It features a modular hardware architecture consisting of a main processing PCB and a dedicated user interface PCB.

The architecture simplifies assembly, troubleshooting, maintenance, and future hardware upgrades.

## Key Features

- STM32F405RGT6 ARM Cortex-M4 microcontroller
- ExpressLRS wireless communication
- Dual Hall-effect gimbals for four-axis control
- 1.54-inch ST7789 TFT display with 240 × 240 resolution
- Dedicated arm/disarm switch
- Three-position flight mode selector
- Altitude and position hold control
- Dual adjustable sensitivity sliders
- Programmable auxiliary buttons
- LED status indicators
- USB-C communication interface
- SWD programming and debugging interface
- Battery voltage monitoring
- Custom two-layer PCBs
- Modular hardware architecture

## Hardware Architecture

The transmitter consists of two custom PCBs connected through JST-PH connectors.

### Main PCB
<img width="1365" height="719" alt="image" src="https://github.com/user-attachments/assets/531d9014-cca6-42ed-beff-699a5dfcb100" />

The main PCB handles processing, power management, communication, and analog signal acquisition.

Its primary functions include:

- Microcontroller processing
- Voltage regulation and power distribution
- ELRS module communication
- Analog gimbal signal acquisition and filtering
- Battery voltage measurement
- USB communication
- Communication with the user interface PCB

### User Interface PCB
<img width="1365" height="721" alt="image" src="https://github.com/user-attachments/assets/1a90fdf9-7033-4328-9e6f-741204647599" />

The user interface PCB handles the physical controls and display.

It includes:

- TFT display interface
- Arm/disarm switch
- Flight mode selector
- Hold function button
- Auxiliary buttons
- Sensitivity sliders
- Status LEDs

## Major Hardware Components

| Component | Specification |
|---|---|
| Microcontroller | STM32F405RGT6 |
| Wireless transmitter | Jumper AION Nano ELRS |
| Display | ST7789 1.54-inch TFT |
| Gimbals | Dual Hall-effect gimbals |
| Voltage regulator | TPS563201DDCR |
| Battery | 2S 3300mAh Li-ion |
| System voltage | 3.3V |
| Crystal oscillator | 8 MHz |
| USB interface | USB-C 2.0 |
| USB ESD protection | USBLC6-2SC6 |
| PCB construction | Two-layer FR4 |
| PCB design software | KiCad |

## Power Management

The transmitter is powered by a 2S lithium-ion battery with a nominal voltage of 7.4V and a maximum charged voltage of 8.4V.

The power architecture includes:

- Resettable PTC fuse for overcurrent protection
- Main power switch
- TPS563201 synchronous buck converter
- Dedicated ELRS power branch
- Bulk and local decoupling capacitors
- ADC-based battery voltage monitoring
- Removable zero-ohm isolation resistor for initial power supply testing

The buck converter supplies the regulated 3.3V rail, while the ELRS module receives power through a separate battery-powered branch.

## Communication Interfaces

| Interface | Application |
|---|---|
| SPI | TFT display communication |
| UART | ExpressLRS communication |
| ADC | Gimbals, sensitivity sliders and battery monitoring |
| GPIO | Switches, buttons and LED indicators |
| USB | Configuration and firmware communication |
| SWD | Programming and debugging |

## PCB Design

Both PCBs were designed using KiCad.

The PCB development process included:
- Circuit Schematic Design
- Component selection and datasheet analysis
- Custom footprint development
- Power consumption calculations
- Component placement and routing
- Ground-plane management
- Analog signal filtering
- Power supply decoupling
- Electrical and design rule verification
- 3D visualization

Particular attention was given to power distribution, signal integrity, microcontroller decoupling and crystal oscillator placement.

## Software and Firmware

Planned firmware functionality includes (In the works currently):

- Gimbal calibration
- Analog input filtering
- CRSF communication with the ELRS transmitter
- Configurable control sensitivity
- Flight mode selection
- Arming and disarming logic
- Battery voltage monitoring and low-battery warnings
- TFT graphical user interface
- Programmable auxiliary controls
- Communication failsafe handling

## Tools and Technologies

- KiCad
- STM32
- ARM Cortex-M4
- Embedded C/C++ (planned firmware)
- ExpressLRS
- CRSF
- SPI, UART, ADC, GPIO, USB and SWD
- PCB design and manufacturing
- Embedded systems engineering


## Future Development

The transmitter will eventually be integrated with a custom STM32-based flight controller, forming a complete drone control ecosystem developed by me.

## Project Objectives

This project demonstrates the practical application of:

- Embedded systems engineering
- Electronic hardware design
- PCB development
- Power electronics
- Wireless communication
- Hardware and software integration
- Design for manufacturing
- System-level engineering

The long-term objective is to develop a complete, customizable drone control system with independently designed transmitter and flight controller hardware.
