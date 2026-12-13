&nbsp;

# ÇANKAYA UNIVERSITY

### Faculty of Engineering

### Department of Computer Engineering

**CENG 407 – Innovative System Design and Development I**

Fall 2026–2027

# Adaptive Autonomous Multi-Robot LoRa Relay Network for Remote Communication

## System Architecture Document

&nbsp;

**Project Team**

| Name Surname | Student ID |
| :---: | :---: |
| Osman Eren ŞAHİN | 202311065 |
| Mehmet Çağrı BARAN | 202111076 |
| Emre Can AYDIN | 202311015 |
| Berkin TAŞ | 202211066 |
| Furkan MUTLU | 202311055 |

Advisor: Faris Serdar TAŞEL

**Submission Date:** 13 December 2026

---

## Table of Contents

1. [Introduction](#1-introduction)  
2. [High-Level System Architecture](#2-high-level-system-architecture)  
3. [Hardware Architecture](#3-hardware-architecture)  
4. [Software Architecture](#4-software-architecture)  
5. [Communication Design](#5-communication-design)  
6. [Relay Positioning Algorithm](#6-relay-positioning-algorithm)  
7. [Monitoring and Logging Interface](#7-monitoring-and-logging-interface)  
8. [Design Decisions](#8-design-decisions)  
9. [Requirements Traceability](#9-requirements-traceability)  
10. [Risks and Fallback Plans](#10-risks-and-fallback-plans)  
11. [References](#11-references)  
12. [Revision History](#12-revision-history)

---

## 1\. Introduction

### 1.1 Purpose

This document describes the architecture of the Adaptive Autonomous Multi-Robot LoRa Relay Network. It explains how the system is divided into hardware and software components, how these components communicate, and how the relay vehicle keeps the communication chain alive by changing its position. For every major design choice, the document records the alternatives that were considered and the reason the final option was selected. It also maps every requirement in the Software Requirements Specification (SRS v2) to the component that implements it and the test that verifies it.

The intended readers are the project team, the project advisor and the course evaluators. The team will use this document as the reference for implementation and testing in the remaining part of CENG 407 and in CENG 408\.

### 1.2 Scope

The system provides text-based communication between users in an area without cellular or internet coverage and a team located outside that area. Three ground vehicles carry LoRa radios and form a two-hop chain. Users connect to the nearest vehicle over Wi-Fi with an ordinary phone or tablet browser; no application installation or internet connection is required.

The scope of the Fall 2026 proof-of-concept (CENG 407\) is:

* three vehicles with identical hardware and role-specific firmware configuration,  
* two-hop LoRa message delivery from End Vehicle 1 through Relay Vehicle 2 to End Vehicle 3 and back,  
* Wi-Fi web chat pages served by the two end vehicles,  
* link quality measurement (RSSI and SNR) between neighbouring vehicles,  
* threshold-based repositioning of the relay vehicle,  
* telemetry of all vehicles delivered to an operator laptop through End Vehicle 3\.

The following items are outside the scope of this document and are left to CENG 408 or future work: networks with more than three vehicles or general mesh routing, internet connectivity, voice or media transfer, and the optional sensors (heading sensor, wheel encoders, obstacle sensor) beyond their reserved interfaces.

### 1.3 Related Documents

&nbsp;

| Document | Version | Location |
| :---- | :---: | :---- |
| Literature Review | 1.0 | [Literature Review](Literature-and-Technology-Review) |
| Software Requirements Specification (SRS) | 2.0 | [SRS](System-Requirements) |
| Hardware Proposal / Order List | 1.0 | [Hardware Proposal](Hardware-Proposal) |
| Project Plan | 1.0 | [Project Plan](Project-Plan) |

&nbsp;

### 1.4 Architecture Overview

The system consists of three ground vehicles that form a LoRa chain operating in the 868 MHz band. End Vehicle 1 (EV1) is placed near the field users, Relay Vehicle 2 (RV2) is placed between the two ends, and End Vehicle 3 (EV3) is placed near the team. Field users connect to the Wi-Fi access point of EV1 and send messages through a web chat page. EV1 sends each message over LoRa to RV2, which forwards it to EV3, where it is shown on EV3's web chat page for the team.

The operator laptop connects to EV3's Wi-Fi network. EV3 acts as the gateway of the system: it publishes the status, link quality and position of all three vehicles to an MQTT broker running on the laptop, and it forwards operator commands to the other vehicles over LoRa.

Every vehicle carries the same hardware: an ESP32-WROOM-32 microcontroller, an EBYTE E22-900M22S (SX1262) LoRa module, a GY-NEO6MV2 GPS receiver, a DRV8833 motor driver with two DC motors, and a 2S Li-ion battery pack. One firmware, written with the ESP32 Arduino core and the RadioLib library, runs on every vehicle and handles the radio, the relay protocol, link monitoring, repositioning, motor control, GPS and Wi-Fi. The role of a vehicle (EV1, RV2 or EV3) is selected through its configuration.

RV2 continuously measures the signal quality of its links to EV1 and EV3. When either link becomes weak, it moves step by step to restore both links, and it stops when both links are good again. This behaviour is implemented as a simple state machine, described in Section 6\.

### 1.5 Document Organization

Section 2 presents the high-level system architecture and the end-to-end message flow. Section 3 describes the hardware of a single vehicle, and Section 4 describes the firmware layers and modules. Section 5 defines the radio parameters, packet format and telemetry topics. Section 6 explains the relay positioning algorithm. Section 7 describes the monitoring and logging interface. Section 8 records the design decisions, Section 9 contains the requirements traceability matrix and test list, and Section 10 lists the risks and fallback plans.

---

## 2\. High-Level System Architecture

### 2.1 System Diagram

Figure 1 shows the main parts of the system and the links between them. The system is divided into three zones: the field side, where users have no network coverage; the LoRa relay chain formed by the three vehicles; and the team side, where the team members and the operator laptop are located.

```mermaid
flowchart LR
    subgraph FIELD["Field Side"]
        U1["Field user phone / tablet"]
        U2["Field user phone / tablet"]
    end

    subgraph CHAIN["LoRa Relay Chain (868 MHz)"]
        EV1["End Vehicle 1<br/>ESP32 + E22-900M22S<br/>Wi-Fi AP + web chat"]
        RV2["Relay Vehicle 2<br/>ESP32 + E22-900M22S<br/>relay + repositioning"]
        EV3["End Vehicle 3<br/>ESP32 + E22-900M22S<br/>Wi-Fi AP + gateway"]
    end

    subgraph BASE["Team / Operator Side"]
        T1["Team member phone"]
        OP["Operator laptop<br/>Mosquitto MQTT broker<br/>Monitoring panel + logs"]
    end

    U1 -- "Wi-Fi / HTTP" --> EV1
    U2 -- "Wi-Fi / HTTP" --> EV1
    EV1 <-- "LoRa" --> RV2
    RV2 <-- "LoRa" --> EV3
    EV3 -- "Wi-Fi / HTTP" --> T1
    EV3 -- "Wi-Fi / MQTT" --> OP
```

*Figure 1 – High-level system architecture*

Two different wireless technologies are used, each for the job it suits. Wi-Fi is used only for the short distance between a user's device and the nearest vehicle, because every phone supports it and it needs no extra hardware. LoRa is used between vehicles, because it covers long distances at low power, at the cost of a low data rate that is still enough for text messages and telemetry.

In normal operation, EV1 and EV3 are out of direct LoRa range of each other, so every packet between them passes through RV2. The position of RV2 therefore decides whether the whole chain works, which is why RV2 is the vehicle that runs the repositioning algorithm.

&nbsp;

### 2.2 Components

&nbsp;

| Component | Role | Main Hardware / Software | Interfaces |
| :---- | :---- | :---- | :---- |
| Field user device | Sends and reads chat messages | Any phone or tablet with a web browser | Wi-Fi (HTTP) to EV1 |
| End Vehicle 1 (EV1) | Wi-Fi access point for field users, LoRa end node, source of field-side messages | ESP32, E22-900M22S, GPS, DRV8833, 2 motors | Wi-Fi AP, LoRa |
| Relay Vehicle 2 (RV2) | Forwards packets between EV1 and EV3, moves to keep both links alive | ESP32, E22-900M22S, GPS, DRV8833, 2 motors | LoRa |
| End Vehicle 3 (EV3) | Wi-Fi access point for the team, LoRa end node, gateway to the base station | ESP32, E22-900M22S, GPS, DRV8833, 2 motors | Wi-Fi AP, LoRa, MQTT client |
| Team member device | Sends and reads chat messages on the team side | Any phone or tablet with a web browser | Wi-Fi (HTTP) to EV3 |
| Operator laptop (base station) | Monitoring, logging and manual override | Eclipse Mosquitto broker, monitoring application | Wi-Fi to EV3, MQTT |

&nbsp;

### 2.3 End-to-End Message Flow

&nbsp;

Figure 2 shows how a chat message sent by a field user reaches the team side.

```mermaid
sequenceDiagram
    participant U as Field user
    participant E1 as EV1
    participant R2 as RV2
    participant E3 as EV3
    participant T as Team user / Operator

    U->>E1: HTTP POST chat message
    E1->>R2: LoRa DATA (msgId, hop=0)
    R2->>E3: LoRa DATA (msgId, hop=1)
    E3-->>R2: LoRa ACK (msgId)
    R2-->>E1: LoRa ACK (msgId)
    E1-->>U: Message marked as delivered
    E3->>T: Shown on web chat, published to MQTT
```

*Figure 2 – Chat message flow from a field user to the team side*

1. The field user writes a message on EV1's web chat page. EV1 assigns it a message ID and sends it over LoRa as a DATA packet addressed to EV3.  
2. RV2 receives the packet, checks that it has not seen this message ID before, increases the hop count and forwards it to EV3.  
3. EV3 shows the message on its web chat page, publishes it to the `lora/chat` MQTT topic, and sends an ACK packet carrying the same message ID back toward EV1. RV2 forwards the ACK in the same way.  
4. When EV1 receives the ACK, the message is marked as delivered on the user's page.

Acknowledgements are end-to-end: only the destination end vehicle generates an ACK, and RV2 forwards it without creating one of its own. If EV1 does not receive an ACK within `ACK_TIMEOUT`, it sends the message again with the same message ID, up to `MAX_RETRY` times. Because the message ID does not change, RV2 and EV3 can detect and drop duplicates. If all retries fail, the message is marked as not delivered on the user's page. Messages from the team side to the field follow the same path in the opposite direction.

Besides chat messages, two other flows use the chain:

* **Telemetry:** EV1 and RV2 periodically send TELEMETRY packets (state, battery voltage, link quality, GPS position) to EV3, which publishes them, together with its own data, to the MQTT broker on the operator laptop.  
* **Operator commands:** Commands from the monitoring panel (for example stop or resume) are published to MQTT, received by EV3 and forwarded over LoRa as COMMAND packets to the target vehicle.

All vehicles also send periodic BEACON packets. Neighbours use them to measure RSSI and SNR even when no chat traffic exists, so the link monitor always has up-to-date link quality information.

---

## 3\. Hardware Architecture

All three vehicles use the same hardware. Differences between End Vehicle 1 (EV1), Relay Vehicle 2 (RV2) and End Vehicle 3 (EV3) lie in the firmware (Section 3.4) configuration only, so any of them may substitute another by loading the corresponding role. At the time of writing, no parts had been delivered yet; pin assignment is planned according to the ESP32 and E22-900M22S datasheets, and the values of currents are taken either from the corresponding datasheets or assumed. Both will be updated after the breadboard test.

### 3.1 Vehicle Hardware Block Diagram

Each of the vehicles uses one ESP32-WROOM-32 board with the whole firmware (HR-04). The power comes from the 2S2P Li-ion pack through the battery management system (BMS) and main power switch according to the requirement NFR-08 and is divided into two branches: 5.0 V buck converter for the electronics and 10.0 V boost converter for the motors (HR-11). Keeping the current of the motors on a separate line prevents them from pulling the supply voltage of the radio and microcontroller. The E22-900M22S and the GPS receiver get their power from the 3.3 V output of the ESP32 board, never from 5 V (C-09).&nbsp;

```mermaid
flowchart TB
CHG["2S USB-C charger<br/>8.4 V, 2 A"] --> BMS
BAT["2S2P Li-ion pack<br/>7.4 V nominal, ~47 Wh<br/>4 × INR18650-32HE"] --> BMS["2S BMS (≥ 5 A)"]
    BMS --> SW["Main power switch"]
    SW --> BUCK["MP1584EN buck<br/>5.0 V, 3 A"]
    SW --> BOOST["XL6009 boost<br/>10.0 V motor rail (≤ 10.8 V)"]
    SW --> DIV["Battery divider<br/>100 kΩ / 47 kΩ"]
    BUCK -- "5 V / VIN" --> MCU["ESP32-WROOM-32 board<br/>(on-board 3.3 V regulator)"]
    MCU -- "3.3 V + 100 µF / 100 nF" --> LORA["E22-900M22S<br/>SX1262, 868 MHz, TCXO 1.8 V"]
    MCU -- "3.3 V" --> GPS["GY-NEO6MV2 GPS"]
    MCU <-- "SPI + BUSY, DIO1, NRST, RXEN/TXEN" --> LORA
    LORA -- "IPEX to SMA pigtail (≤ 15 cm)" --> ANT["868 MHz SMA antenna<br/>vertical, on mast"]
    MCU <-- "UART2, 9600 baud" --> GPS
    MCU -- "PWM × 4 (LEDC)" --> DRV["DRV8833 motor driver"]
    BOOST --> DRV
    DRV --> M1["Left motor<br/>12 V 100 RPM, run at 10 V"]
    DRV --> M2["Right motor<br/>12 V 100 RPM, run at 10 V"]
    DIV -- "ADC1 input" --> MCU
    MCU -. "I2C (optional, HR-16)" .-> IMU["Heading sensor<br/>BNO055 / MPU-6050"]
    MCU -. "GPIO (optional, HR-17)" .-> ENC["Wheel encoders"]
```

*Figure 3 – Hardware block diagram of a single vehicle*

The hardware components are assigned to the requirements based on their functions. The E22-900M22S module and its antenna cover HR-01 to HR-03 and HR-05, while the ESP32 is responsible for HR-04 and HR-14. The GPS module meets HR-06, and the drive system together with the motor driver handles HR-07 and HR-08. The power supply components cover HR-09 through HR-13. The heading sensor and wheel encoders (HR-16 and HR-17) are optional components, but their pins have already been reserved in Section 3.2 in case they are needed later.

### 3.2 Interface and Pin Assignment

The pin assignment shown below is a proposed configuration and has not been tested yet. It is based on a few important considerations for the ESP32-WROOM-32. The E22 module uses the VSPI bus pins, while the battery voltage is measured through an ADC1 pin since ADC2 is unavailable when Wi-Fi is active. GPIO 0, 2 and 12 are avoided because they are strapping pins. GPIO 5 and 15 are also strapping pins but are safe in these roles: GPIO 5 is the standard VSPI chip select, and the pull-up on GPIO 15 at startup keeps the LoRa module out of reset (NRST). Finally, GPIO 34–39 are assigned only to input functions, as these pins do not support output.

| Peripheral | Bus / Signal | ESP32 Pin(s) | Voltage | Notes |
| :---- | :---- | :---- | :---: | :---- |
| E22-900M22S | SPI SCK / MISO / MOSI / NSS | GPIO 18 / 19 / 23 / 5&nbsp; | 3.3 V | VSPI |
| E22-900M22S | BUSY, DIO1, NRST | GPIO 4, 26, 15&nbsp; | 3.3 V | DIO1 \= IRQ (rising edge); NRST active low&nbsp; |
| E22-900M22S | RXEN, TXEN | GPIO 32, 33&nbsp; | 3.3 V | RF switch control, set in RadioLib with setRfSwitchPins() |
| GY-NEO6MV2 | UART RX / TX | GPIO 16 (ESP32 RX ← GPS TX) / GPIO 17 (ESP32 TX → GPS RX)&nbsp; | 3.3 V | UART2, 9600 baud |
| DRV8833 | AIN1, AIN2, BIN1, BIN2 | GPIO 25, 27, 13, 22&nbsp; | 3.3 V logic | PWM (LEDC), 4 channels; inputs held low at boot&nbsp; |
| Battery sense | ADC1 channel | GPIO 34&nbsp; | ≤ 3.3 V | Divider 100 kΩ / 47 kΩ, ratio 0.32: 8.4 V → 2.69 V; 11 dB attenuation&nbsp; |
| Heading sensor (opt.) | I2C SDA / SCL | GPIO 21 / 14&nbsp; | 3.3 V | HR-16&nbsp; |
| Wheel encoders (opt.)&nbsp; | Left / right pulse&nbsp; | GPIO 36 / 39&nbsp; | 3.3 V&nbsp; | HR-17; input-only pins, need external pull-ups |
| Spare&nbsp; | ADC1 input | GPIO 35 | ≤ 3.3 V&nbsp; | Reserved for the current sensor (HR-19)&nbsp; |
| Obstacle sensor (opt.) | I2C (shared bus) | GPIO 21 / 14 | 3.3 V | HR-18; e.g. VL53L0X time-of-flight sensor on the heading sensor's I2C bus, so no extra pins are needed |
&nbsp;

### 3.3 Power Budget

The typical and peak current values are based on datasheets whenever this information is available. However, the motor supplier does not provide current specifications, so the values used for the 12 mm, 12 V micro gear motors are estimated and will need to be verified through measurements. All components operating at 3.3 V are powered through the ESP32 board's linear regulator, meaning they draw the same amount of current from the 5 V supply.

| Consumer | Rail | Typical Current | Peak Current | Notes |
| :---- | :---: | :---: | :---: | :---- |
| ESP32 (Wi-Fi AP active) | 5 V → 3.3 V | ≈ 120 mA&nbsp; | 240 mA&nbsp; | Peak during Wi-Fi transmission; typical value is an estimate for an AP with a few clients |
| ESP32 (Wi-Fi off, RV2)&nbsp; | 5 V → 3.3 V&nbsp; | ≈ 50 mA&nbsp; | ≈ 70 mA&nbsp; | CPU active, radio off |
| E22-900M22S | 3.3 V | 6.8 mA RX&nbsp; | 119 mA TX at 22 dBm | Average ≤ 18 mA at the 10% duty-cycle limit (C-02)&nbsp; |
| GPS | 3.3 V | ≈ 45 mA&nbsp; | ≈ 70 mA&nbsp; | Peak during satellite acquisition&nbsp; |
| 2 × motors | 10 V | ≈ 2 × 100 mA (assumed)&nbsp; | ≈ 2 × 500 mA stall (assumed)&nbsp; | No current data from the supplier; to be measured&nbsp; |
| **Total** |  | ≈ 190 mA at 5 V \+ 0.2 A at 10 V&nbsp; | ≈ 430 mA at 5 V \+ 1.0 A at 10 V&nbsp; | RV2 is about 70 mA lower on the 5 V rail&nbsp; |

**Power Consumption:** The electronics draw approximately 1.0 W from the battery pack, assuming a buck converter efficiency of 90%. When the motors are running, they draw around 2.4 W, based on an 85% boost converter efficiency. If both motors are stalled, the motors alone can draw approximately 11.8 W.&nbsp;

**Estimated Runtime:** Out of the battery pack's total 47 Wh capacity, around 38 Wh is expected to be usable before the voltage drops to the 6.8 V low-battery limit. Based on these values, the estimated runtime is about 35 hours when the end vehicle is stationary, compared to approximately 60 hours for RV2. During continuous driving, the runtime is expected to be around 10 hours. Even if both motors remain stalled throughout operation, the battery should last for approximately 3 hours.

These estimates indicate that the system can meet NFR-05, which requires at least 60 minutes of mixed operation and an additional 30 minutes of static relaying. However, these figures are preliminary and will be updated once the actual current measurements are available.

**Items to Check During Breadboard Testing:**

* **ESP32 Board Regulator:** At a peak current of 430 mA, the regulator is expected to dissipate around 0.7 W of heat, calculated using (5.0 − 3.3) V × 0.43 A. Its temperature should be monitored while the Wi-Fi access point and LoRa transmission are running simultaneously.  
* **DRV8833 Current:** The motors' stall current needs to be checked to make sure it stays within the current limits of the supplied DRV8833 board (HR-08). If the driver cannot handle the required current, the TB6612FNG mentioned in Section 8, D9, can be used as an alternative.  
* **Battery Voltage Divider:** The voltage divider ratio and ESP32 ADC readings need to be checked and calibrated using a multimeter. This is necessary to achieve the 0.1 V measurement accuracy required by HR-12.

### 3.4 Role Differences Between Vehicles

| Feature | EV1 | RV2 | EV3 |
| :---- | :---: | :---: | :---: |
| Hardware | Identical&nbsp; | Identical&nbsp; | Identical&nbsp; |
| Wi-Fi AP \+ web chat | ✅ | ❌ | ✅ |
| MQTT gateway | ❌ | ❌ | ✅ |
| Packet forwarding | ❌(originates and terminates chat) | ✅ | ❌(originates and terminates chat)&nbsp; |
| Beacons, link monitoring, telemetry&nbsp; | ✅ (telemetry over LoRa to EV3)&nbsp; | ✅ (telemetry over LoRa to EV3)&nbsp; | ✅ (publishes directly to MQTT)&nbsp; |
| Repositioning | Limited: within 20 m of its deployment position, only with GPS (C-11, FR-31)&nbsp; | ✅ Full search and return&nbsp; | Limited: within 20 m of its deployment position, only with GPS (C-11, FR-31)&nbsp; |

&nbsp;

The end vehicles need to remain close to their users since they also work as Wi-Fi access points, with an approximate range of 20 m (HR-14). For this reason, RV2 is mainly responsible for moving between locations. Its Wi-Fi is kept disabled to reduce power consumption and prevent possible interference with time-sensitive radio communication and motor control tasks.

---

## 4\. Software Architecture

All three vehicles run a single shared firmware binary built on the ESP32 Arduino core and FreeRTOS. Each vehicle's role (EV1, RV2 or EV3) is loaded from a flash configuration file at startup (HR-04, NFR-07), enabling role-specific features such as the Wi-Fi access point on end vehicles and the MQTT gateway on EV3 without maintaining separate codebases.

&nbsp;

### 4.1 Layered View

The firmware follows a three-layer architecture above the ESP32 Arduino / FreeRTOS platform so that the relay protocol, positioning logic and hardware drivers can be developed and tested independently (NFR-07). Upper layers interact with lower layers through documented C++ interfaces rather than accessing peripheral registers directly.

&nbsp;

```mermaid
flowchart TB
    subgraph APP["Application Layer"]
        direction LR
        A1["Web chat server<br/>(EV1, EV3)"] ~~~ A2["Positioning<br/>controller"] ~~~ A3["Telemetry + MQTT<br/>gateway (EV3)"]
    end
    subgraph SVC["Service Layer"]
        direction LR
        S1["Relay protocol<br/>fwd, ACK, dedup"] ~~~ S2["Link monitor<br/>RSSI / SNR"] ~~~ S3["Navigation<br/>GPS, heading"] ~~~ S4["Config +<br/>logging"]
    end
    subgraph DRV["Driver Layer"]
        direction LR
        D1["Radio<br/>(RadioLib)"] ~~~ D2["GPS parser<br/>(TinyGPS++)"] ~~~ D3["Motor PWM<br/>(LEDC)"] ~~~ D4["Battery<br/>ADC"] ~~~ D5["Wi-Fi AP,<br/>DNS, HTTP"]
    end
    subgraph HW["Platform"]
        direction LR
        H1["ESP32 Arduino core + FreeRTOS"]
    end
    APP --> SVC --> DRV --> HW
```

&nbsp;

*Figure 4 – Firmware layers*

### 4.2 Module Descriptions

| Module | Layer | Responsibility | Inputs | Outputs |
| :---- | :---- | :---- | :---- | :---- |
| Radio driver | Driver | Configure SX1262 (RadioLib, 1.8 V TCXO, RF switch), handle DIO1 IRQs, send/receive frames, read RSSI/SNR | TX bytes, radio config | RX bytes \+ RSSI/SNR |
| Vehicle I/O & Wi-Fi drivers | Driver | Parse GPS (UART2), drive motors (4× LEDC PWM), read battery ADC1 (GPIO 34), run Wi-Fi AP/DNS/HTTP (EV1, EV3) | NMEA, motor speeds, ADC1, HTTP requests | GPS fix, PWM signals, pack voltage, HTTP callbacks |
| Relay protocol | Service | Header parsing, AES-128-CTR / CMAC, forwarding, deduplication, end-to-end ACKs, retries, beacons, duty-cycle tracking | Outgoing payloads, RX frames | TX frames, decrypted payloads, link events |
| Link monitor | Service | Moving-average RSSI/SNR per neighbour, beacon timeout detection, link state (GOOD / WEAK / LOST) | Sender ID, RSSI, SNR, timestamps | Filtered metrics, link states |
| Navigation | Service | Waypoint bearing/distance, fixed-length steps (time or optional IMU/encoder), 20 m end-vehicle radius limit | GPS fix, target/home waypoints, step requests | Left/right motor speeds, arrival status |
| Config and logging | Service | Load/save flash parameters (LittleFS/NVS, boot counter) without recompiling; write ring-buffered local CSV log | Config file, state/link/GPS/battery snapshots | Runtime config struct, local CSV log |
| Positioning controller | Application | Run state machine (HOLD, SEARCH, RETURN, SAFE\_STOP), handle operator overrides, obstacles and battery limits | Link states, GPS, battery flags, commands | Navigation commands, emergency stop, vehicle state |
| Web chat server | Application | Serve browser chat UI on EV1/EV3 (≥ 4 clients, last 50 messages) and track delivery status | HTTP POST messages, RX/ACK events | Chat payloads to Relay protocol, browser UI updates |
| Telemetry / gateway | Application | EV1, RV2: build a TELEMETRY packet every `TELEMETRY_INTERVAL`. EV3: decode received telemetry, publish all vehicles' status and chat to MQTT, receive operator commands and forward them as COMMAND packets | Status snapshots, TELEMETRY frames, MQTT commands | TELEMETRY frames, MQTT messages, COMMAND frames |

4.3 Task Structure (FreeRTOS)

On the dual-core ESP32-WROOM-32, Core 0 (PRO\_CPU) runs the ESP-IDF Wi-Fi and TCP/IP stack, so webTask and telemetryTask are pinned to Core 0\. Time-sensitive radio handling and motion control are pinned to Core 1 (APP\_CPU) to prevent Wi-Fi or HTTP activity from delaying packet forwarding (NFR-15) or emergency stops (NFR-08).

&nbsp;

| Task | Core | Period / Trigger | Priority | Modules |
| :---- | :---: | :---- | :---: | :---- |
| `radioTask` | `1` | DIO1 ISR notification / TX queue / beacon timer&nbsp; | High (4)&nbsp; | Radio driver, relay protocol |
| `controlTask` | `1` | 200 ms periodic (plus immediate override/obstacle notification)&nbsp; | Medium (3)&nbsp; | Link monitor, Positioning controller, Navigation, GPS parser, Motor PWM, Battery ADC&nbsp; |
| `webTask` | `0` | Event driven (EV1 and EV3 only; not started on RV2)&nbsp; | Low (2)&nbsp; | Wi-Fi AP / DNS / HTTP, Web chat server&nbsp; |
| `telemetryTask` | `0` | 25 s periodic (LoRa TX) / event driven (MQTT & logging)&nbsp; | Low (1)&nbsp; | Telemetry / gateway, Config and logging&nbsp; |

Synchronisation and Fault Tolerance:

Inter-task queues: Tasks communicate through bounded FreeRTOS queues (loraTxQueue, chatRxQueue, cmdQueue, telemetryQueue) and a lightweight mutex protecting the latest GPS/link/battery snapshot. The DIO1 interrupt service routine only triggers a task notification to wake radioTask, keeping forwarding overhead well below the 100 ms target (NFR-15).

Emergency stop responsiveness: When radioTask decodes a COMMAND (stop) packet (or an obstacle event occurs when HR-18 is fitted), it notifies controlTask immediately without waiting for the 200 ms loop period so motors halt within the 1 s safety requirement (NFR-08).

Watchdog: All active tasks register with the ESP32 Task Watchdog Timer (TWDT). If a task hangs, the hardware watchdog resets the MCU so relaying and the chat page resume automatically within 30 s (NFR-12).

&nbsp;

4.4 Configuration Parameters

Parameters below are stored in a flash configuration file (LittleFS/NVS) and loaded at startup so field adjustments do not require recompiling (`NFR-07`).&nbsp;

| Parameter | Default | Unit | Description |
| :---- | :---: | :---: | :---- |
| `SNR_MARGIN` | 5.0 | dB | Margin above the SF demodulation floor (−17.5 dB at SF11 → `WEAK` at −12.5 dB) |
| `HYSTERESIS` | 2.0 | dB | Gap between `WEAK` and `GOOD` thresholds (`GOOD` at −10.5 dB at SF11) |
| `LINK_AVG_WINDOW` | 3 | packets | Moving-average window size for RSSI/SNR filtering |
| `BEACON_INTERVAL` | 10 | s | Interval between periodic link-probe beacons (`FR-34`) |
| `BEACON_TIMEOUT` | 30 | s | Link marked `LOST` after 3 missed beacon intervals (`UC-02`) |
| `STEP_LENGTH` | 2.0 | m | Fixed travel distance per `SEARCH` repositioning step |
| `MAX_SEARCH_DIST` | 12 | m | Maximum cumulative search distance (6 steps; ≈ 96–108 s at typical 0.25–0.33 m/s speed \+ beacon wait, staying within the 120 s `NFR-02` target) |
| `EV_MAX_DIST` | 20 | m | Maximum distance an end vehicle may move from its deployment position (`C-11`, `FR-31`) |
| `TELEMETRY_INTERVAL` | 25 | s | Interval of LoRa TELEMETRY packets from EV1 and RV2 (airtime budget in 5.1, `NFR-06`) |
| `ACK_TIMEOUT` | 5 | s | Wait for an end-to-end ACK before retrying (two-hop round trip ≈ 2.1 s at SF11) |
| `MAX_RETRY` | 2 | count | Retransmissions before a message is marked not delivered (`FR-36`) |
| `SEARCH_COOLDOWN` | 60 | s | Minimum time after a RETURN before a new SEARCH may start |
| `BATT_LOW` | 6.8 | V | 3.4 V per cell: stop moving, static relay mode (`FR-28`) |
| `BATT_CRITICAL` | 6.4 | V | 3.2 V per cell: motors disabled (`FR-29`) |
---

## 5\. Communication Design

### 5.1 LoRa Radio Parameters

The radio configuration matches `C-01`, `C-02`, `C-07` and `C-09` in SRS v2, starting with SF11, 250 kHz bandwidth and 4/5 coding rate (equivalent to the `LONG_FAST` preset studied in the Literature & Technology Review).&nbsp;

| Parameter | Value | Reason |
| :---- | :---: | :---- |
| Frequency | 869.525 MHz | EU868 band, 869.40–869.65 MHz sub-band (BTK limit: ≤ 500 mW e.r.p., ≤ 10% duty cycle \= 360 s/h) |
| Spreading factor | SF11 | Balances NLOS range (demodulation floor −17.5 dB) against airtime; configurable lower if range permits |
| Bandwidth | 250 kHz | Halves symbol time compared to 125 kHz ($T_{\text{sym}} = 8.192\text{ ms}$), keeping Low Data Rate Optimization off |
| Coding rate | 4/5 | Low forward-error-correction overhead with standard LoRa robustness |
| Preamble / CRC | 8 symbols / On | Standard explicit header with hardware PHY CRC enabled |
| TX power | 22 dBm | Maximum E22-900M22S output (≈ 158 mW); with a typical 2–3 dBi whip antenna and pigtail loss, e.r.p. remains ≤ 25 dBm (below the 27 dBm / 500 mW BTK limit) |
| Sync word | `0x42` (private) | Non-default private sync word to ignore public LoRaWAN (`0x34`) and default (`0x12`) networks |

Airtime and duty cycle: At SF11, BW \= 250 kHz, CR \= 4/5, explicit header, hardware CRC enabled and an 8-symbol preamble, the symbol duration is ${T}_{sym}={2}^{11}/250,000=8.192ms$ (LDRO disabled since ${T}_{sym}<16.38ms$). Using the Semtech SX1262 Time-on-Air formula:

* **Max-size chat packet** (200 B payload \+ 11 B overhead \= 211 B): **1.76 s** ToA → up to **204 max-size packets/hour** per vehicle under the 360 s/h (10%) limit.  
* **Typical 64 B chat packet (NFR-09)** (75 B total): **0.74 s** ToA → two-hop one-way delivery (EV1 → RV2 → EV3) takes ≈ **1.6 s** including RV2 processing (NFR-15), well within the ≤ 10 s target.  
* **ACK packet** (13 B total) and **BEACON packet** (15 B total): **0.29 s** ToA each.  
* **TELEMETRY packet** (24 B compact binary payload \+ 11 B overhead \= 35 B): **0.45 s** ToA.

Because **RV2** carries the highest airtime load (its own beacons and telemetry plus forwarded EV1 telemetry, chat packets and ACKs), a 10 s LoRa telemetry interval would require ≈ 430 s/h (11.9%) on RV2 and exceed C-02. Setting TELEMETRY\_INTERVAL \= 25 s (with BEACON\_INTERVAL \= 10 s) keeps RV2's background airtime at **≈ 234 s/h (6.5%)** — 104 s for beacons \+ 65.2 s for own telemetry \+ 65.2 s for forwarded EV1 telemetry — leaving **≈ 126 s/h (3.5%)** for user traffic. Because forwarding one 64 B chat message and its ACK costs ≈ 1.03 s on RV2, the remaining budget supports **≈ 122 acknowledged one-way 64-byte chat messages per hour**, accommodating the 100-message NFR-01 test within a single hour while meeting NFR-06 (≤ 30 s display update). Each vehicle records transmitted ToA in a sliding one-hour ring buffer and queues non-critical packets if usage approaches the 10% limit (FR-23).

&nbsp;

### 5.2 Packet Format

All LoRa packets use a compact binary frame with 11 bytes of fixed overhead (7-byte header \+ 4-byte integrity tag) and up to 200 bytes of encrypted payload, keeping total length ≤ 211 bytes (within the 255-byte SX1262 FIFO limit).&nbsp;

| Field | Size (bytes) | Description |
| :---- | :---: | :---- |
| Version \+ Type | 1 | Upper 4 bits: protocol version (`0x1`); lower 4 bits: message type (`0x1`–`0x5`) |
| Source ID | 1 | Originating node ID (`1` \= EV1, `2` \= RV2, `3` \= EV3) |
| Destination ID | 1 | Target node ID (`1`, `2`, `3`, or `0xFF` \= broadcast) |
| Message ID | 2 | Per-source monotonic `uint16` sequence number for ACK matching, duplicate suppression and encryption nonce; a boot-epoch offset persisted in NVS prevents restarting at `0` after a watchdog reset (`NFR-12`) |
| Hop count / TTL | 1 | Upper 4 bits: `hopCount` (starts at `0`, incremented on forward); lower 4 bits: `TTL` / hop limit (`0` for `BEACON`; `1` default for two-hop chain traffic, decremented on forward) |
| Payload length | 1 | Payload length in bytes (`0`–`200`) |
| Payload | 0–200 | Encrypted with **AES-128-CTR** using the pre-shared network key and a 128-bit nonce derived from `Source ID`, `Message ID` and `Version + Type` (zero block-padding overhead) |
| Integrity | 4 | 32-bit **AES-CMAC** Message Integrity Code (MIC) computed over the immutable header fields (`Version + Type`, `Source ID`, `Destination ID`, `Message ID`, `Payload length`) and ciphertext |

&nbsp;

**Forwarding & Verification Rules:** Excluding the mutable `Hop count / TTL` byte from the MIC allows RV2 to authenticate a packet, check `TTL > 0`, decrement `TTL` by 1, increment `hopCount` by 1 and rebroadcast without re-encrypting, keeping processing delay well below 100 ms (`NFR-15`). Packets received with `TTL = 0` are not forwarded (`FR-21`, `FR-34`), and packets with an unsupported version, length mismatch or failed MIC check are discarded (`FR-35`). Each vehicle maintains a 32-entry ring buffer of seen `(Source ID, Message ID)` pairs to drop duplicates (`FR-21`).&nbsp;

&nbsp;

5.3 Message Types

| Type | Code | Sent By | Purpose |
| :---- | :---: | :---- | :---- |
| `DATA` (SRS: `chat`) | `0x1` | EV1, EV3 | End-to-end UTF-8 chat message (up to 200 bytes) addressed to the opposite end vehicle (`TTL = 1`, forwarded once by RV2). Triggers an end-to-end `ACK`; retransmitted up to `MAX_RETRY` times after `ACK_TIMEOUT` (`FR-35`, `FR-36`). |
| `ACK` | `0x2` | EV1, EV3 (for `DATA`); EV1, RV2 (for `COMMAND`) | End-to-end delivery confirmation (`TTL = 1`). Carries a 2-byte payload containing the acknowledged `Message ID` (plus status flag for commands) so the sender marks the chat message delivered or logs command confirmation (`FR-14`, `FR-22`, `FR-36`). |
| `BEACON` | `0x3` | All (EV1, RV2, EV3) | Periodic broadcast (`Destination ID = 0xFF`, `TTL = 0`, not forwarded) with a 4-byte payload (chain role, operating state, battery flag, sequence) so neighbours update RSSI/SNR moving averages (`FR-01`, `FR-02`, `FR-34`). |
| `TELEMETRY` | `0x4` | EV1, RV2 | Periodic 24-byte compact binary status packet addressed to EV3 (`TTL = 1`) carrying GPS lat/lon/fix, battery voltage, operating state, uptime and per-link RSSI/SNR/state; EV3 decodes and publishes it to MQTT (`FR-05`, `FR-37`). |
| `COMMAND` (SRS: `control`) | `0x5` | EV3 | Operator override (`stop`, `resume`, `goto` with optional lat/lon) received over MQTT and forwarded via LoRa (`TTL = 1`) to EV1 or RV2; the target executes it and replies with an `ACK` (`FR-06`, `FR-14`, `FR-37`). |

&nbsp;

### **5.4 Telemetry Data and MQTT Topics**

EV1 and RV2 send their status to EV3 in LoRa TELEMETRY packets. EV3 publishes it, together with its own data, to the Mosquitto broker on the operator laptop. In the topics below, `<id>` is `ev1`, `rv2` or `ev3`.

| Topic | Direction | Payload (JSON) | Rate |
| :---- | :---: | :---- | :---: |
| `lora/<id>/status` | EV3 → broker | `{"mode":"autonomous","state":"HOLD","batt":7.6,"uptime":1234}` | 30 s |
| `lora/<id>/link` | EV3 → broker | `{"links":[{"peer":"rv2","rssi":-98,"snr":4.5,"state":"GOOD"}]}` | 30 s |
| `lora/<id>/gps` | EV3 → broker | `{"lat":39.00000,"lon":32.00000,"fix":true}` | 30 s |
| `lora/<id>/alert` | EV3 → broker | `{"alert":"recovery_failed"}` | On event |
| `lora/chat` | EV3 → broker | `{"ts":"2026-12-12T13:14:00Z","from":"ev1","msgId":42,"text":"...","status":"delivered"}` | On event |
| `lora/ev3/online` | EV3 → broker (retained, Last Will) | `true` / `false` | On connect / disconnect |
| `lora/<id>/cmd` | Broker → EV3 | `{"cmd":"stop"}` or `{"cmd":"resume"}` | On event |
| `lora/<id>/ack` | EV3 → broker | `{"cmd":"stop","ok":true}` | On event |

RV2 has two neighbours, so its `links` list has two entries. `mode` is `autonomous`, `static_relay` or `stopped`; if GPS is unavailable, `fix` is `false` and no position is sent. Commands for EV1 and RV2 are forwarded by EV3 as LoRa COMMAND packets. The 30 s telemetry interval meets NFR-06 and keeps airtime within the duty-cycle limit (C-02) at the initial radio settings (C-07).

---

## 6\. Relay Positioning Algorithm

The positioning algorithm runs in the Positioning controller (Section 4.2) inside controlTask (200 ms period). It uses the filtered link states produced by the Link monitor and the GPS position from the Navigation module. Only RV2 runs the full algorithm; the end vehicles use a reduced version (Section 6.3).

### 6.1 State Machine

```mermaid
flowchart LR
    START(( )) --> HOLD
    HOLD(["HOLD<br/>stay, measure links"]) -->|"link WEAK<br/>or LOST"| SEARCH(["SEARCH<br/>step toward weaker<br/>or lost link"])
    SEARCH -->|"both links GOOD"| HOLD
    SEARCH -->|"max distance,<br/>no gain"| RETURN(["RETURN<br/>go to last good point"])
    RETURN -->|"back at<br/>last good point"| HOLD
    ANY["any state"] -.->|"battery low / critical<br/>or operator stop"| STOP(["SAFE_STOP<br/>motors off, keep relaying"])
    STOP -->|"operator resume"| HOLD
```

*Figure 5 – Relay positioning state machine*

The vehicle starts in HOLD after boot. A neighbour that has never been heard since boot is not treated as LOST, so the vehicle stays still until both neighbours have been heard at least once (FR-25). While in HOLD with both links GOOD and a valid GPS fix, it stores its current position as the last good point. An operator goto command is executed with the same navigation as RETURN, using the operator's coordinates as the target, and the vehicle enters HOLD on arrival. If the optional obstacle sensor (HR-18) detects an object closer than 0.5 m while moving, the vehicle stops within 1 s, tries one sideways offset of `STEP_LENGTH`, and enters HOLD with an `obstacle` alert if the path is still blocked (FR-09). Packet forwarding, beacons and telemetry continue in every state; only the motors are controlled by the state machine.

The `mode` field reported in telemetry (Section 5.4) maps to these states: `autonomous` for HOLD, SEARCH and RETURN; `static_relay` for SAFE_STOP entered because of low battery; `stopped` for SAFE_STOP entered by an operator stop or critical battery.

| State | Behaviour | Exit Condition |
| :---- | :---- | :---- |
| HOLD | Motors off. Keeps measuring both links with the moving average and stores the last good point while both links are GOOD. | A link becomes WEAK or LOST → SEARCH (not within `SEARCH_COOLDOWN` after a RETURN). Battery below `BATT_LOW` or operator stop → SAFE_STOP. |
| SEARCH | Drives one `STEP_LENGTH` (2 m) toward the weaker neighbour, or toward the lost neighbour if a link is LOST, stops and waits for a fresh beacon from each neighbour (≤ `BEACON_INTERVAL`), then re-evaluates. Samples taken at the previous position are discarded. | Both links GOOD over a full `LINK_AVG_WINDOW` at the current position → HOLD. Cumulative distance reaches `MAX_SEARCH_DIST` (12 m, 6 steps) or the opposite link drops to WEAK → RETURN. |
| RETURN | Drives back to the last good point (arrival radius 5 m). If the search was started by a LOST link, sends a `recovery_failed` alert (FR-12). | Arrives at the last good point → HOLD. No last good point stored → HOLD and report. |
| SAFE_STOP | Motors stop within 1 s (NFR-08); below `BATT_CRITICAL` the motor driver is disabled (FR-29). The vehicle keeps relaying, beaconing and sending telemetry. Entered from any state. | Operator resume → HOLD. After a battery stop, resume is accepted only if the pack voltage is back above `BATT_LOW`. |

6.2 Thresholds

Link decisions are based on SNR, not RSSI. The SNR at which LoRa can still demodulate depends only on the spreading factor (SF7 ≈ −7.5 dB, SF9 ≈ −12.5 dB, SF11 ≈ −17.5 dB, SF12 ≈ −20 dB), so a threshold written as “floor \+ margin” stays valid if the SF is changed later (R3, R6). RSSI is still measured, logged and shown on the panel, but it is not used as a trigger because its usable range depends on the noise level at the test site.

All thresholds use the moving average of the last LINK\_AVG\_WINDOW (3) beacons from each neighbour, so a single noisy packet cannot change the state.

| Threshold | Formula | Value at chosen SF |
| :---- | :---- | :---: |
| WEAK | SNR floor \+ SNR\_MARGIN \= −17.5 \+ 5.0 | −12.5  dB |
| GOOD | WEAK \+ HYSTERESIS \= −12.5 \+ 2.0 | −10.5  dB |
| LOST | WEAK \+ HYSTERESIS \= −12.5 \+ 2.0 | 30  s |

A link enters WEAK when its average falls below −12.5 dB and returns to GOOD only when its average rises above −10.5 dB. Between these values the link keeps its previous state. This 2 dB hysteresis band prevents the vehicle from starting and stopping repeatedly when the SNR hovers near a single threshold. A LOST link returns to WEAK or GOOD as soon as beacons are received again and the new average is evaluated.

A cool-down period (SEARCH\_COOLDOWN \= 60 s, to be added to Table 4.4) blocks a new SEARCH right after a RETURN. Without it, a vehicle that returns to its last good point while the link is still WEAK would immediately start the same search again.

6.3 Coordination Between Vehicles

Three rules ensure that only one vehicle moves at a time, so the vehicles never chase each other:

1\.    **Only RV2 searches autonomously.** EV1 and EV3 are Wi-Fi access points for their users and must stay close to them (HR-14). They use only HOLD, RETURN (for operator goto) and SAFE\_STOP, and they move only when the operator sends a goto command. The Navigation module rejects any target more than EV\_MAX\_DIST (20 m) from the vehicle's deployment position or any move without a GPS fix (C-11, FR-31).

2\.    **RV2 pauses while an end vehicle moves.** Every beacon carries the sender's operating state (Section 5.3). While a neighbour reports that it is moving, RV2 stays in HOLD and does not start a new search. After the neighbour stops, RV2 waits for a full LINK\_AVG\_WINDOW of new beacons before acting, so its decision is based on the new geometry.

3\.    **Operator commands have priority.** A stop, resume or goto received over MQTT and forwarded by EV3 overrides the autonomous state machine on the target vehicle. A stop is handled immediately by controlTask without waiting for the 200 ms period (Section 4.3).

**Direction of a step:** RV2 needs to know which way to drive to approach a neighbour. It gets EV1's position from the TELEMETRY packets that it already forwards to EV3. EV3's position is its deployment position stored in the configuration file, which stays accurate to within 20 m because EV3 cannot move further than that. If RV2 has no GPS fix, it cannot compute a bearing, so it stays in HOLD and reports the missing fix in its telemetry so the operator can act.

&nbsp;

### 6.4 Why a Full Optimization Algorithm Is Not Used

With three vehicles in a line, positioning is essentially a one-dimensional problem: RV2 only has to find a point between EV1 and EV3 where both of its links are acceptable. When one link is weak, the obvious direction is toward the weaker neighbour, so there is no large search space that would justify an optimizer.

Optimization methods such as particle swarm optimization, gradient search or building a signal-strength map need many measurements at many positions. For a ground vehicle, every measurement point costs driving time and battery, and the search would be much slower than the 120 s target of NFR-02. In addition, RSSI and SNR readings vary by several dB between packets at the same position because of multipath and obstacles. A mathematically optimal position computed from these readings would not be reliably better than a position that simply has both links above the threshold, since the difference would be smaller than the measurement noise. A further limitation is the 5 m accuracy of the GPS receiver, which is larger than the 2 m step length and makes fine-grained positioning unrealistic.

A threshold state machine with hysteresis avoids these problems. It needs only the current averaged link states and a few parameters, uses very little CPU time and memory on the ESP32, and produces behaviour that can be predicted, tested state by state (T-04) and explained to the operator. Its goal is a sufficient position rather than the best one, and that is enough for this project.

&nbsp;

---

## **7\. Monitoring and Logging Interface**

### **7.1 Monitoring Panel**

The panel runs on the operator laptop and reads the MQTT topics of Section 5.4. It is arranged as follows:

text

```
+------------------+------------------+------------------+
|     EV1 card     |     RV2 card     |     EV3 card     |
+------------------+------------------+------------------+
|  Link view: EV1 <- RSSI/SNR -> RV2 <- RSSI/SNR -> EV3  |
+----------------------------+---------------------------+
|       Position plot        |          Chat log         |
+----------------------------+---------------------------+
|    Alerts and controls: Stop / Resume (per vehicle)    |
+--------------------------------------------------------+
```

&nbsp;

| Panel Area | Content |
| :---- | :---- |
| Vehicle cards (×3) | Mode, state, battery voltage, GPS fix, last seen; EV3 marked offline on Last Will, EV1 / RV2 marked not reporting after 75 s (three telemetry intervals) |
| Link view | RSSI / SNR of EV1–RV2 and RV2–EV3, coloured green (GOOD), yellow (WEAK) or red (LOST) |
| Position plot | Vehicle positions from GPS, drawn without online map tiles |
| Chat log | All messages with timestamp and delivery status |
| Controls | Stop / Resume / Go to (lat, lon) per vehicle, with command acknowledgement or "command not delivered" on timeout |
| Alerts | Deployment and link-recovery alerts |

**Implementation:** Node-RED dashboard on the laptop, subscribed to the local Mosquitto broker. It works without an internet connection, which is needed because the laptop is joined to EV3's Wi-Fi AP.

### **7.2 Log Format**

| Log | Location | Format | Fields |
| :---- | :---- | :---- | :---- |
| Vehicle local log | ESP32 flash | CSV | `time, mode, state, peer, msgId, rssi, snr, lat, lon, batt, event` |
| Base station telemetry log | Laptop | CSV | `time, vehicle, mode, state, batt, peer, rssi, snr, lat, lon, fix` |
| Base station chat and command log | Laptop | CSV | `time, type, vehicle, msgId, content, status` |

A vehicle with two neighbours writes one row per neighbour. `event` records connectivity events (link lost, link recovered); end vehicles also log message send and receive times (FR-30). Vehicle logs use GPS time, or uptime while there is no GPS fix. When the flash space reserved for the log is full, the oldest entries are overwritten.

---

## 8\. Design Decisions

The options and prices come from the Hardware Proposal, Cost Table and Order List; all prices include VAT. Each decision is linked in the Rationale column to the requirements and constraints in the SRS.&nbsp;

| \# | Decision | Options | Pros | Cons | Chosen | Rationale |
| :---- | :---- | :---- | :---- | :---- | :---: | :---- |
| D1 | Microcontroller | ESP32-WROOM-32 | Mature Wi-Fi AP, captive portal and web server libraries; dual core with FreeRTOS; RadioLib support; lowest price (346 TL); team experience&nbsp; | Higher power draw with Wi-Fi on; ADC2 unusable with Wi-Fi; strapping pins limit free GPIOs&nbsp; | ✅ | One board must run the radio, motors and web chat page (HR-04, FR-20, FR-32, FR-33); two cores keep the radio task separate from Wi-Fi (NFR-15); budget (C-04) |
|  |  | Raspberry Pi Pico W | PIO hardware suits encoder inputs; documented C/C++ SDK&nbsp; | Less SRAM (264 KB); fewer examples for AP \+ captive portal; higher price (≈ 515 TL)&nbsp; |  |  |
|  |  | Raspberry Pi Pico 2 W | More SRAM (520 KB); secure boot&nbsp; | Highest price (≈ 624 TL); availability unconfirmed; newer platform with fewer libraries&nbsp; |  |  |
| D2 | LoRa module | E22-900M22S (SPI) | Full SX1262 control; per-packet RSSI/SNR; low RX current (6.8 mA); TCXO; RadioLib support; in stock&nbsp; | SMD 1.27 mm pads need wires or adapters; TCXO and RF switch must be configured by firmware&nbsp; | ✅ | Per-packet link metrics are the input of repositioning (FR-01, FR-02, HR-01); low RX current helps NFR-05; mounting handled by C-09 and HR-05 |
|  |  | E22-900T22D (UART) | Easy wiring; AT-command configuration&nbsp; | No per-packet SNR; fixed 1 MHz channel steps; little control over radio timing&nbsp; |  |  |
|  |  | Seeed XIAO ESP32S3 & Wio-SX1262 kit | Integrated MCU and radio; Meshtastic support&nbsp; | Out of stock before purchase; a second MCU would still be needed for motors and Wi-Fi&nbsp; |  |  |
| D3 | Network protocol | Custom relay protocol | One firmware for radio, motors and web; full control of forwarding, beacon timing, airtime and link metrics&nbsp; | Development effort; forwarding, ACK, deduplication and encryption must be written and tested&nbsp; | ✅ | Wi-Fi AP and motor control on the same ESP32 (HR-04, FR-20); beacon and header control (FR-34, FR-35); duty-cycle accounting (FR-23, C-02) |
|  |  | Meshtastic | Ready mesh, encryption and phone app&nbsp; | Occupies the whole MCU and cannot create a Wi-Fi AP; users need the app; little control over routing and metrics&nbsp; |  |  |
|  |  | LoRaWAN&nbsp; | Standard, widely supported&nbsp; | Needs a gateway with backhaul and a network server; star topology without relaying&nbsp; |  |  |
| D4 | Positioning algorithm | Threshold state machine with hysteresis&nbsp; | Simple to implement and test state by state; 2 dB hysteresis and 3-beacon averaging make it robust to RSSI/SNR noise; negligible CPU and memory use; SF-independent thresholds (floor \+ margin); bounded search time (6 × 2 m steps ≈ 96–108 s)&nbsp; | Finds an acceptable position, not the optimum; relies on GPS for step direction and the last good point&nbsp; | ✅ | Local, step-based decisions without central commands (FR-03, FR-07, FR-16); search fits the 120 s target (NFR-02); stop handling within 1 s (NFR-08); see Section 6.4 |
|  |  | Optimization (PSO / gradient / signal map)&nbsp; | Can find a better position in theory; uses more of the measured data&nbsp; | Needs many measurements and movements (battery, time); the gain is smaller than RSSI/SNR noise and the 5 m GPS error; harder to test and explain&nbsp; |  |  |
|  |  | Fixed relay position (no repositioning)&nbsp; | No movement logic; lowest power use&nbsp; | Cannot react when obstacles or moved end vehicles weaken a link; does not meet the project's adaptive repositioning goal |  |  |
| D5 | Telemetry transport | MQTT (Mosquitto on laptop)&nbsp; | Lightweight publish/subscribe; several tools (panel, logger) read the same topics; Last Will marks EV3 offline&nbsp; | Needs a broker on the laptop; EV3 needs an MQTT client library&nbsp; | ✅ | Telemetry gateway and override path (FR-37); offline detection (FR-19); base station display and logging (FR-17, HR-15, NFR-06) |
|  |  | HTTP polling / WebSocket | No broker; works in any browser | Polling adds delay and load on EV3; no built-in offline detection; EV3 must serve every client&nbsp; |  |  |
| D6 | Base station link&nbsp; | Laptop joins EV3's Wi-Fi AP&nbsp; | No extra hardware; same AP as the team-side chat page&nbsp; | Laptop must stay within about 20 m of EV3&nbsp; | ✅&nbsp; | Matches the SRS architecture (FR-37, HR-14, HR-15); no extra cost (C-04); vehicle count fixed at 3 (C-03) |
|  |  | Separate LoRa node on the laptop (4th E22 \+ USB MCU) | Laptop can be anywhere in LoRa range&nbsp; | Extra hardware (≈ 1,100 TL); a fourth node adds airtime to the chain (C-02)&nbsp; |  |  |
|  |  | EV3 joins a laptop hotspot / external router&nbsp; | Laptop not tied to EV3's AP&nbsp; | EV3 would have to be AP and station at once; extra equipment in the field&nbsp; |  |  |
| D7 | Web chat hosting&nbsp; | Web page served from ESP32 flash with captive portal&nbsp; | Works on any phone or tablet browser; no app or internet needed&nbsp; | Limited clients and message history in ESP32 memory&nbsp; | ✅&nbsp; | No app installation (FR-20, FR-32, NFR-13, NFR-14); native apps are out of scope; FR-33 sets 4 clients and 50 messages |
|  |  | Native Android app over BLE | Richer interface; offline storage on the phone&nbsp; | iOS users excluded; app must be installed; one phone per vehicle&nbsp; |  |  |
| D8 | Encryption | AES-128 with a pre-shared network key&nbsp; | Uses the ESP32's hardware AES; low overhead; protects chat content&nbsp; | Same key on all vehicles; key changes need re-flashing or configuration&nbsp; | ✅&nbsp; | NFR-04, FR-35 |
|  |  | No encryption | Simplest; smallest packets&nbsp; | Anyone with an SX1262 radio can read or inject chat and control packets&nbsp; |  |  |
| D9 | Motor driver&nbsp; | DRV8833 | Two channels; PWM; overcurrent, undervoltage and thermal protection; small; 90 TL | Motor supply ≤ 10.8 V, so 12 V motors need the 10 V boost; current depends on the board's package&nbsp; | ✅&nbsp; | Protection and price (HR-08, C-04); voltage limit handled by the 10 V rail (HR-11) |
|  |  | TB6612FNG&nbsp; | Motor supply up to 15 V; separate logic supply&nbsp; | Higher price (≈ 117–132 TL); absolute maximum ratings only, not continuous board currents&nbsp; |  |  |
|  |  | L9110&nbsp; | Lowest price (≈ 42 TL)&nbsp; | 0.8 A limit leaves little headroom for starts and stalls; no protection&nbsp; |  |  |
|  |  | L298N&nbsp; | Common, simple&nbsp; | Sold out at both suppliers; about 2 V bridge drop and high heat&nbsp; |  |  |
| D10 | GPS receiver&nbsp; | GY-NEO6MV2 (NEO-6M) | Lowest price (249 TL); UART; about 5 m accuracy&nbsp; | Older, GPS-only receiver; end-of-life family&nbsp; | ✅&nbsp; | GPS is used only for logging, the 20 m end-vehicle limit and returning to the last good point, where 5 m is enough (HR-06, FR-08, FR-31); budget (C-04) |
|  |  | NEO-M8N (GY-GPSV3)&nbsp; | Multi-GNSS; 2.5 m CEP accuracy&nbsp; | About 3× the price (≈ 765 TL)&nbsp; |  |  |
|  |  | NEO-7M&nbsp; | Backup battery and EEPROM on board&nbsp; | Also end-of-life; higher price (≈ 420 TL) without a clear accuracy gain&nbsp; |  |  |
| D11 | Power architecture&nbsp; | 2S2P pack, 5 V buck for electronics, 10 V boost for motors&nbsp; | Electronics isolated from motor current; motor speed does not fall as the pack discharges; 10 V stays within the DRV8833 limit&nbsp; | Two converters to set and check; boost losses (≈ 15%)&nbsp; | ✅&nbsp; | HR-09, HR-11, NFR-05 (runtime margin in Section 3.3) |
|  |  | 2S pack directly on the motors&nbsp; | One converter fewer&nbsp; | Motor voltage falls from 8.4 V to 6.8 V during discharge; 12 V motors run at only about 60–70 RPM&nbsp; |  |  |
|  |  | 3S pack&nbsp; | Closer to the motors' 12 V rating&nbsp; | 12.6 V when full exceeds the DRV8833 limit; needs a 3S BMS and charger&nbsp; |  |  |
| D12 | Drive layout | 2WD differential drive (2 motors per vehicle)&nbsp; | Simple wiring; two driver channels; easier wheel odometry&nbsp; | Traction depends on the caster and surface&nbsp; | ✅&nbsp; | Flat test area (A-01, C-05); one DRV8833 per vehicle (HR-07, HR-08); encoder option (HR-17) |
|  |  | 4WD skid steer&nbsp; | Better traction&nbsp; | Twice the motors and current; wheel slip makes odometry unreliable&nbsp; |  |  |

---

## **9\. Requirements Traceability**

### **9.1 Traceability Matrix**

All functional, non-functional and hardware requirements of SRS v2 are listed below.

| Req. ID | Requirement (short) | Component(s) | Section | Test ID |
| :---: | :---- | :---- | :---: | :---: |
| FR-01 | Record sender, RSSI, SNR of each packet | Radio driver | 4.2 | T-03 |
| FR-02 | Average RSSI / SNR; detect degraded link | Link monitor | 4.2, 6.2 | T-03 |
| FR-03 | Step toward the weaker neighbour and re-measure | Positioning controller | 6.1 | T-04 |
| FR-04 | Forward packets, also while stopped | Relay protocol | 3.4, 5 | T-02 |
| FR-05 | Produce telemetry at a set interval | Telemetry / gateway | 5.4 | T-05 |
| FR-06 | Stop a selected vehicle with one command | Monitoring panel, Positioning controller | 6.1, 7.1 | T-09 |
| FR-07 | Hold position when links are good | Positioning controller | 6.1 | T-04 |
| FR-08 | Return to the best position if margins worsen | Positioning controller, Navigation | 6.1 | T-04 |
| FR-09 | Handle a blocked path | Obstacle sensor, Positioning controller | 3.2, 6.1 | T-24 |
| FR-10 | Mark a link lost after beacon timeout | Link monitor | 6.2 | T-03 |
| FR-11 | Search for a lost neighbour | Positioning controller | 6.1 | T-20 |
| FR-12 | Return and report if recovery fails | Positioning controller, Telemetry / gateway | 6.1, 5.4 | T-20 |
| FR-13 | Resume and log recovery time | Positioning controller, Config and logging | 6.1, 7.2 | T-20 |
| FR-14 | Acknowledge commands and resume | Relay protocol, Positioning controller | 5.3, 6.1 | T-09 |
| FR-15 | Log commands; report delivery failure | Monitoring panel | 7.1, 7.2 | T-09 |
| FR-16 | Decide movement locally | Positioning controller | 6 | T-04 |
| FR-17 | Display and store telemetry | Monitoring panel | 7 | T-05 |
| FR-18 | Store telemetry when base station unreachable | Config and logging | 7.2 | T-08 |
| FR-19 | Flag offline / not reporting vehicles | Monitoring panel, Telemetry / gateway | 5.4, 7.1 | T-08 |
| FR-20 | Wi-Fi AP and web chat on end vehicles | Web chat server | 3.4, 4.2 | T-01 |
| FR-21 | Drop duplicates; enforce hop limit | Relay protocol | 5.2 | T-02 |
| FR-22 | Show delivered / not delivered | Web chat server | 4.2 | T-21 |
| FR-23 | Track airtime; defer at the limit | Relay protocol | 4.2, 5.1 | T-13 |
| FR-24 | Initialise and report failures | Radio driver, Config and logging | 4.2 | T-22 |
| FR-25 | Stay still until neighbours are heard | Positioning controller, Link monitor | 4.2, 6.1 | T-22 |
| FR-26 | Keep working without GPS | Navigation, Relay protocol | 4.2 | T-17 |
| FR-27 | Measure battery and check thresholds | Battery ADC | 3.2 | T-23 |
| FR-28 | Low battery: static relay mode | Positioning controller | 6.1 | T-23 |
| FR-29 | Critical battery: motor power off | Positioning controller | 6.1 | T-23 |
| FR-30 | Retain experiment logs | Config and logging, Monitoring panel | 7.2 | T-25 |
| FR-31 | Limit end vehicle distance | Positioning controller, Navigation | 3.4, 6.3 | T-10 |
| FR-32 | Captive portal to the chat page | Web chat server | 4.1 | T-01 |
| FR-33 | 4 devices, last 50 messages | Web chat server | 4.2 | T-11 |
| FR-34 | Broadcast beacons | Relay protocol | 5.3 | T-03 |
| FR-35 | Packet header; discard invalid packets | Relay protocol | 5.2 | T-12 |
| FR-36 | End-to-end ACK and retries | Relay protocol | 2.3, 5.3 | T-21 |
| FR-37 | EV3 gateway for telemetry and commands | Telemetry / gateway | 5.4 | T-05 |
| NFR-01 | PDR ≥ 90 % | Relay protocol, Positioning controller | 5, 6 | T-02 |
| NFR-02 | Restore a lost link within 120 s | Positioning controller | 6.1 | T-20 |
| NFR-03 | Duty-cycle and power limits | Relay protocol, Radio driver | 5.1 | T-13 |
| NFR-04 | AES-128 and WPA2 | Relay protocol, Wi-Fi AP | 5.2, 8 | T-12 |
| NFR-05 | 60 min mixed \+ 30 min relay | Power subsystem | 3.3 | T-07 |
| NFR-06 | Panel updated every 30 s; easy override | Monitoring panel | 7.1 | T-05 |
| NFR-07 | Modular, configurable firmware | All firmware modules | 4 | T-28 |
| NFR-08 | ≤ 0.5 m/s, stop within 1 s, power switch | Motor PWM, Power subsystem | 3.1, 6.1 | T-09 |
| NFR-09 | Latency ≤ 10 s for 90 % | Relay protocol | 5 | T-06 |
| NFR-10 | Chain connected ≥ 90 % of the time | Positioning controller | 6 | T-26 |
| NFR-11 | Relayed range ≥ 2 × direct | LoRa chain | 2 | T-26 |
| NFR-12 | Watchdog restart within 30 s | Task Watchdog Timer, all firmware tasks | 4.3 | T-27 |
| NFR-13 | Chrome and Safari support | Web chat server | 4.2 | T-11 |
| NFR-14 | First message within 2 min | Web chat server, vehicle label | 4.2 | T-11 |
| NFR-15 | Processing delay ≤ 100 ms | radioTask | 4.3 | T-18 |
| HR-01 | SX1262 LoRa module | E22-900M22S | 3.1 | T-14 |
| HR-02 | Configurable power and duty cycle | Radio driver, Relay protocol | 5.1 | T-13 |
| HR-03 | 868 MHz antenna and pigtail | Antenna | 3.1 | T-14 |
| HR-04 | One ESP32 per vehicle | ESP32-WROOM-32 | 3.1 | T-14 |
| HR-05 | Module mounting, power, wiring | E22-900M22S | 3.1, 3.2 | T-14 |
| HR-06 | GPS receiver | GY-NEO6MV2 | 3.1 | T-17 |
| HR-07 | Differential drive ≥ 0.15 m/s | Gear motors | 3.1 | T-16 |
| HR-08 | Protected dual motor driver | DRV8833 | 3.1 | T-16 |
| HR-09 | 2S2P Li-ion pack | Battery pack | 3.1 | T-15 |
| HR-10 | 2S BMS | BMS | 3.1 | T-15 |
| HR-11 | 5 V and 10 V rails | Buck and boost converters | 3.1, 3.3 | T-15 |
| HR-12 | Battery voltage measurement | Battery divider, ADC1 | 3.2 | T-15 |
| HR-13 | 2S charger | Charger | 3.1 | T-15 |
| HR-14 | Wi-Fi AP range ≥ 20 m | ESP32 Wi-Fi AP | 3.4 | T-11 |
| HR-15 | Base station laptop | Operator laptop | 2.2, 7 | T-05 |
| HR-16 | Heading sensor (Should) | BNO055 / MPU-6050 | 3.1, 3.2 | T-19 |
| HR-17 | Wheel encoders (Should) | Encoders | 3.1, 3.2 | T-19 |
| HR-18 | Obstacle sensor (Should) | Obstacle sensor | 3.2 | T-24 |
| HR-19 | Current sensor (Could) | Current sensor, GPIO 35 | 3.2 | T-19 |

### **9.2 Test List**

| Test ID | Name | Method | Setup | Pass Criterion |
| :---: | :---- | :---- | :---- | :---- |
| T-01 | Web chat send | Demonstration | Phone joins EV1 AP, full chain running | Captive portal opens the chat page; message appears on EV3 page; sender sees sending, then delivered |
| T-02 | Two-hop relay | Measurement | No direct EV1–EV3 link; at least 100 messages, some with movement stopped | PDR ≥ 90 %; no message shown twice; packets with hop limit 0 not forwarded |
| T-03 | Link measurement and loss detection | Test | Change the distance, then power off one vehicle | Sender ID, RSSI and SNR recorded; averages kept; link classed degraded below the margin and lost after the beacon timeout; beacons not forwarded |
| T-04 | Repositioning | Test, demonstration | Move EV3 until the RV2 link is degraded; base station disconnected | RV2 steps toward the weaker link and re-measures; holds when links are good; returns to the best position if margins worsen |
| T-05 | Telemetry and panel | Demonstration | Laptop on EV3 AP; a new user operates the panel | Positions, battery, link metrics and modes of all vehicles shown and stored, updated at least every 30 s; user can stop and resume after ≤ 10 min briefing |
| T-06 | Latency | Measurement | Two-hop chain; messages ≤ 64 bytes; GPS-synchronised logs | ≥ 90 % of delivered messages arrive within 10 s |
| T-07 | Battery runtime | Measurement | Full pack; mixed operation, then static relay after the low threshold | ≥ 60 min mixed operation and a further ≥ 30 min relaying |
| T-08 | Base station loss | Test | Disconnect the laptop, then reconnect; power off EV1, then EV3 | Telemetry stored locally and movement unaffected; EV1 not reporting after three intervals; EV3 offline by Last Will |
| T-09 | Operator override and safety | Test | Send Stop and Resume to each vehicle while moving, once while unreachable | Motors stop within 1 s of receiving Stop; acknowledged and logged; relaying continues; Resume restarts from current position; failure shown when no ACK; main switch cuts power; speed ≤ 0.5 m/s |
| T-10 | End vehicle movement limit | Test | Send EV1 a goto target beyond 20 m from its deployment position, then a valid target with the GPS antenna covered | Target beyond the limit rejected; no movement without a GPS fix; vehicle never ends more than 20 m from its deployment position |
| T-11 | Web chat access | Test, demonstration | Android Chrome and iOS Safari; 4 devices; 20 m open space; first-time user | 4 devices share one conversation with the last 50 messages; no app needed; first message sent within 2 min; AP usable at 20 m |
| T-12 | Security and packet validation | Test, inspection | Extra radio listens and sends invalid and wrong-key packets | Payload unreadable without the key; bad packets discarded; non-default key and WPA2 in use |
| T-13 | Duty cycle and transmit power | Analysis, test | Time-on-air calculation and 1 h of logs at maximum load | Each vehicle ≤ 360 s per hour and ≤ 500 mW e.r.p.; sending deferred when the allowance is used up |
| T-14 | Controller and radio hardware | Inspection, test | Assembled vehicle | SX1262 module on SPI with TCXO; antenna, pigtail, mounting, decoupling and wiring as specified; one ESP32 runs all functions |
| T-15 | Power subsystem | Inspection, measurement | Multimeter on rails and battery at several charge levels | 2S2P pack, BMS and charger as specified; 5.0 V rail; motor rail 10.0 V, never above 10.8 V; battery reading within 0.1 V at least every 10 s |
| T-16 | Drive and motor driver | Measurement, inspection | Flat ground; forward, reverse, turns | Speed ≥ 0.15 m/s; independent PWM control; driver within rated voltage with protections |
| T-17 | GPS and operation without fix | Test | Outdoors at a known point, then with the antenna covered | Updates ≥ 1 Hz, about 5 m accuracy; without a fix, relaying continues and position is marked unavailable |
| T-18 | Packet processing delay | Measurement | Timestamped forwarding while motors and web server run | Forwarding delay beyond time on air ≤ 100 ms |
| T-19 | Optional sensors | Test, measurement | Only if fitted | Heading error ≤ 5°; encoders measure step length; battery current logged |
| T-20 | Link loss recovery | Test, measurement | Move a neighbour out of range but within search reach, then beyond it | Restored within 120 s and recovery time logged; otherwise returns to last good position and reports failure; search respects all limits |
| T-21 | Acknowledgement and retries | Test | Send with the destination on, then off | End-to-end ACK marks delivered; retries after timeout; marked not delivered after the last retry |
| T-22 | Start-up | Test | Power on with a neighbour missing, then with the LoRa module disconnected | Role and neighbours loaded; vehicle stays still; missing neighbour or initialisation failure reported |
| T-23 | Low battery | Test, measurement | Adjustable supply in place of the pack | Checked every 10 s; below low threshold: stops moving, reports, keeps relaying; below critical: motor power off |
| T-24 | Obstacle handling | Demonstration, test | Only if HR-18 is fitted; obstacle in the path | Detected at ≥ 0.5 m; stops within 1 s, tries a sideways offset, holds if still blocked |
| T-25 | Experiment logs | Inspection | Logs from one full experiment | Packet IDs, timestamps, link values, connectivity events and positions allow PDR, latency, range, recovery time and λ₂ to be computed |
| T-26 | Connectivity and range | Measurement | Autonomous runs and a direct end-to-end range test at the same site | λ₂ \> 0 for ≥ 90 % of each run; relayed distance ≥ 2 × direct range |
| T-27 | Watchdog recovery | Test | Force a firmware hang | Restarts and resumes relaying (and chat page) within 30 s |
| T-28 | Code structure | Inspection | Review the Git repository | Separate modules with documented interfaces; parameters configurable without recompiling |

---

## **10\. Risks and Fallback Plans**

| \# | Risk | Likelihood | Impact | Fallback Plan |
| :---: | :---- | :---: | :---: | :---- |
| R1 | Component delivery delay | High | High | Use an alternative supplier; start firmware work on any available ESP32 development boards |
| R2 | E22-900M22S soldering / adapter problem | Medium | High | Use an adapter PCB; keep a spare module |
| R3 | RF obstacles make the range shorter than expected | Medium | Medium | Raise the antenna; shorten the step length; raise the SF only if the duty-cycle limit still allows it |
| R4 | Battery life too short for the demo | Low | Medium | Bring spare charged packs; lower the beacon and telemetry rates |
| R5 | GPS accuracy (about 5 m) too low for small moves | High | Medium | Use time-based moves (dead reckoning); add the optional heading sensor (HR-16) or wheel encoders (HR-17) |
| R6 | LoRa traffic exceeds the duty-cycle limit (C-02) | Medium | Medium | Send telemetry and beacons less often; shorten packets; lower the SF if the link margin allows |

---

## 11\. References

1. Semtech Corporation, *SX1261/2 Long Range, Low Power, sub-GHz RF Transceiver – Data Sheet*. Available: https://www.semtech.com/products/wireless-rf/lora-connect/sx1262
2. Semtech Corporation, *AN1200.13: LoRa Modem Designer's Guide* (time-on-air formula).
3. Chengdu Ebyte Electronic Technology Co., *E22-900M22S User Manual*. Available: https://www.cdebyte.com
4. J. Gromes, *RadioLib – Universal wireless communication library for embedded devices*. Available: https://jgromes.github.io/RadioLib/
5. Espressif Systems, *ESP32 Series Datasheet* and *ESP32 Technical Reference Manual*. Available: https://www.espressif.com
6. ETSI, *EN 300 220-2: Short Range Devices operating in the frequency range 25 MHz to 1 000 MHz*.
7. Eclipse Foundation, *Eclipse Mosquitto MQTT Broker*. Available: https://mosquitto.org
8. OpenJS Foundation, *Node-RED*. Available: https://nodered.org
---

## 12\. Revision History

&nbsp;

| Version | Date | Author | Changes |
| :---: | :---: | :---- | :---- |
| 1.0 | 2026-12-13 | Project Team | Initial version |

&nbsp;

&nbsp;