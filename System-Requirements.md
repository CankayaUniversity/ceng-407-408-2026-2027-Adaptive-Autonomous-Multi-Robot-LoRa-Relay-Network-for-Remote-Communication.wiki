# ÇANKAYA UNIVERSITY

### Faculty of Engineering

### Department of Computer Engineering

**CENG 407 – Innovative System Design and Development I**

Fall 2026–2027

# LoRa Relay System

## Software Requirements Specification (SRS)

**Project Team**

| Name Surname | Student ID |
| :---: | :---: |
| Osman Eren ŞAHİN | 202311065 |
| Mehmet Çağrı BARAN | 202111076 |
| Emre Can AYDIN | 202311015 |
| Berkin TAŞ | 202211066 |
| Furkan MUTLU | 202311055 |

Advisor: Faris Serdar TAŞEL

**Submission Date:** 29 November 2026

---

## Table of Contents

1. [Introduction](#1-introduction)
    1. [Purpose](#11-purpose)
    2. [Scope](#12-scope)
    3. [Definitions, Acronyms and Abbreviations](#13-definitions-acronyms-and-abbreviations)
    4. [References](#14-references)
    5. [Overview of the Document](#15-overview-of-the-document)
2. [Overall Description](#2-overall-description)
    1. [Product Perspective](#21-product-perspective)
    2. [Stakeholders and User Characteristics](#22-stakeholders-and-user-characteristics)
    3. [Product Functions](#23-product-functions)
    4. [Use Cases](#24-use-cases)
    5. [Constraints](#25-constraints)
    6. [Assumptions and Dependencies](#26-assumptions-and-dependencies)
3. [Specific Requirements](#3-specific-requirements)
    1. [External Interface Requirements](#31-external-interface-requirements)
    2. [Functional Requirements](#32-functional-requirements)
    3. [Non-Functional Requirements](#33-non-functional-requirements)
    4. [Hardware Requirements](#34-hardware-requirements)
4. [Traceability Matrix](#4-traceability-matrix)
5. [References](#5-references)

[Appendix A: Bill of Materials (BOM)](#appendix-a-bill-of-materials-bom)

---

## 1. Introduction

### 1.1 Purpose

This Software Requirements Specification (SRS) defines the requirements of the LoRa Relay System, the prototype developed in the CENG 407/408 project *Adaptive Autonomous Multi-Robot LoRa Relay Network for Remote Communication*. It covers the system's functional, non-functional, interface and hardware requirements, the constraints and assumptions it works under, and how each requirement will be verified. It follows the structure of IEEE Std 830-1998 [1] and builds on the team's Literature & Technology Review. The intended readers are:

* the project team, who will use it as the basis for the System Architecture document and for implementation and testing in CENG 408;
* the project advisor, who will review and approve the scope;
* the course coordinators, who will evaluate it.

### 1.2 Scope

The LoRa Relay System is a proof-of-concept network in which three autonomous ground vehicles form a LoRa relay chain between two user sites: Site A → End Vehicle 1 → Relay Vehicle 2 → End Vehicle 3 → Site B. Each end vehicle creates a local Wi-Fi network with a web chat page, so users at either site can exchange short text messages from any phone or tablet browser without installing an app or having internet access. The messages travel between the end vehicles over LoRa through the relay vehicle, using a lightweight relay protocol written by the team for this three-vehicle chain. Each vehicle runs a single firmware on one ESP32 that drives its LoRa module, measures the RSSI and SNR of its links and repositions the vehicle locally, without central motion commands, to keep its links above a configured margin and to recover lost links; the end vehicles move only within Wi-Fi range of their users. A base station (operator laptop running an MQTT broker) connects to End Vehicle 3 over Wi-Fi, logs telemetry from all vehicles and lets the operator stop or resume any vehicle.

**In scope:**

* Text messaging between users at Site A and Site B through a chain of three vehicles in the EU 868 MHz band
* A lightweight LoRa relay protocol (packet format, beacons, forwarding with hop limit and duplicate suppression, acknowledgements and retries, duty-cycle accounting) implemented on the RadioLib library
* A Wi-Fi access point and captive-portal web chat page on each end vehicle for phones and tablets
* Per-link RSSI/SNR monitoring and degraded or lost link detection on every vehicle
* Decentralised, step-based autonomous repositioning and link-loss recovery, with end vehicles limited to a maximum distance from their users
* A single ESP32 firmware per vehicle covering radio, motion control, GPS, battery monitoring, the web chat page and telemetry
* Telemetry over LoRa and MQTT (position, battery, link metrics, mode), with End Vehicle 3 as the gateway to the base station, and local logging when the base station is unreachable
* Operator stop/resume override and low-battery handling
* Field experiments measuring PDR, latency, range, recovery time and algebraic connectivity (λ₂), plus a supporting Python simulator

**Out of scope:**

* Meshtastic firmware, and compatibility with Meshtastic devices or apps
* General-purpose mesh routing for large or arbitrary networks; the protocol is designed for a three-vehicle chain
* LoRaWAN gateway or network server integration (e.g., The Things Network)
* Internet access for user devices, and native mobile applications
* Voice, image or video transmission
* More than three vehicles or two user sites
* Operation outside the designated test area, on public roads, on rough or steep terrain, or in wet weather
* Operational deployment for real emergency or search-and-rescue missions
* Custom RF, antenna or PCB design

### 1.3 Definitions, Acronyms and Abbreviations

| Term | Definition |
| :---- | :---- |
| ACK | Acknowledgement packet confirming that a data packet reached its destination |
| AES | Advanced Encryption Standard |
| Base station | Operator laptop running an MQTT broker that logs telemetry and sends stop/resume commands |
| Beacon | Short packet each vehicle broadcasts at a fixed interval so that its neighbours can measure link quality |
| BMS | Battery Management System; protects Li-ion cells against over-charge, over-discharge and short circuit |
| BOM | Bill of Materials (Appendix A) |
| Captive portal | Mechanism that redirects a device joining a Wi-Fi network to a local web page automatically |
| Duty cycle | Percentage of a one-hour observation window during which a transmitter is active, limited by BTK regulation for each sub-band |
| End vehicle | Vehicle at either end of the chain (End Vehicle 1 or End Vehicle 3) that provides a Wi-Fi access point and web chat page for nearby user devices and relays their messages over LoRa |
| e.r.p. | Effective radiated power |
| Gateway vehicle | End Vehicle 3, which connects to the base station over Wi-Fi and forwards telemetry and override commands between the base station and the other vehicles |
| GPS | Global Positioning System |
| Hop limit | Counter in each packet that is decreased at every forward; a packet with a hop limit of zero is not forwarded |
| λ₂ | Algebraic connectivity; second-smallest eigenvalue of the network graph's Laplacian matrix; the graph is connected if and only if λ₂ > 0 |
| LoRa | Long Range; a low-power, long-range radio modulation technique |
| MCU | Microcontroller Unit |
| MQTT | Lightweight publish/subscribe messaging protocol used for telemetry |
| NLOS | Non-line-of-sight |
| Packet ID | Number that identifies a packet uniquely for its sender, used to detect duplicates |
| PDR | Packet Delivery Ratio |
| PWM | Pulse-Width Modulation |
| RadioLib | Open-source Arduino library for controlling LoRa transceivers such as the SX1262 |
| Relay vehicle | The middle vehicle (Relay Vehicle 2), which forwards packets between the end vehicles and repositions itself to keep both LoRa links healthy |
| RSSI | Received Signal Strength Indicator |
| SF | Spreading Factor |
| Site | Location of a group of users (Site A at End Vehicle 1, Site B at End Vehicle 3) |
| SNR | Signal-to-Noise Ratio |
| SPI | Serial Peripheral Interface |
| TCXO | Temperature-Compensated Crystal Oscillator; the E22-900M22S's TCXO must be enabled at 1.8 V by the firmware |
| ToA | Time on Air |
| UART | Universal Asynchronous Receiver-Transmitter (serial interface) |
| User device | Phone or tablet that connects to an end vehicle over Wi-Fi and uses a web browser; no app or internet access is required |

### 1.4 References

* **IEEE Std 830-1998** [1]: IEEE Recommended Practice for Software Requirements Specifications, used as the structural guideline for this document.
* **BTK licence-exempt radio regulation** [2]: Frekans Tahsisinden Muaf Telsiz Cihaz ve Sistemleri Hakkında Yönetmelik (Resmî Gazete no. 30608) and its technical criteria for short-range devices, which set the transmit power and duty-cycle limits in the 868 MHz band.
* **Literature & Technology Review** [3]–[11]: prior research on LoRa mesh networks (including Meshtastic), mobile relays, connectivity maintenance and robot-assisted LoRa systems reviewed by the project team.
* **MQTT and broker documentation** [12], [13]: the MQTT 5.0 standard and the Eclipse Mosquitto broker used at the base station.
* **Radio software and hardware** [14], [15]: the RadioLib library and the EBYTE E22-900M22S user manual; other module datasheets are listed with the parts in Appendix A.

### 1.5 Overview of the Document

Section 1 introduces the purpose, scope, terminology and references of the LoRa Relay System. Section 2 describes the system environment, stakeholders, product functions, use cases, constraints, assumptions and dependencies. Section 3 specifies the external interfaces and the functional, non-functional and hardware requirements. Section 4 traces use cases to requirements and verification methods. Section 5 contains the references, and Appendix A presents the Bill of Materials (BOM).

---

## 2. Overall Description

### 2.1 Product Perspective

Communication is hard to establish in remote, disaster-hit or infrastructure-less areas where there is no cellular coverage. LoRa offers long range at very low power, but its links degrade sharply with distance, terrain and non-line-of-sight obstacles. Low antenna height on ground nodes makes this worse.

Existing LoRa solutions only partly address the problem:

* **LoRaWAN** uses a single-hop star-of-stars topology. Two devices can only communicate if a gateway with backhaul and a network server already exist, which cannot be assumed in remote or post-disaster areas [3].
* **LoRa mesh networks**, especially the open-source Meshtastic firmware, let every node act as both an end device and a router using managed flooding. Devices can then exchange text messages over multiple hops without any infrastructure [3]–[6]. In these deployments the relay nodes are fixed (rooftops, masts, hilltops) or carried by people. They cannot react when an obstacle or growing distance weakens a link.
* **Research on mobile relays and connectivity maintenance** shows how robots can position themselves to keep a network connected [7]–[9]. It mostly uses generic, distance-based radio models. These models ignore LoRa-specific constraints: low throughput, duty-cycle limits, and the trade-off between spreading factor, range and airtime.
* **The closest robot-plus-LoRa systems** use LoRa for a different purpose. One uses a LoRa mesh to localise agricultural robots [10]. Another flies a single UAV-mounted LoRa gateway trained with deep meta-reinforcement learning [11]. Neither carries user traffic over a chain of ground relays.

The Literature & Technology Review found no prior work on a chain of repositionable ground relays carrying user traffic over a LoRa mesh. The LoRa Relay System targets this gap.

Three low-cost ground vehicles form the chain End Vehicle 1 → Relay Vehicle 2 → End Vehicle 3. The two end vehicles each create a local Wi-Fi network with a web chat page. Users near End Vehicle 1 (Site A) and users near End Vehicle 3 (Site B) can therefore exchange messages from any phone or tablet browser, without installing an app or having internet access. Each vehicle measures the filtered RSSI and SNR of its LoRa links from the beacons and data packets it receives. The relay vehicle moves in short steps to keep both links above a margin threshold, and the end vehicles adjust their position only within Wi-Fi range of their users. Each vehicle decides on its own from local measurements, so no coordination traffic is added to the limited LoRa channel.

The Literature & Technology Review selected Meshtastic as the mesh firmware. During requirements analysis the team replaced it with its own relay protocol, for two reasons. First, Meshtastic is a complete firmware that occupies the whole microcontroller and cannot create a Wi-Fi access point, so it would need a second microcontroller on every vehicle for motion control and the chat page. Second, a protocol written for the three-vehicle chain gives the repositioning algorithm direct control over beacon timing, radio parameters and per-packet RSSI/SNR. The protocol keeps the mechanisms the review identified as essential for multi-hop LoRa: unique packet IDs, a hop limit, duplicate suppression and acknowledgements [3], [6].

The team's sibling project, the Autonomous Aerial LoRa Relay System, addresses the same problem with drones. The two approaches complement each other. Ground relays offer longer endurance, lower cost and simpler safety constraints. They are, however, limited by terrain and low antenna height.

Each vehicle has one microcontroller running one firmware, built on existing components:

* **The RadioLib library** [14] drives the EBYTE E22-900M22S LoRa module (Semtech SX1262) over SPI and reports RSSI and SNR for every received packet.
* **The team's relay protocol**, on top of RadioLib, handles beacons, packet forwarding, hop limits, duplicate suppression, acknowledgements, retries and duty-cycle accounting.
* **The vehicle control software** runs the repositioning algorithm, drives the motors, reads the GPS and monitors the battery.
* **On the end vehicles**, the firmware also provides the Wi-Fi access point and web chat page, and passes messages between users and the LoRa link.
* **A base station** (operator laptop running an MQTT broker) joins End Vehicle 3's Wi-Fi network. End Vehicle 3 acts as the gateway: it publishes its own telemetry and the telemetry it receives over LoRa from the other vehicles, and forwards the operator's override commands to them. The base station is used only for monitoring and evaluation, and the vehicles keep working without it.

Figure 1 shows the system context. Users connect their phones or tablets over Wi-Fi to End Vehicle 1 or End Vehicle 3 and use its web chat page. Messages travel between the end vehicles over LoRa through Relay Vehicle 2. Each vehicle gets its position from GPS. The base station connects to End Vehicle 3 over Wi-Fi, where the operator monitors the test and can stop or resume any vehicle.


### 2.2 Stakeholders and User Characteristics

| Stakeholder | Description | Technical Expertise | Interaction with the System |
| :---- | :---- | :---- | :---- |
| End user | Person at Site A or Site B who communicates with the other site through the vehicle chain. | Low to none | Connects a phone or tablet to the nearby end vehicle's Wi-Fi network, sends and reads text messages on the web chat page, and checks delivery status. |
| Operator | Person responsible for deployment, supervision and recovery of the vehicles during field tests. | Medium | Places and starts vehicles, monitors position, link quality and battery telemetry, and issues stop and resume commands through the base station. |
| Search-and-rescue team | Potential beneficiary of relay-assisted communication in areas with limited conventional network coverage. | Low to medium | Uses the end vehicles' chat page for short text communication and may coordinate deployment through a trained operator. Operational emergency deployment is not a requirement of the prototype. |
| Project team / Advisor | Developers and academic supervisor responsible for implementation, design review and evaluation. | High | The project team builds the hardware, writes the firmware and protocol, conducts tests and analyses logs; the advisor reviews requirements, design decisions and experimental results. |
| Course coordinators | Academic stakeholders responsible for evaluating project deliverables and compliance with course objectives. | Medium to high | Review the SRS, project documentation, verification evidence and prototype demonstrations. |

### 2.3 Product Functions

* **Message relaying:** Carry text messages from users at End Vehicle 1 to users at End Vehicle 3 and back, over LoRa through Relay Vehicle 2. Each packet carries a unique packet ID and a hop limit; duplicates are dropped, and delivery is acknowledged end to end with retries (UC-05).
* **User web interface:** Provide a Wi-Fi access point and captive-portal chat page on each end vehicle, so any phone or tablet with a browser can send and read messages without an app or internet access (UC-05).
* **Beaconing and link quality monitoring:** Broadcast a short beacon at a fixed interval. Record the RSSI, SNR and sender ID of every received packet, and keep a moving average for each LoRa link to smooth out small-scale fading (UC-01).
* **Autonomous repositioning:** When a link's filtered SNR margin falls below the threshold (e.g. 5 dB above the demodulation floor of the current SF), move a short fixed step toward the weaker neighbour and measure again. When all links are healthy, hold position to save energy. End vehicles only move within Wi-Fi range of their users (UC-01).
* **Link loss detection and recovery:** Detect a silent neighbour after the beacon timeout and search toward its last known side. If the neighbour is not found within the maximum search distance, return to the last position where all links were healthy (UC-02).
* **Telemetry reporting and logging:** Send GPS position, battery voltage, per-link RSSI/SNR and the current mode at a low rate; End Vehicle 3 publishes all vehicles' telemetry to the base station over MQTT. Store telemetry on the vehicle when the base station cannot be reached (UC-04).
* **Manual override:** Let the operator stop and resume autonomous movement of any vehicle. The vehicle keeps relaying while stopped (UC-03).
* **Deployment and start-up:** Initialise the LoRa module, get a GPS fix, confirm all configured LoRa neighbours are heard, and only then enter autonomous mode (UC-06).
* **Battery protection:** Switch to static relay mode at low battery voltage, and cut the motor supply at the critical threshold (UC-07).
* **Regulatory compliance:** Count each vehicle's own airtime and keep transmit power and duty cycle within BTK's limits for the selected 868 MHz sub-band.
* **Evaluation support:** Log enough data to compute PDR, end-to-end latency per hop count, achieved range, time to restore connectivity, algebraic connectivity (λ₂, computed offline), duty-cycle use and energy use after each experiment.

### 2.4 Use Cases

The system keeps two user sites connected through a chain of three vehicles: Site A → End Vehicle 1 → Relay Vehicle 2 → End Vehicle 3 → Site B. Users reach the chain over Wi-Fi at the end vehicles; the vehicles are linked to each other over LoRa. Each vehicle decides its own movement from measured RSSI/SNR; no central controller sends motion commands. The base station (operator laptop) connects to End Vehicle 3 and is used for telemetry, monitoring and manual override.

**Actors**

| Actor | Type | Role |
| :---- | :---- | :---- |
| End User | Primary, human | Person at Site A or Site B; sends and reads text messages on a phone or tablet browser connected to an end vehicle's Wi-Fi network. |
| Operator | Primary, human | Team member who places, starts, stops and recovers the vehicles and watches telemetry at the base station. |
| Vehicle | Primary, system | Ground vehicle with one ESP32 and an E22-900M22S LoRa module; forwards packets and repositions itself. Plays the end-vehicle role (Vehicles 1 and 3) or the relay-vehicle role (Vehicle 2). |
| Base Station | Secondary, system | Operator laptop running the MQTT broker; logs telemetry and sends override commands through End Vehicle 3. |
| GPS | Secondary, external | Provides each vehicle's position and time. |



#### UC-01: Link Degradation Due to an Obstacle

| Field | Description |
| :---- | :---- |
| Actors | Vehicle (primary), GPS |
| Preconditions | All vehicles are in autonomous mode and the chain is connected. Each vehicle broadcasts beacons and keeps a moving-average RSSI/SNR for each of its LoRa neighbours. |
| Trigger | The SNR margin of one of a vehicle's LoRa links falls below the threshold (e.g. 5 dB above the SF demodulation floor), for example because an obstacle or growing distance blocks the path between two vehicles. |
| Postconditions | The vehicle's LoRa links are back above the threshold, or the vehicle holds the best position it found. The new position and link metrics are logged. |

**Main flow:**

1. The vehicle firmware reads the RSSI, SNR and sender ID of each received packet (beacon or data) from the LoRa module.
2. The firmware detects that the filtered SNR margin of one link is below the threshold.
3. The relay vehicle compares its two link margins and moves a short, fixed step toward the weaker neighbour. An end vehicle, which has only one LoRa neighbour, moves a short step toward the relay vehicle only if it stays within its maximum distance from its deployment position (the Wi-Fi coverage limit).
4. The vehicle stops and waits for several new packets on its links.
5. Steps 3–4 repeat until all of the vehicle's links are above the threshold.
6. The vehicle holds its position to save energy.

**Alternative flow:**

1. If moving further would push the relay vehicle's other link below the threshold, the vehicle shall hold the position that balances both margins.
2. If the margins get worse after several steps, the vehicle shall return to the last logged GPS position with the best margins.
3. If an obstacle blocks the path, the vehicle shall stop, try a small sideways offset, and hold position if still blocked.
4. If an end vehicle reaches its maximum distance from its deployment position, it shall hold position and report the degraded link through telemetry.

#### UC-02: Total Link Loss and Recovery

| Field | Description |
| :---- | :---- |
| Actors | Vehicle (primary), Operator |
| Preconditions | Vehicles are in autonomous mode. |
| Trigger | No packet is heard from a LoRa neighbour for the beacon timeout (e.g. three missed beacon intervals), because the neighbour moved out of range or stopped working. |
| Postconditions | The chain is connected again, or the vehicle waits at a safe position. The time to restore connectivity is logged. |

**Main flow:**

1. The vehicle marks the link as lost and records the time of the last packet.
2. The vehicle moves in short steps toward the last known side of the lost neighbour; an end vehicle stays within its maximum distance from its deployment position.
3. After each step, the vehicle listens for the lost neighbour or the next node in the chain.
4. A packet is heard and the link is marked active again.
5. The vehicle returns to normal behaviour (UC-01) and the recovery time is logged.

**Alternative flow:**

1. If the relay vehicle's other link becomes weak while moving, the vehicle shall stop at the furthest position that keeps that link above the threshold.
2. If nothing is heard after the maximum search distance, the vehicle shall return to its last position with all links healthy and wait; the operator is informed through telemetry.

#### UC-03: Operator Manual Override

| Field | Description |
| :---- | :---- |
| Actors | Operator (primary), Base Station, Vehicle |
| Preconditions | The base station is connected to End Vehicle 3's Wi-Fi network, and the target vehicle is reachable over LoRa from End Vehicle 3 (or is End Vehicle 3 itself). |
| Trigger | The operator selects a vehicle and sends a stop command, for example because of a hazard the vehicle cannot detect. |
| Postconditions | The vehicle is in the mode the operator chose. Every override command is logged. |

**Main flow:**

1. The operator sends a stop command for the selected vehicle; the base station publishes it to End Vehicle 3 over MQTT.
2. End Vehicle 3 executes the command itself or forwards it over LoRa as a control packet.
3. The vehicle stops its motors, suspends autonomous repositioning and acknowledges the command.
4. The vehicle keeps relaying packets (and, on an end vehicle, keeps serving the chat page) while stopped.
5. The operator sends a resume command when it is safe.
6. The vehicle resumes autonomous mode from its current position.

**Alternative flow:**

1. If no acknowledgement arrives within the timeout, the base station shall show "command not delivered" and the operator may resend or switch the vehicle off with its main power switch.

#### UC-04: Telemetry Monitoring

| Field | Description |
| :---- | :---- |
| Actors | Operator (primary), Base Station, Vehicle |
| Preconditions | The base station runs the MQTT broker and is connected to End Vehicle 3's Wi-Fi network. |
| Trigger | A vehicle's telemetry interval expires. |
| Postconditions | A timestamped log exists for every vehicle for the whole experiment. |

**Main flow:**

1. The vehicle prepares telemetry: GPS position, battery voltage, RSSI/SNR of each link and current mode.
2. End Vehicle 3 publishes its own telemetry directly; End Vehicle 1 and Relay Vehicle 2 send theirs over LoRa as low-rate telemetry packets, and End Vehicle 3 publishes them.
3. Telemetry is published to a topic per vehicle, such as robot/relay_2/telemetry.
4. The base station stores the message with a timestamp.
5. The operator watches positions, link metrics and battery levels during the test.
6. After the test, the logs are used to compute PDR, latency, range, recovery time and λ₂.

**Alternative flow:**

1. If there is no link to the base station, the vehicle shall store telemetry locally for copying after the test. Vehicle behaviour is not affected, because control does not depend on telemetry.
2. If End Vehicle 3 disconnects, its MQTT Last Will message shall mark it offline. If no telemetry arrives from another vehicle for three telemetry intervals, the base station shall mark that vehicle as not reporting.

#### UC-05: Send Message Between Sites

| Field | Description |
| :---- | :---- |
| Actors | End User (primary), Vehicle |
| Preconditions | Both end vehicles are running with their Wi-Fi access points active. All vehicles use the same frequency, radio parameters and network key. |
| Trigger | An end user types a message on the web chat page and presses send. |
| Postconditions | The message is shown on the chat page at the other site, or the sender is told it was not delivered. |

**Main flow:**

1. The end user connects a phone or tablet to the nearby end vehicle's Wi-Fi network; the captive portal opens the chat page.
2. The user types a message and presses send.
3. The end vehicle's firmware builds a chat packet addressed to the other end vehicle, with a new packet ID and a hop limit, and transmits it over LoRa.
4. The relay vehicle, on hearing the packet for the first time, decrements the hop limit and rebroadcasts it.
5. The destination end vehicle receives the packet and shows the message on its chat page to all connected devices.
6. The destination end vehicle returns an acknowledgement packet along the same chain, and the sender's chat page marks the message as delivered.

**Alternative flow:**

1. If a vehicle has already seen the packet ID, it shall drop the packet.
2. If no acknowledgement arrives within the timeout, the sending end vehicle shall retransmit up to a configured number of retries; after the last retry the chat page shall show the message as not delivered and the user may resend.
3. If the vehicle's duty-cycle allowance is used up, it shall queue the packet until airtime is available.

#### UC-06: Deploy and Start Vehicles

| Field | Description |
| :---- | :---- |
| Actors | Operator (primary), Vehicle, GPS |
| Preconditions | Batteries are charged. Firmware is loaded with the shared radio settings and network key, and each vehicle's chain role (end or relay) and neighbours. |
| Trigger | The operator switches a vehicle on. |
| Postconditions | All three vehicles are in autonomous mode, the chain is connected and both end vehicles' Wi-Fi access points are active. |

**Main flow:**

1. The firmware starts and initialises the LoRa module over SPI (TCXO, RF switch, radio parameters).
2. The GPS module gets a position fix.
3. The vehicle starts sending beacons and listening for its neighbours.
4. The operator places End Vehicle 1 at Site A, End Vehicle 3 at Site B and Relay Vehicle 2 between them.
5. The vehicle confirms that all its configured LoRa neighbours are heard, records its deployment position, starts its Wi-Fi access point if it is an end vehicle, and enters autonomous mode.

**Alternative flow:**

1. If the LoRa module does not initialise, the vehicle shall stay stopped and report the fault on its status LED and serial log.
2. If there is no GPS fix within the timeout, the vehicle shall still relay and reposition using RSSI/SNR, but its positions are not logged. An end vehicle without position information shall not reposition, because it cannot enforce its maximum distance.
3. If a neighbour is not heard, the vehicle shall stay stopped and report the missing link until the operator moves it closer.

#### UC-07: Low Battery Handling

| Field | Description |
| :---- | :---- |
| Actors | Vehicle (primary), Operator |
| Preconditions | Battery voltage is being measured. |
| Trigger | Pack voltage falls below the low threshold (e.g. 6.8 V for the 2S pack). |
| Postconditions | The vehicle is stopped, still relaying if possible, and its battery is not over-discharged. |

**Main flow:**

1. The vehicle stops repositioning and switches to static relay mode, because driving uses far more energy than the radio.
2. The vehicle reports low battery in its telemetry.
3. The vehicle keeps forwarding packets (and, on an end vehicle, keeps serving the chat page).
4. The operator recovers or recharges the vehicle when the test ends.

**Alternative flow:**

1. If the voltage falls below the critical threshold (e.g. 6.4 V), the vehicle shall turn off the motor supply and the BMS protects the cells.

### 2.5 Constraints

| ID | Constraint | Source |
| :---- | :---- | :---- |
| C-01 | Operating frequency: 869.525 MHz in the 869.40–869.65 MHz sub-band. | BTK licence-exempt radio regulation [2] |
| C-02 | Duty-cycle limit: ≤ 10% per device (≤ 360 s of airtime per hour) and transmit power ≤ 500 mW e.r.p. in the 869.40–869.65 MHz sub-band. Beacons, telemetry, control, chat and acknowledgement packets all count toward each vehicle's limit. | BTK licence-exempt radio regulation [2] |
| C-03 | Number of vehicles: 3 (two end vehicles and one relay vehicle) arranged as a single chain; no separate client nodes. | Project scope |
| C-04 | Budget: approximately 10,000 TRY for all hardware listed in Appendix A. | Project team |
| C-05 | Test area: an outdoor site with flat or gently sloped ground and non-line-of-sight obstacles (e.g., buildings), with no public roads or uninvolved traffic; the exact site is to be agreed with the advisor. | Project team / Advisor (A-01, D-08) |
| C-06 | Schedule: CENG 407/408 deadlines. Fall 2026–2027: requirements, design, simulation and a proof-of-concept demonstration (28 December 2026). Spring 2027: full implementation, field testing and final demonstration. | Course timeline |
| C-07 | All vehicles shall use the same radio settings: initially SF11, 250 kHz bandwidth and coding rate 4/5 (equivalent to the LONG_FAST preset studied in the Literature & Technology Review), a common sync word and a common network key. The hop limit must cover the End Vehicle 1 → Relay Vehicle 2 → End Vehicle 3 chain. | Design decision (A-07, D-01) |
| C-08 | Hardware shall be limited to off-the-shelf modules (ESP32-WROOM boards, EBYTE E22-900M22S LoRa modules, NEO-6M GPS, DRV8833 motor drivers, buck and boost converters, 18650 cells); no custom RF hardware or PCBs. | Budget (C-04) / Team expertise |
| C-09 | The E22-900M22S is an SMD module with 1.27 mm pad pitch. It must be mounted with hand-soldered wires or 1.27 → 2.54 mm adapter boards, powered from 3.3 V (never 5 V), and configured by the firmware to enable its 1.8 V TCXO and RF switch. | Component datasheet [15] |
| C-10 | Field tests are limited to dry weather and daylight hours. | Safety / Hardware limitations (A-12) |
| C-11 | End vehicles shall stay within Wi-Fi range of their users: each end vehicle may move at most a configured maximum distance (e.g., 20 m) from its deployment position. | Design decision (ESP32 Wi-Fi range) |

### 2.6 Assumptions and Dependencies

**Assumptions**

* A-01: The test area is flat or gently sloped ground that a low-cost hobby vehicle chassis can drive on; rough or steep terrain is out of scope.
* A-02: GPS reception is available in the test area most of the time, and an accuracy of about 5 m is enough for logging, for enforcing the end vehicles' maximum distance and for returning to known good positions.
* A-03: End users stay within Wi-Fi range of their end vehicle (tens of metres) and are stationary or move at walking speed (≤ 5 km/h).
* A-04: The system carries only short text messages, beacons, control packets and low-rate telemetry; voice, images and video are out of scope.
* A-05: The prototype has 3 vehicles arranged as a chain: Site A → End Vehicle 1 → Relay Vehicle 2 → End Vehicle 3 → Site B.
* A-06: RSSI and SNR, averaged over several packets, are good enough indicators of link quality despite small-scale fading.
* A-07: All vehicles use the same frequency, radio settings, sync word and network key (C-07).
* A-08: Vehicles start each test fully charged, and the operator places them in chain order before autonomous mode starts.
* A-09: Each end user has a phone or tablet with Wi-Fi and a current web browser; no app or internet access is needed. For latency tests, send and receive times are logged by the end vehicles, synchronised to GPS time.
* A-10: Telemetry is used for monitoring and evaluation only; vehicles keep working if the base station is unavailable.
* A-11: No jamming or deliberate attack is expected during tests, so a pre-shared network key and a password-protected Wi-Fi network are sufficient.
* A-12: Field tests take place in dry weather.
* A-13: The base station stays within Wi-Fi range of End Vehicle 3 during tests.

**Dependencies**

* D-01: RadioLib [14] support for the SX1262 in the E22-900M22S, including TCXO and RF-switch control and per-packet RSSI/SNR readout.
* D-02: ESP32 Wi-Fi access point, DNS (captive portal) and web server libraries for the end vehicles' chat page, and current web browsers on user devices.
* D-03: ESP32 toolchain (Arduino core with PlatformIO or the Arduino IDE).
* D-04: Eclipse Mosquitto MQTT broker [13] at the base station and an ESP32 MQTT client library on End Vehicle 3.
* D-05: Delivery of the BOM components, especially the E22-900M22S modules and the remaining 18650 cells.
* D-06: BTK licence-exempt radio regulation [2]; a change in limits would require new radio settings.
* D-07: Python libraries and Meshtastic Site Planner coverage maps for the simulator.
* D-08: Access to an outdoor test site with non-line-of-sight obstacles.
* D-09: Advisor approval of scope and design before implementation in CENG 408.

---

## 3. Specific Requirements

Priority levels: **Must** (required for the proof of concept), **Should** (important but not critical), **Could** (desirable if time allows). Verification methods: **Test**, **Measurement**, **Demonstration**, **Inspection**, **Analysis**.

### 3.1 External Interface Requirements

#### 3.1.1 User Interfaces

**Base Station Operator Interface:** Runs on the operator laptop and displays each vehicle's GPS position (when available), battery voltage/level, per-link RSSI/SNR metrics and current operating mode (autonomous, static relay, stopped, offline or not reporting), updated at least every 30 s. It provides single-command Stop and Resume controls for any selected vehicle, displays command acknowledgements or a "command not delivered" alert on timeout, and surfaces deployment or link-recovery alerts. A new team member shall be able to operate it after a briefing of ≤ 10 min.

**End-User Web Chat Interface:** Served by each end vehicle over its Wi-Fi access point. When a phone or tablet joins the network, a captive portal opens the chat page automatically. The page lets users type and send short text messages (up to 200 characters), shows messages received from the other site, and marks each sent message as sending, delivered or not delivered. It works in current mobile browsers without installing an app, and all devices connected to the same end vehicle see the same conversation.

**Physical Vehicle Interface:** Each vehicle provides an accessible main power switch for manual startup and emergency shut-off, and a status LED. Each end vehicle carries a label with its Wi-Fi network name and password.

#### 3.1.2 Hardware Interfaces

**ESP32 – LoRa Module:** The ESP32-WROOM (38-pin) connects to the E22-900M22S over SPI (SCK, MISO, MOSI, NSS) plus NRST, BUSY, DIO1 (interrupt) and the TXEN/RXEN RF-switch lines. The module is powered from the ESP32 board's 3.3 V output, decoupled with 100 µF + 100 nF capacitors.

**LoRa Module – Antenna:** The E22-900M22S's IPEX socket connects to a vertically mounted 868 MHz SMA antenna via a U.FL–SMA pigtail (≤ 15 cm).

**ESP32 – GPS Module:** The GY-NEO6MV2 (NEO-6M) GPS receiver connects to the ESP32 over UART, providing position and time updates at ≥ 1 Hz.

**ESP32 – Motor Driver & Actuators:** The ESP32 drives the DRV8833 dual motor driver with PWM signals to independently control two 12 V, 100 RPM micro gear motors in a differential-drive configuration. The motor branch is supplied at 10.0 V by an XL6009 boost converter, below the DRV8833's 10.8 V limit.

**Power & Voltage Monitoring:** A 2S2P Li-ion battery pack (7.4 V nominal, 4 × INR18650-32HE) protected by a 2S BMS (≥ 5 A) and charged via a 2S 2 A USB-C charger (8.4 V) powers the vehicle. An MP1584EN buck converter supplies a regulated 5.0 V rail (≥ 3 A) to the ESP32 board, whose 3.3 V output powers the LoRa module and GPS. The XL6009 boost converter supplies the separate motor branch. The ESP32 samples battery voltage through a resistor divider on an ADC1 input (ADC2 inputs cannot be used while Wi-Fi is active), with ≤ 0.1 V error, at least once every 10 s.

**Optional Sensors (Planned):** Interfaces on the ESP32 for a heading sensor (BNO055 or MPU-6050, I²C), wheel encoders (GPIO), an obstacle sensor (≥ 0.5 m range) and a battery current sensor.

#### 3.1.3 Software Interfaces

**Vehicle Firmware:** One firmware per vehicle, written with the ESP32 Arduino core and the RadioLib library, and organised in separate modules:

* *Radio driver:* initialises the E22-900M22S (TCXO 1.8 V, RF-switch pins, frequency, SF, bandwidth, coding rate, sync word, transmit power) and reports RSSI and SNR for each received packet.
* *Relay protocol:* builds, encrypts, sends, receives and forwards packets; handles beacons, packet IDs, hop limits, duplicate suppression, acknowledgements, retries and duty-cycle accounting.
* *Link monitor and repositioning:* keeps filtered RSSI/SNR per neighbour and runs the repositioning and recovery logic.
* *Vehicle I/O:* motor control, GPS parsing, battery measurement and optional sensors.
* *Web chat (end vehicles):* Wi-Fi access point, captive-portal DNS server and web server.
* *Telemetry and gateway:* local logging; on End Vehicle 3, the MQTT client that publishes all vehicles' telemetry and forwards override commands over LoRa.

Configurable parameters (SNR margin, step length, beacon interval and timeout, maximum search distance, end-vehicle maximum distance, ACK timeout and retry count, battery thresholds) are read from a configuration file in flash, so they can be changed without recompiling.

**Base Station Software:** Runs an Eclipse Mosquitto MQTT broker and a monitoring/logging application on the operator laptop. It subscribes to vehicle telemetry topics (e.g., robot/relay_2/telemetry), tracks End Vehicle 3's MQTT Last Will and missing telemetry from the other vehicles, publishes stop/resume override commands, and stores timestamped logs for offline evaluation (PDR, latency, range, recovery time and λ₂).

**Evaluation Tools:** Logged data is exported in a format usable by the team's supporting Python simulator, alongside Meshtastic Site Planner coverage maps.

#### 3.1.4 Communications Interfaces

**LoRa Link (Vehicle-to-Vehicle):** Operates at 869.525 MHz (869.40–869.65 MHz sub-band), initially with SF11, 250 kHz bandwidth and coding rate 4/5. Transmit power is limited to ≤ 500 mW e.r.p. (the E22-900M22S's maximum output is 22 dBm, about 160 mW) and duty cycle to ≤ 10% per device (≤ 360 s/hour) in compliance with BTK regulations. Each packet carries a header with packet type (beacon, chat, ACK, telemetry, control), source, destination, packet ID and hop limit, followed by a payload encrypted with a pre-shared network key (AES-128). Total packet size stays below 255 bytes.

**Wi-Fi Link (User Device – End Vehicle):** 2.4 GHz IEEE 802.11 b/g/n access point on each end vehicle, protected by WPA2 with a password shown on the vehicle label. A captive-portal DNS server redirects all requests to the chat page, which is served over HTTP. No internet connection is provided.

**Wi-Fi / MQTT Link (Base Station – End Vehicle 3):** The base station laptop joins End Vehicle 3's password-protected Wi-Fi network. End Vehicle 3 publishes telemetry for all vehicles, propagates its MQTT Last Will disconnection alert and receives operator stop/resume commands, which it forwards to the other vehicles over LoRa. Autonomous vehicle control does not depend on this link.

### 3.2 Functional Requirements

| ID | Requirement | Priority | Source | Verification |
| :---- | :---- | :---- | :---- | :---- |
| FR-01 | Each vehicle shall read and record the sender ID, RSSI and SNR of each received packet from its LoRa module. | Must | UC-01 | Test |
| FR-02 | Each vehicle shall maintain moving-average RSSI and SNR values for each of its LoRa neighbours and classify a link as degraded when its filtered SNR margin falls below a configured threshold. | Must | UC-01 | Test |
| FR-03 | In autonomous mode, a vehicle detecting a degraded link shall compare the margins of its LoRa links and move a short, configured step toward the weaker neighbour (for an end vehicle, toward the relay vehicle, subject to FR-31), then stop and collect new link measurements before deciding its next movement. | Must | UC-01 | Test |
| FR-04 | Each vehicle shall forward eligible packets between End Vehicle 1 and End Vehicle 3, including while vehicle movement is stopped. | Must | UC-03, UC-05, UC-07 | Test |
| FR-05 | Each vehicle shall produce telemetry (GPS position when available, battery voltage, per-link RSSI/SNR and current operating mode) at a configured telemetry interval. | Should | UC-04, UC-07 | Test |
| FR-06 | The operator shall be able to stop the motors and suspend autonomous repositioning of a selected vehicle with a single override command. | Must | UC-03 | Demonstration |
| FR-07 | Each vehicle shall hold its position when all of its LoRa links meet the configured SNR margin threshold or when further movement would degrade another link below that threshold. | Must | UC-01 | Test |
| FR-08 | When GPS data is available, each vehicle shall record the position with the best observed link margins and return to it if successive repositioning steps worsen the margins. | Should | UC-01 | Test |
| FR-09 | When obstacle detection is available, the vehicle shall stop upon detecting a blocked path, attempt a short sideways offset when safe, and hold position if the path remains blocked. | Should | UC-01 | Demonstration |
| FR-10 | Each vehicle shall mark a neighbour link as lost when no packet is received from that neighbour within the configured beacon timeout and record the time of the last received packet. | Must | UC-02 | Test |
| FR-11 | Each vehicle shall attempt link recovery by moving in short steps toward the last known side of the lost neighbour, listening after each step and stopping if its remaining link would fall below its threshold, the configured maximum search distance is reached, or (for an end vehicle) the limit in FR-31 is reached. | Must | UC-02 | Test |
| FR-12 | Upon reaching the maximum search distance without recovering the link, the vehicle shall return to its last known position with all links healthy when position information is available, hold position and report the recovery failure through telemetry. | Must | UC-02 | Test |
| FR-13 | Upon receiving a packet from the lost neighbour, the vehicle shall mark the link active, resume normal autonomous operation and log the recovery time. | Must | UC-02 | Test |
| FR-14 | Each vehicle shall acknowledge received override commands and resume autonomous repositioning from its current position upon receiving a resume command, provided no safety condition prevents movement. | Must | UC-03 | Test |
| FR-15 | The base station shall log override commands and indicate a command delivery failure if no acknowledgement is received within the configured timeout. | Must | UC-03 | Test |
| FR-16 | Each vehicle shall make autonomous movement decisions locally without requiring motion commands or a continuous connection to the base station. | Must | UC-01, UC-02, UC-04 | Demonstration |
| FR-17 | The base station shall display vehicle positions, link metrics, battery levels and operating modes, and store received telemetry with timestamps and vehicle identifiers. | Should | UC-04 | Demonstration |
| FR-18 | When the base station is unreachable, each vehicle shall store telemetry locally for retrieval after the experiment without interrupting autonomous operation. | Should | UC-04 | Test |
| FR-19 | The base station shall mark End Vehicle 3 offline when its MQTT Last Will message is received, and mark any other vehicle as not reporting when no telemetry has arrived from it for three telemetry intervals. | Should | UC-04 | Test |
| FR-20 | Each end vehicle shall provide a Wi-Fi access point and web chat page through which any connected phone or tablet can send and read short text messages without installing an app or having internet access. | Must | UC-05 | Demonstration |
| FR-21 | Each vehicle shall drop packets whose packet ID it has already seen from the same source, and shall decrement the hop limit when forwarding and not forward packets whose hop limit has reached zero. | Must | UC-05 | Test |
| FR-22 | The web chat page shall mark a sent message as delivered when the end-to-end acknowledgement arrives and as not delivered after the last retry times out. | Must | UC-05 | Test |
| FR-23 | Each vehicle shall calculate the time on air of every packet it transmits, track its airtime over a sliding one-hour window, and defer transmissions when the configured regulatory allowance (C-02) would be exceeded. | Must | UC-05, C-02 | Test |
| FR-24 | At startup, each vehicle shall initialise its LoRa module (TCXO, RF switch and radio settings in C-07), initialise GPS reception and load its configured chain role (end or relay) and LoRa neighbours, and shall report an initialisation failure instead of entering autonomous mode. | Must | UC-06 | Test |
| FR-25 | Each vehicle shall remain stationary during deployment until all configured LoRa neighbours are detected and shall report any missing neighbour before entering autonomous mode. | Must | UC-06 | Test |
| FR-26 | If GPS reception is unavailable, each vehicle shall continue packet relaying, the relay vehicle shall continue RSSI/SNR-based repositioning where feasible, and position information shall be marked as unavailable rather than recording an invalid position. | Must | UC-06 | Test |
| FR-27 | Each vehicle shall measure battery voltage at least once every 10 seconds and compare it against configured low and critical battery thresholds. | Must | UC-07 | Measurement |
| FR-28 | When battery voltage falls below the low threshold, the vehicle shall stop autonomous movement, enter static relay mode, report the low battery condition and continue forwarding packets while sufficient power remains. | Must | UC-07 | Test |
| FR-29 | When battery voltage falls below the critical threshold, the vehicle shall disable motor power and prevent further autonomous movement. | Must | UC-07 | Test |
| FR-30 | The system shall retain experiment logs containing packet identifiers, message send and receive timestamps, link measurements, connectivity events and available positions sufficient for evaluating PDR, latency, range, recovery time and algebraic connectivity (λ₂). | Should | UC-01, UC-02, UC-04, UC-05 | Inspection |
| FR-31 | Each end vehicle shall record its deployment position and shall not move more than a configured maximum distance (e.g., 20 m) from it; if position information is unavailable, the end vehicle shall not reposition. | Must | UC-01, UC-02, UC-06, C-11 | Test |
| FR-32 | Each end vehicle shall redirect web requests from newly connected devices to the chat page (captive portal). | Should | UC-05 | Demonstration |
| FR-33 | Each end vehicle's chat page shall serve at least 4 simultaneously connected devices and show them the same conversation, including at least the last 50 messages since power-on. | Should | UC-05 | Test |
| FR-34 | Each vehicle shall broadcast a beacon containing its ID, chain role and mode at a configured interval (e.g., 10 s), without forwarding received beacons. | Must | UC-01, UC-02, UC-06 | Test |
| FR-35 | Every LoRa packet shall carry a header with packet type (beacon, chat, ACK, telemetry, control), source ID, destination ID, packet ID and hop limit, and receivers shall discard packets with an invalid header or a payload that fails decryption. | Must | UC-05 | Test |
| FR-36 | The destination end vehicle shall return an acknowledgement for each chat packet it receives; the sending end vehicle shall retransmit an unacknowledged chat packet after a configured timeout, up to a configured number of retries. | Must | UC-05 | Test |
| FR-37 | End Vehicle 3 shall act as the gateway between the base station and the chain: it shall publish telemetry received over LoRa from the other vehicles to the MQTT broker and forward override commands from the base station to the target vehicle as control packets. | Should | UC-03, UC-04 | Test |

### 3.3 Non-Functional Requirements

| ID | Category | Requirement | Priority | Verification |
| :---- | :---- | :---- | :---- | :---- |
| NFR-01 | Performance | End-to-end PDR between End Vehicle 1 and End Vehicle 3 shall be ≥ 90% over at least 100 messages when the end vehicles are placed so that no direct link exists between them and the relay vehicle is active. | Must | Measurement |
| NFR-02 | Reliability | After a neighbour link is lost (UC-02), the affected vehicle shall restore the link within 120 s when the neighbour is reachable within the configured maximum search distance. | Should | Measurement |
| NFR-03 | Regulatory | Every vehicle shall stay within the duty-cycle and transmit-power limits in C-02, including beacons, telemetry, control and forwarded packets. Airtime shall be confirmed by time-on-air calculations for the chosen radio settings and by the logs. | Must | Analysis |
| NFR-04 | Security | All LoRa payloads shall be encrypted with a non-default pre-shared network key (AES-128). The end vehicles' Wi-Fi networks, used by both user devices and the base station, shall be protected by WPA2 passwords. | Should | Inspection |
| NFR-05 | Power | Each vehicle shall operate for ≥ 60 min of mixed repositioning and relaying on one full charge of its 2S2P pack, and for a further ≥ 30 min as a static relay after reaching the low-battery threshold. | Should | Measurement |
| NFR-06 | Usability | The base station shall show every vehicle's position, battery level, link metrics and mode, updated at least every 30 s. A team member who has not used the system before shall be able to stop and resume a vehicle after a briefing of ≤ 10 min. | Should | Demonstration |
| NFR-07 | Maintainability | The vehicle firmware shall be organised in separate modules (radio driver, relay protocol, link monitor and repositioning, vehicle I/O, web chat, telemetry/gateway) with documented interfaces, so that the protocol and the control logic can be developed and tested independently. Thresholds and timing parameters shall be configurable without recompiling, and all code shall be kept in Git. | Should | Inspection |
| NFR-08 | Safety | Vehicle speed shall not exceed 0.5 m/s. A vehicle shall stop its motors within 1 s of receiving a stop command or detecting an obstacle (when HR-18 is fitted), and every vehicle shall have an accessible main power switch. | Must | Test |
| NFR-09 | Performance | End-to-end latency for a short text message (≤ 64 bytes) from End Vehicle 1 to End Vehicle 3 through the relay vehicle shall be ≤ 10 s in at least 90% of delivered messages, excluding delays forced by duty-cycle limits. | Should | Measurement |
| NFR-10 | Reliability | The chain shall stay connected (algebraic connectivity λ₂ > 0) for ≥ 90% of the duration of each autonomous experiment. | Should | Measurement |
| NFR-11 | Performance | The relay-assisted End Vehicle 1–End Vehicle 3 distance shall be at least twice the maximum direct end-vehicle-to-end-vehicle range measured at the same site with the same radio settings. | Could | Measurement |
| NFR-12 | Robustness | Because radio, control and web chat run on one microcontroller, a hardware watchdog shall restart the firmware if it hangs, and the vehicle shall resume relaying (and, on an end vehicle, the chat page) within 30 s without operator action. | Should | Test |
| NFR-13 | Interoperability | The web chat page shall work in current versions of Chrome on Android and Safari on iOS/iPadOS without installing an app. | Must | Demonstration |
| NFR-14 | Usability | A first-time end user shall be able to connect to an end vehicle and send a message within 2 min, using only the instructions on the vehicle label. | Should | Demonstration |
| NFR-15 | Performance | The relay protocol's per-packet processing on a vehicle (receive, decrypt, duplicate check, forward decision) shall not delay a forward by more than 100 ms beyond the radio's time on air, while motor control and the web server are running. | Should | Measurement |

### 3.4 Hardware Requirements

Requirements HR-01 to HR-15 are based on the components in Appendix A (BOM). HR-16 to HR-19 cover sensors planned in the Literature & Technology Review that are not yet ordered.

| ID | Component | Requirement | Priority | Verification |
| :---- | :---- | :---- | :---- | :---- |
| HR-01 | LoRa transceiver | Each vehicle shall use an SX1262-based LoRa module with an SPI interface that operates in the band in C-01 and reports RSSI and SNR for each received packet (selected: EBYTE E22-900M22S, 22 dBm, TCXO, IPEX antenna socket; replaces the out-of-stock Seeed XIAO ESP32S3 & Wio-SX1262 kit). | Must | Inspection |
| HR-02 | LoRa transceiver | Transmit power and duty cycle shall be configurable and set within the limits in C-02 (869.525 MHz: ≤ 500 mW e.r.p., ≤ 10% duty cycle). | Must | Analysis |
| HR-03 | Antenna | Each vehicle shall use an 868 MHz antenna with an SMA connector, connected to the LoRa module's IPEX socket through a U.FL–SMA pigtail of ≤ 15 cm, mounted vertically and as high on the vehicle as is mechanically safe. | Must | Inspection |
| HR-04 | Microcontroller | Each vehicle shall have one ESP32 (ESP32-WROOM 38-pin board) with Wi-Fi, running the complete vehicle firmware: radio and relay protocol, repositioning, motor control, GPS, battery monitoring, and on the end vehicles the Wi-Fi access point and web chat page. | Must | Inspection |
| HR-05 | LoRa module mounting and power | The LoRa module shall be mounted with hand-soldered wires or a 1.27 → 2.54 mm adapter board, powered from the ESP32 board's 3.3 V output (≤ 3.7 V), decoupled with ≥ 100 µF and 100 nF capacitors, and wired to ESP32 GPIOs for SPI, NRST, BUSY, DIO1, TXEN and RXEN. | Must | Test |
| HR-06 | GPS module | Each vehicle shall have a GPS receiver with UART output, an update rate of at least 1 Hz and about 5 m accuracy in open sky (GY-NEO6MV2; the Literature & Technology Review proposed the NEO-M8N, and the NEO-6M was selected for the BOM). | Must | Test |
| HR-07 | Vehicle platform | Each vehicle shall use differential drive with two geared DC motors and reach at least 0.15 m/s on flat ground (12 V, 100 RPM micro gear motors, 2 per vehicle, supplied at 10 V). | Must | Measurement |
| HR-08 | Motor driver | The motor driver shall control two motors independently with PWM, have overcurrent and thermal protection, and be supplied within its rated voltage (DRV8833: ≤ 10.8 V; selected for the BOM in place of the TB6612FNG proposed in the Literature & Technology Review). | Must | Inspection |
| HR-09 | Power supply (battery) | Each vehicle shall be powered by a 2S2P Li-ion pack (7.4 V nominal, about 47 Wh) of cells rated for ≥ 10 A continuous discharge (4 × INR18650-32HE). | Must | Inspection |
| HR-10 | Power supply (protection) | The pack shall be protected by a 2S BMS rated ≥ 5 A against over-discharge, overcharge and short circuit. | Must | Inspection |
| HR-11 | Power supply (regulation) | A regulated 5.0 V rail rated ≥ 3 A (MP1584EN buck converter) shall supply the ESP32 board, whose 3.3 V output powers the LoRa module and GPS. The motors shall be on a separate branch supplied at 10.0 V by an adjustable boost converter (XL6009), which shall never be set above 10.8 V. | Must | Measurement |
| HR-12 | Power supply (monitoring) | Battery voltage shall be measured by the ESP32 through a resistor divider on an ADC1 input with ≤ 0.1 V error at least once every 10 s. | Must | Measurement |
| HR-13 | Power supply (charging) | Each vehicle shall have its own 2S charger with an 8.4 V charge voltage (2S 2 A USB-C charging module). | Must | Inspection |
| HR-14 | End-vehicle Wi-Fi access point | Each end vehicle's ESP32 shall provide a 2.4 GHz Wi-Fi access point that user devices and the base station can use at a distance of at least 20 m in open space. | Must | Measurement |
| HR-15 | Base station | A laptop with Wi-Fi shall run the MQTT broker and store telemetry from all vehicles. | Must | Demonstration |
| HR-16 | Sensors (heading) | Each vehicle should have a heading sensor with ≤ 5° error (BNO055 or MPU-6050). | Should | Test |
| HR-17 | Sensors (odometry) | Each vehicle should have wheel encoders to measure the length of short repositioning steps. | Should | Test |
| HR-18 | Sensors (obstacle) | Each vehicle should detect obstacles at least 0.5 m ahead, so that collisions can be avoided and counted. | Should | Test |
| HR-19 | Sensors (current) | Battery current should be measured to report energy use per experiment. | Could | Measurement |

---

## 4. Traceability Matrix

| Use Case | Functional Requirements | Related NFR / HR | Verification |
| :---- | :---- | :---- | :---- |
| **UC-01:** Link Degradation Due to an Obstacle | FR-01, FR-02, FR-03, FR-07, FR-08, FR-09, FR-16, FR-30, FR-31, FR-34 | NFR-01, NFR-05, NFR-07, NFR-08, NFR-10, NFR-11, NFR-12; HR-01, HR-03, HR-04, HR-05, HR-06, HR-07, HR-08, HR-16, HR-17, HR-18 | Test, Demonstration, Measurement, Inspection |
| **UC-02:** Total Link Loss and Recovery | FR-10, FR-11, FR-12, FR-13, FR-16, FR-30, FR-31, FR-34 | NFR-02, NFR-07, NFR-08, NFR-10, NFR-12; HR-01, HR-04, HR-05, HR-06, HR-07, HR-08, HR-16, HR-17, HR-18 | Test, Demonstration, Measurement, Inspection |
| **UC-03:** Operator Manual Override | FR-04, FR-06, FR-14, FR-15, FR-37 | NFR-04, NFR-06, NFR-08; HR-04, HR-08, HR-14, HR-15 | Test, Demonstration, Inspection |
| **UC-04:** Telemetry Monitoring | FR-05, FR-16, FR-17, FR-18, FR-19, FR-30, FR-37 | NFR-04, NFR-06, NFR-10; HR-04, HR-06, HR-12, HR-14, HR-15, HR-19 | Test, Demonstration, Measurement, Inspection |
| **UC-05:** Send Message Between Sites | FR-04, FR-20, FR-21, FR-22, FR-23, FR-30, FR-32, FR-33, FR-35, FR-36 | NFR-01, NFR-03, NFR-04, NFR-09, NFR-11, NFR-13, NFR-14, NFR-15; HR-01, HR-02, HR-03, HR-04, HR-05, HR-14 | Test, Demonstration, Measurement, Analysis, Inspection |
| **UC-06:** Deploy and Start Vehicles | FR-24, FR-25, FR-26, FR-31, FR-34 | NFR-07, NFR-08; HR-01, HR-02, HR-04, HR-05, HR-06, HR-09, HR-10, HR-11, HR-13 | Test, Inspection, Analysis |
| **UC-07:** Low Battery Handling | FR-04, FR-05, FR-27, FR-28, FR-29 | NFR-05, NFR-08; HR-09, HR-10, HR-11, HR-12, HR-19 | Test, Measurement, Inspection |

---

## 5. References

[1] IEEE Recommended Practice for Software Requirements Specifications, IEEE Std 830-1998.

[2] Bilgi Teknolojileri ve İletişim Kurumu (BTK), "Frekans Tahsisinden Muaf Telsiz Cihaz ve Sistemleri Hakkında Yönetmelik," Resmî Gazete, no. 30608, 27 Nov. 2018; and BTK, "Frekans Tahsisinden Muaf Telsiz Cihaz ve Sistemleri — Teknik Ölçütler (Kısa Mesafe Erişimli Telsiz Cihazları)." Available: https://www.btk.gov.tr/uploads/pages/sinif1-teknik-olcut.pdf (accessed Nov. 16, 2026).

[3] A. W.-L. Wong, S. L. Goh, M. K. Hasan, and S. Fattah, "Multi-Hop and Mesh for LoRa Networks: Recent Advancements, Issues, and Recommended Applications," *ACM Computing Surveys*, vol. 56, no. 6, Art. no. 136, 2024.

[4] T. G. Durand and M. J. Booysen, "Performance Evaluation of a Mesh-Topology LoRa Network," *Sensors*, vol. 25, no. 5, Art. no. 1602, 2025.

[5] G. A. Hernandez Ortiz, E. S. Quiroz Puentes, and J. de J. Rugeles, "Resilience Analysis in Off-Grid LoRa Mesh Networks: Evaluation of Meshtastic Profiles in Long-Range Propagation Scenarios," arXiv:2605.17063, 2026.

[6] Meshtastic Project, "Meshtastic Documentation." Available: https://meshtastic.org/docs/ (accessed Nov. 16, 2026).

[7] V. K. Mehta and F. Arrichiello, "Connectivity maintenance by robotic Mobile Ad-hoc NETwork," arXiv:1312.2526, 2013.

[8] M. M. Zavlanos, M. B. Egerstedt, and G. J. Pappas, "Graph-Theoretic Connectivity Control of Mobile Robot Networks," *Proc. IEEE*, vol. 99, no. 9, pp. 1525–1540, 2011.

[9] J. Kim, P. Ladosz, and H. Oh, "Optimal communication relay positioning in mobile multi-node networks," *Robotics and Autonomous Systems*, vol. 129, Art. no. 103517, 2020.

[10] R. Iakovlev and A. Saveliev, "Approach to Implementation of Local Navigation of Mobile Robotic Systems in Agriculture with the Aid of Radio Modules," *Telfor Journal*, vol. 12, no. 2, pp. 92–97, 2020.

[11] M. Naderi Soorki et al., "Catch Me If You Can: Deep Meta-RL for Search-and-Rescue using LoRa UAV Networks," arXiv:2306.02911, 2023.

[12] OASIS, "MQTT Version 5.0," OASIS Standard, 2019. Available: https://mqtt.org/

[13] Eclipse Foundation, "Eclipse Mosquitto: An open source MQTT broker." Available: https://mosquitto.org/

[14] J. Gromeš, "RadioLib: Universal wireless communication library for embedded devices." Available: https://github.com/jgromes/RadioLib

[15] Chengdu Ebyte Electronic Technology Co., Ltd., "E22-900M22S User Manual: SX1262 868/915 MHz SPI SMD LoRa Module."

---

## Appendix A: Bill of Materials (BOM)

Hardware for three vehicles. Prices include VAT; rows 2–6 were checked on 24.11.2026, rows 7–11 on 25.11.2026 and row 1 on 29.11.2026, and are confirmed at purchase. Chassis and mechanical parts were already purchased.

| # | Component | Part | Qty | Unit (TL) | Total (TL) | Related HR |
| :--- | :--- | :--- | :---: | ---: | ---: | :--- |
| 1 | LoRa module | EBYTE E22-900M22S (SX1262, SPI, 868 MHz) | 3 | 730.02 | 2,190.06 | HR-01, HR-02, HR-05 |
| 2 | Microcontroller | ESP32-WROOM CP2102 38-pin, USB Type-C | 3 | 346.12 | 1,038.36 | HR-04, HR-14 |
| 3 | Antenna | 868 MHz RF antenna, SMA male, 5 cm | 3 | 90.00 | 270.00 | HR-03 |
| 4 | GPS module | GY-NEO6MV2 | 3 | 249.00 | 747.00 | HR-06 |
| 5 | Motor driver | DRV8833 2-channel | 3 | 90.00 | 270.00 | HR-08 |
| 6 | Gear motor | 12 V 12 mm 100 RPM micro DC motor | 6 | 228.00 | 1,368.00 | HR-07 |
| 7 | Antenna pigtail | IPEX (U.FL) to SMA female, 15 cm | 3 | 46.64 | 139.92 | HR-03 |
| 8a | Li-ion cell | Tenpower INR18650-32HE, 3200 mAh, 10 A | 12 | 196.50 | 2,358.00 | HR-09 |
| 8b | Battery protection | 2S 5 A BMS | 3 | 34.45 | 103.35 | HR-10 |
| 9a | Buck converter | MP1584EN, set to 5.0 V | 3 | 50.40 | 151.20 | HR-11 |
| 9b | Boost converter | XL6009, set to 10.0 V (motor branch) | 3 | 68.97 | 206.91 | HR-07, HR-11 |
| 10a | Wiring | 140-piece jumper wire set (shared) | 1 | 62.63 | 62.63 | – |
| 10b | Perfboard | 5 × 10 cm | 3 | 11.11 | 33.33 | HR-05 |
| 11 | Charger | 2S Li-ion 8.4 V 2 A, USB Type-C | 3 | 79.50 | 238.50 | HR-13 |
| | **Subtotal** | | | | **9,177.26** | Shipping not included |

Not yet priced: 100 µF and 100 nF decoupling capacitors and a 100 kΩ / 47 kΩ battery divider per vehicle, optional 1.27 → 2.54 mm adapter boards for the LoRa modules, the main power switches and status LEDs, and the sensors in HR-16 to HR-19. The base station is a team member's existing laptop.