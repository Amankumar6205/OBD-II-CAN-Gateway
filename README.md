# OBD-II-CAN-Gateway
Design and development of an ESP32-based OBD-II CAN Gateway using KiCad, featuring automotive power protection, CAN bus communication, and wireless connectivity.

OBD-II CAN Gateway

ESP32-Based Automotive CAN-to-Wi-Fi Gateway

1. Project Overview

This project focuses on the design and development of an OBD-II CAN Gateway PCB using KiCad.

The device connects to a vehicle through its OBD-II diagnostic port, retrieves vehicle data through the CAN bus, processes the data using an ESP32-S3, and makes the information available on a mobile phone through Wi-Fi using an ESP32-C5.

The main objective is to enable wireless access to vehicle diagnostic and CAN data through a mobile device.

2. System Architecture

The system uses two ESP32 modules, each with a dedicated responsibility.

ESP32-S3-MINI-1U – Main Processor

- Acts as the primary controller of the system.
- Receives vehicle data through the CAN transceiver.
- Processes and manages the received CAN data.
- Handles the main application logic.
- Communicates with the ESP32-C5 through SPI.

ESP32-C5 – Wi-Fi Coprocessor

- Provides dual-band Wi-Fi connectivity.
- Receives processed data from the ESP32-S3.
- Establishes wireless communication for data access.
- Enables vehicle data to be viewed on a mobile phone.

Communication Interface

The ESP32-S3 and ESP32-C5 communicate through SPI using the ESP-Hosted architecture, with the S3 acting as the host and the C5 as the wireless coprocessor.

3. Hardware Components

Component| Function
ESP32-S3-MINI-1U| Main processor
ESP32-C5| Dual-band Wi-Fi connectivity
TJA1042| CAN bus transceiver
NUP2105L| CAN bus protection
SMCJ26CA| Transient voltage protection
OBD-II connector| Vehicle interface
Power regulation circuit| Stable supply for the electronics
BOOT and RESET switches| Programming and control

4. Key Features

- OBD-II vehicle interface.
- CAN bus data acquisition.
- ESP32-S3-based data processing.
- ESP32-C5-based dual-band Wi-Fi connectivity.
- Wireless vehicle data access from a mobile phone.
- Automotive power input and protection circuitry.
- Custom schematic and PCB designed using KiCad.

5. Design Tools

- KiCad – Schematic capture and PCB layout.
- Electronic component datasheets – Component selection and verification.

6. Repository Contents

- KiCad schematic files.
- KiCad PCB layout files.
- Engineering Design Document.
- Bill of Materials (BOM).

7. Project Status

Schematic and PCB design completed. Hardware manufacturing, firmware integration and functional validation are separate stages.

8. Future Work

- PCB manufacturing and assembly.
- Power supply testing.
- CAN communication validation.
- ESP32-S3 firmware development.
- ESP32-C5 Wi-Fi integration.
- Mobile phone data visualization.
- Complete hardware and system testing.

9. Project Objective

To develop a compact automotive gateway that collects vehicle data through the OBD-II CAN interface, processes it using the ESP32-S3, and makes the information accessible wirelessly on a mobile phone through the ESP32-C5.
