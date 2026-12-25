# OBD-II-CAN-Gateway
Design and development of an ESP32-based OBD-II CAN Gateway using KiCad, featuring automotive power protection, CAN bus communication, and wireless connectivity.

# OBD-II CAN Gateway

**ESP32-based automotive CAN-to-Wi-Fi gateway, designed in KiCad**

## 1. Project Overview

This board connects to a vehicle's OBD-II diagnostic port, reads data from the CAN bus, processes it on an ESP32-S3, and is designed to make it available to a mobile phone over Wi-Fi through an ESP32-C5.

## 2. System Architecture

```
Vehicle OBD-II → CAN transceiver → ESP32-S3 ←SPI→ ESP32-C5 ~Wi-Fi~ Phone
```

**ESP32-S3-MINI-1U (main processor)**

- Receives vehicle data through the CAN transceiver
- Processes CAN data and runs the application logic
- Communicates with the ESP32-C5 over SPI

**ESP32-C5 (Wi-Fi coprocessor)**

- Provides dual-band Wi-Fi
- Sends the processed data to a mobile phone

The two chips are intended to use the ESP-Hosted architecture over SPI, with the S3 as host and the C5 as coprocessor.

## 3. Hardware Components

| Component | Function |
|---|---|
| ESP32-S3-MINI-1U | Main processor |
| ESP32-C5 | Dual-band Wi-Fi |
| TJA1042 | CAN transceiver |
| NUP2105L | CAN bus protection |
| SMCJ26CA | Transient voltage protection |
| OBD-II connector | Vehicle interface |
| Power regulation circuit | Stable supply |
| BOOT and RESET switches | Programming and control |

## 4. Repository Contents

- KiCad schematic (`.kicad_sch`)
- KiCad PCB layout (`.kicad_pcb`)
- Engineering Design Document
- Bill of Materials (BOM)

## 5. Project Status

Schematic and PCB layout prepared. Manufacturing, firmware and functional testing are not yet done.

## 6. Future Work

- PCB manufacturing and assembly
- Power supply testing
- CAN communication validation
- ESP32-S3 firmware development
- ESP32-C5 Wi-Fi integration
- Mobile data visualization
- Full system testing

## 7. Project Objective

To develop a compact automotive CAN gateway capable of collecting vehicle diagnostic data through the OBD-II interface, processing it using the ESP-S3, and making the information wirelessly accessible on a mobile phone through the ESP32-S5.

## Project Domain

Embedded systems| Automotive Electronics| CAN Communication| PCB Design| Wireless Connectivity. 

## Design Tool : KiCad
