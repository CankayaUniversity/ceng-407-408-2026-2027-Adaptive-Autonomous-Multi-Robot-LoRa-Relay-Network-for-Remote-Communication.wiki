# ÇANKAYA UNIVERSITY
 
### Faculty of Engineering
 
### Department of Computer Engineering
 
**CENG 407 – Innovative System Design and Development I**
 
Fall 2026–2027
 
# Adaptive Autonomous Multi-Robot LoRa Relay Network for Remote Communication
 
## Project Final Report
 
**Project Team**
 
| Name Surname | Student ID |
| :---: | :---: |
| Osman Eren ŞAHİN | 202311065 |
| Mehmet Çağrı BARAN | 202111076 |
| Emre Can AYDIN | 202311015 |
| Berkin TAŞ | 202211066 |
| Furkan MUTLU | 202311055 |
 
&nbsp;
 
Advisor: Faris Serdar TAŞEL
 
**Submission Date:** 25 December 2026
 
---
 
## Abstract
 
&nbsp;
 
Reliable communication is hard to establish in areas without cellular coverage, such as disaster zones and remote field sites. Long Range (LoRa) radio covers long distances at low power, but its links weaken when obstacles block the path. This project designs a relay network of three ground vehicles that carries text messages between two sites and moves the middle vehicle when a link becomes weak. Users connect to the nearest end vehicle over Wi-Fi and chat through a web page, without installing an application or having internet access. Each vehicle uses one ESP32 microcontroller and one SX1262-based LoRa module, and runs a relay protocol designed by the team. The relay vehicle measures the signal-to-noise ratio of its two links and uses a threshold-based state machine to decide when to move, stop or return. During this semester, the team completed the literature review, the requirements specification with 71 requirements, the system architecture and the project plan, and ran an early simulation. The LoRa modules have been purchased, but the vehicles have not been assembled yet, and no hardware tests have been carried out. In CENG 408, the team will complete the vehicles and compare a moving relay with a fixed relay in outdoor tests.
 
**Keywords:** LoRa, mobile relay, multi-robot systems, ESP32, wireless communication
 
---
 
## Table of Contents
 
- [Abstract](#abstract)  
- [1\. Introduction](#1-introduction)  
- [2\. Literature and Technology Review](#2-literature-and-technology-review)  
- [3\. System Requirements](#3-system-requirements)  
- [4\. System and Hardware Design](#4-system-and-hardware-design)  
- [5\. Firmware and Communication Design](#5-firmware-and-communication-design)  
- [6\. Relay Positioning Algorithm](#6-relay-positioning-algorithm)  
- [7\. User Interface and Monitoring](#7-user-interface-and-monitoring)  
- [8\. Implementation Status](#8-implementation-status)  
- [9\. Testing and Results](#9-testing-and-results)  
- [10\. Project Management](#10-project-management)  
- [11\. Conclusion and Future Work](#11-conclusion-and-future-work)  
- [References](#references)  
- [Appendix A. Mandatory Project Report Supplement Form](#appendix-a-mandatory-project-report-supplement-form)  
- [Appendix B. Project Documents](#appendix-b-project-documents)
 
---
 
## 1\. Introduction
 
### 1.1 Background and Motivation
 
Search and rescue teams, disaster response units and field researchers often work where cellular networks are missing or damaged. They still need to exchange short messages, such as a location, a status report or a request for help. Building fixed infrastructure in these places takes time, and satellite equipment may be too expensive for small teams.
 
LoRa is a suitable radio technology for this need. It trades data rate for range and can receive signals below the noise floor \[1\]. Its low data rate is not suitable for voice or video, but it is enough for text messages and telemetry. It can also be used without a licence in Türkiye within defined power and duty-cycle limits \[2\].
 
Range alone does not solve the problem. Buildings, vegetation and terrain weaken the signal, and users may move after the network is deployed. A relay that was placed well at the start can therefore become badly placed later. This project puts the relay on a ground vehicle, so that it can measure its links and change its position when they weaken.
 
### 1.2 Problem Definition
 
**Users and environment.** The system serves two groups: field users in an area without cellular or internet coverage, and a team located outside that area. Both groups have ordinary phones or tablets and need to exchange short text messages. An operator also needs to see the state of the vehicles and stop them when necessary. The prototype is intended for flat or gently sloped outdoor ground with obstacles that block the line of sight.
 
**Why a direct link fails.** Two devices close to the ground have limited radio range. Obstacles on the path cause additional loss, and distance-based models do not fully predict it \[3\], \[4\]. When the signal-to-noise ratio falls below the limit of the selected spreading factor, packets can no longer be received. A higher spreading factor extends the range, but it increases the time on air. This consumes the 10% duty-cycle allowance faster \[1\], \[2\].
 
**Why existing solutions are not enough.** A fixed relay extends the range, but it cannot react when an obstacle appears or a user moves. The LoRa mesh studies we reviewed mainly use static or human-carried nodes \[5\], \[6\], \[7\]. Studies on robot relay positioning mostly use general distance-based radio models and do not consider LoRa limits such as low throughput and duty cycle \[8\], \[9\]. Ready-made mesh solutions such as Meshtastic normally need a phone application \[10\], which users without internet access cannot download at the site.
 
The system must therefore solve three problems together: carry messages over more than one hop, keep the links usable when conditions change, and remain accessible from any phone browser. It must do this with low-cost hardware and within the radio regulation.
 
**Problem statement:** Two groups without a shared network need a low-cost way to exchange text messages from ordinary phones, through a LoRa relay that can detect a weakening link and reposition itself to restore it.
 
&nbsp;
 
### 1.3 Objectives and Success Criteria
 
&nbsp;
 
Table 1 lists the objectives and the measurable target for each.
 
*Table 1 – Objectives and success criteria*
 
| Objective | Target | Requirement |
| :---- | :---- | :---: |
| Deliver messages through the relay | PDR ≥ 90% over at least 100 messages, with no direct link between the end vehicles | NFR-01 |
| Recover a lost link autonomously | Within 120 s when the neighbour is within the search distance | NFR-02 |
| Stay within the radio regulation | ≤ 10% duty cycle and ≤ 500 mW e.r.p. | NFR-03 |
| Deliver short messages quickly | ≤ 10 s for at least 90% of delivered messages (≤ 64 bytes) | NFR-09 |
| Extend the range | At least twice the direct range at the same site | NFR-11 |
| Need no app or internet | Chat page works in Chrome on Android and Safari on iOS | NFR-13 |
 
PDR is the packet delivery ratio, the share of sent messages that reach the destination.
 
&nbsp;
 
### 1.4 Scope of CENG 407
 
CENG 407 covers the requirements, the design, simulation and a proof-of-concept demonstration. Full implementation, field testing and the final demonstration are planned for CENG 408\. The design covers three vehicles in a single chain, two-hop message delivery, web chat pages on the two end vehicles, link monitoring, threshold-based repositioning, and telemetry to an operator laptop.
 
The following items are out of scope: networks with more than three vehicles, general mesh routing, internet access for users, voice or media transfer, rough terrain, wet weather, and use in real emergency missions. The vehicles were not assembled in time, so the demonstration on 28 December uses an animation and a presentation (Section 8.1). The current status of each part is given in Sections 8 and 9\.
 
### 1.5 Report Organization
 
Section 2 reviews related work. Section 3 summarises the requirements. Sections 4 to 7 describe the system. Section 8 reports the implementation status, and Section 9 the tests and results. Section 10 covers project management, and Section 11 concludes the report.
 
---
 
## 2\. Literature and Technology Review
 
### 2.1 LoRa and Multi-hop Networks
 
LoRa is a physical-layer modulation based on chirp spread spectrum. It gives long links at low power, but only at low data rates. The main setting is the spreading factor (SF). Each step from SF7 to SF12 increases the range, but it also roughly doubles the time on air and halves the data rate \[5\]. A LoRa receiver can decode signals below the noise floor, down to an SNR of about −7.5 dB at SF7 and −20 dB at SF12. The gap between the measured SNR and this floor is the link margin, and our relay vehicle uses it to decide when to move.
 
A long time on air also uses up the transmission time allowed by regulation. In Türkiye, licence-exempt radios must follow the BTK technical limits \[2\]. Most of the 863–870 MHz band is limited to 25 mW e.r.p. and a duty cycle of 0.1% or 1%, unless listen-before-talk is used. The 869.4–869.65 MHz sub-band allows 500 mW e.r.p. and a 10% duty cycle, which equals 360 s per hour. We selected 869.525 MHz for this reason.
 
LoRaWAN uses a star topology, so it needs a gateway and a network server \[6\], \[7\]. Multi-hop networks remove this need. Wong et al. review proactive, reactive and hybrid routing, and report that reactive protocols scale slightly better because they update routing tables less often \[1\]. In a simulation with static nodes, the mesh of Durand and Booysen raised the average packet delivery ratio of nodes more than 5.8 km from the gateway from 40.2% to 73.78% \[5\]. Hernandez Ortiz et al. compared the Meshtastic presets in a wired bench test and found that link resilience depends mainly on the spreading factor \[6\]. However, each extra hop adds delay, airtime and another chance of packet loss. Our design therefore uses one relay and two hops.
 
### 2.2 Mobile Relays and Connectivity Maintenance
 
A relay network can be described as a graph: each vehicle is a node, and each usable radio link is an edge. The algebraic connectivity λ₂ is the second-smallest eigenvalue of the Laplacian matrix of this graph \[11\]. It is greater than zero only when every node can reach every other node, and a larger value means that the network is harder to split \[12\], \[13\].
 
Several studies use this idea to move robots. Mehta and Arrichiello move each robot in the direction that increases λ₂ the most \[14\]. Zavlanos et al. compare methods that protect every link with methods that only keep the whole network connected \[12\]. Kim, Ladosz and Oh predict the communication quality at candidate positions and place the relays accordingly \[9\]. Wang et al. also cover the case in which the connection is already lost, and bring the robots back together \[8\].
 
These methods are designed for teams with many possible links. Our network is a chain of three nodes, EV1–RV2–EV3, without a usable direct link between the end vehicles. If either link fails, the network is split, so λ₂ \> 0 means exactly that both links work. RV2 can therefore check its two links directly. It does not have to compute λ₂ or exchange extra data over the slow LoRa channel.
 
We use λ₂ only for evaluation. It will be calculated after each experiment from the logged link data. NFR-10 requires it to stay above zero for at least 90% of each run, and test T-26 in Section 9 checks this.
 
### 2.3 Related Systems
 
Table 2 compares the closest systems with ours. Two of them combine robots with LoRa, but neither moves a ground vehicle to carry user messages: one uses the radio to locate robots \[15\], and the other controls a flying gateway \[16\]. The remaining three move robots or relays to keep a team connected or in formation, but they do not use LoRa \[8\], \[9\], \[17\]. Their link models therefore do not include the duty-cycle limit or the long time on air that shape our design. Our system is smaller and simpler than most of them, and it does not search for the best possible position. It only looks for a position where both links are good enough.
 
*Table 2 – Comparison with related systems*
 
| Work | Platform | Radio / protocol | Positioning method | Difference from our work |
| :---- | :---- | :---- | :---- | :---- |
| Iakovlev and Saveliev \[15\] | Ground platforms and UAVs with ESP32 LoRa modules | LoRa mesh | Localisation from received signal strength | Uses the mesh to locate robots (error about 8–17 m), not to carry user messages; our vehicles relay chat messages and take their position from GPS&nbsp; |
| Naderi Soorki et al. \[16\] | UAV as a flying LoRa gateway | LoRa | Deep meta-reinforcement learning | Single aerial gateway that searches for a lost person and needs training; ours is a two-hop ground chain that carries chat messages with a fixed rule&nbsp; |
| Caniago et al. \[17\] | ESP32 differential-drive robots, indoor | ESP-NOW mesh | Formation control | Short range (about 8–10 m) and indoor only; robots move to keep a formation, while ours move to repair a weak link&nbsp; |
| Kim, Ladosz and Oh \[9\] | Multi-agent, indoor | Not LoRa-specific | Optimal relay positioning | Predicts link quality with a Gaussian process and an indoor model, then optimises the position; ours measures the real LoRa link after each short step&nbsp; |
| Wang et al. \[8\] | Crazyflie nano-quadrotors | Generic proximity model | Connectivity planner (MPC–CLF–CBF) | Treats a link as a distance limit and assumes that each robot knows the global state; ours uses measured SNR and local decisions&nbsp; |
| **This project** | Three low-cost ground vehicles | LoRa with a custom relay protocol | SNR-threshold state machine | – |
 
### 2.4 Research Gap and Contribution
 
The reviewed work falls into two groups. Studies of LoRa meshes mainly use nodes that are static or carried by people \[5\], \[6\], \[7\]. Studies of relay positioning and connectivity maintenance move the robots, but they rely on distance-based or other radio models that are not specific to LoRa \[14\], \[12\], \[8\], \[9\]. Such models leave out the low data rate, the duty-cycle limit and the trade-off between spreading factor and airtime. In the literature we reviewed, we did not find a ground relay that repositions itself to carry user messages over LoRa.
 
This project addresses the gap with three contributions:
 
* **System design:** three low-cost ground vehicles that form a two-hop chain with a custom LoRa relay protocol. Users need only a browser, with no app and no internet connection.  
* **Local repositioning rule:** the relay vehicle decides from the SNR of the periodic beacons. Positioning adds no other coordination traffic to the radio channel.  
* **Evaluation plan:** experiments that compare a fixed relay with a moving relay by delivery ratio, recovery time and energy use. These experiments are planned for CENG 408\.
 
### 2.5 Change of Technology After the Review
 
The review proposed Meshtastic firmware on a Seeed XIAO ESP32S3 and Wio-SX1262 kit. We changed this at the end of November for two reasons. The kit was out of stock, and Meshtastic would have occupied the whole microcontroller without offering the Wi-Fi access point that the chat page needs. The design therefore uses one ESP32-WROOM-32 and one EBYTE E22-900M22S module per vehicle, with our own relay protocol. This gives us control over forwarding, beacon timing and airtime, but we must write and test these functions ourselves.
 
Some of the original kits were delivered in December. They contain the same SX1262 transceiver, so our protocol, radio settings and link thresholds also apply to them. Section 4 still describes the E22 version. If the kits are used in the vehicles, the wiring and pin assignment must be revised.
 
---
 
## 3\. System Requirements
 
### 3.1 Stakeholders and Use Cases
 
The system has two main user groups. End users are the people at the two sites. They need only a phone or tablet with a browser and no technical knowledge. The operator is a team member who places and starts the vehicles, watches the monitoring panel and can stop a vehicle at any time. Search and rescue teams are potential beneficiaries, but use in real emergencies is not a requirement of the prototype. The project team, the advisor and the course coordinators build, review and evaluate the system.
 
The vehicles are also actors, because they forward packets and decide their own movement. The base station and the GPS support them.
 
Table 3 summarises the use cases.
 
*Table 3 – Use cases*
 
| ID | Use case | Actor | Summary |
| :---: | :---- | :---- | :---- |
| UC-01 | Link Degradation Due to an Obstacle | Vehicle, GPS&nbsp; | The SNR margin of a link falls below its threshold. The relay vehicle moves in short steps toward the weaker neighbour until its links are good again, then holds its position.&nbsp; |
| UC-02 | Total Link Loss and Recovery | Vehicle, Operator&nbsp; | No packet is heard from a neighbour before the beacon timeout. The vehicle searches toward its last known side. If this fails, it returns to the last good position and informs the operator.&nbsp; |
| UC-03 | Operator Manual Override | Operator, Base Station, Vehicle&nbsp; | The operator stops or resumes a vehicle from the panel. A stopped vehicle acknowledges the command and keeps relaying.&nbsp; |
| UC-04 | Telemetry Monitoring | Operator, Base Station, Vehicle&nbsp; | Each vehicle reports its position, battery voltage, link metrics and mode. The base station displays and stores the data.&nbsp; |
| UC-05 | Send Message Between Sites | End User, Vehicle&nbsp; | A user sends a message from the chat page. It passes through the relay to the other site, and the sender sees whether it was delivered.&nbsp; |
| UC-06 | Deploy and Start Vehicles | Operator, Vehicle, GPS&nbsp; | The operator places the vehicles in chain order. Each vehicle stays still until its radio is ready and all its neighbours are heard.&nbsp; |
| UC-07 | Low Battery Handling | Vehicle, Operator&nbsp; | At low battery voltage, the vehicle stops moving, reports it and keeps relaying. At the critical voltage, it switches off motor power.&nbsp; |
 
### 3.2 Requirements Summary
 
SRS v2 follows IEEE Std 830-1998 \[18\] and defines 71 requirements. Table 4 shows how they are distributed by priority.&nbsp;
 
*Table 4 – Requirements by type and priority*
 
| Type | Must | Should | Could | Total |
| :---- | :---: | :---: | :---: | :---: |
| Functional (FR) | 27 | 10 | 0 | 37 |
| Non-functional (NFR) | 4 | 10 | 1 | 15 |
| Hardware (HR) | 15 | 3 | 1 | 19 |
| **Total** | **46** | **23** | **2** | **71** |
 
The most important "Must" requirements fall into four topics.
 
* **Messaging:** Users send and read messages on a web page served by the end vehicles, without an app or internet access (FR-20). Vehicles forward packets even while they are stopped (FR-04) and drop duplicates (FR-21). The destination acknowledges each chat message, and the sender retries if no acknowledgement arrives (FR-36). At least 90% of the messages must be delivered when no direct link exists (NFR-01).  
* **Link monitoring:** Each vehicle broadcasts beacons (FR-34), keeps moving averages of RSSI and SNR for each neighbour (FR-02), and marks a neighbour as lost after the beacon timeout (FR-10).  
* **Repositioning:** The vehicle moves in short steps toward the weaker neighbour (FR-03) and holds its position when its links are good (FR-07). It makes these decisions locally, without the base station (FR-16). End vehicles stay within 20 m of their deployment position (FR-31).  
* **Safety:** The operator can stop a vehicle with one command (FR-06), and the motors must stop within 1 s (NFR-08). Motor power is disabled at the critical battery voltage (FR-29).
 
Telemetry display (FR-17) and the recovery time of 120 s (NFR-02) are "Should" requirements. The complete list is given in the SRS (Appendix B).
 
### 3.3 Constraints, Standards and Safety
 
**Radio regulation.** The system operates at 869.525 MHz, in the 869.40–869.65 MHz sub-band (C-01). The BTK rules for licence-exempt devices allow at most 500 mW e.r.p. and a 10% duty cycle in this sub-band, which equals 360 s of airtime per hour for each vehicle (C-02). Beacons, telemetry, chat, commands and acknowledgements all count toward this limit.
 
**Budget and hardware.** The hardware budget is about 10,000 TL for three vehicles (C-04). The design therefore uses only off-the-shelf modules and no custom circuit boards (C-08).
 
**Test area.** Tests need an outdoor site with flat or gently sloped ground and obstacles that block the line of sight. The site must have no public roads or uninvolved traffic, and it will be agreed with the advisor (C-05). Tests are limited to dry weather and daylight (C-10).
 
**Movement limit.** An end vehicle may move at most 20 m from its deployment position, so that its users stay within Wi-Fi range (C-11). Without a GPS fix, it does not reposition.
 
**Safety.** The speed of a vehicle is limited to 0.5 m/s. The motors must stop within 1 s of a stop command or, if an obstacle sensor is fitted, of detecting an obstacle. Every vehicle has an accessible main power switch (NFR-08). A battery management system protects the Li-ion pack against over-discharge, overcharge and short circuit (HR-10).
 
**Data protection.** LoRa payloads are encrypted with AES-128, and the Wi-Fi networks are protected with WPA2 passwords (NFR-04).
 
---
 
## 4\. System and Hardware Design
 
### 4.1 System Overview
 
The system has three vehicles in a chain, as shown in Figure 1\. End Vehicle 1 (EV1) serves the field users, Relay Vehicle 2 (RV2) forwards packets and repositions itself, and End Vehicle 3 (EV3) serves the team and acts as the gateway to the operator laptop.
 
Two wireless technologies are used. Wi-Fi covers the short distance between a user's device and the nearest end vehicle, because phones and tablets already support it. LoRa connects the vehicles, because it covers longer distances at low power.
 
In normal operation, EV1 and EV3 are outside each other's direct LoRa range, so every message between them passes through RV2. The position of RV2 therefore determines whether the chain works. For this reason, only RV2 searches for a better position autonomously. The end vehicles stay close to their users and move only when the operator commands it, up to 20 m from their deployment position.
 
The operator laptop joins the Wi-Fi network of EV3 and runs an MQTT broker and a monitoring panel. EV3 publishes the status of all vehicles to the broker and forwards operator commands over LoRa. The chain does not depend on the laptop: if it is disconnected, message relaying and repositioning continue.
 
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
 
### 4.2 Message Flow
 
Figure 2 shows how a chat message travels from a field user to the team side.
 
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
 
&nbsp;
 
*Figure 2 – Chat message flow from a field user to the team side*
 
When a field user submits a text message through the browser interface, the phone sends an HTTP POST request to EV1, which stores the entry as *sending* and queues an encrypted LoRa `DATA` frame with a monotonic `Message ID` and `TTL = 1`. RV2 receives the frame, verifies its integrity tag, checks its duplicate buffer, decrements `TTL` to `0`, increments `hopCount` to `1`, and rebroadcasts the packet. EV3 decodes the payload, displays the message on its local web chat page, publishes it to the operator's MQTT broker, and transmits an end-to-end `ACK` back along the chain via RV2. Once EV1 receives the matching `ACK`, it updates the message status to *delivered*. If no `ACK` arrives within `ACK_TIMEOUT` (5 s), EV1 retransmits the same `Message ID` up to `MAX_RETRY` (2) times before marking the message *not delivered*. Because each node caches recently seen `(Source ID, Message ID)` pairs, retransmitted copies are suppressed and never displayed twice.&nbsp;
 
### 4.3 Vehicle Hardware
 
All three vehicles carry the same hardware, shown in Figure 3\. The role of a vehicle is set by its configuration, so any vehicle can replace another. This also means that one design, one parts list and one test procedure are enough.
 
**Controller and radio.** One ESP32-WROOM-32 \[19\] runs the radio, the motors and the chat page. We chose it for its built-in Wi-Fi, its two cores and its low price. The E22-900M22S \[20\] connects over SPI and reports RSSI and SNR for every packet. The UART version of the module does not report SNR for each packet, and our positioning rule depends on this value.
 
**Position and drive.** The GY-NEO6MV2 GPS is accurate to about 5 m. This is enough for logging, for the 20 m limit of the end vehicles and for returning to the last good point. It is too coarse to check a single 2 m search step, so short steps are timed instead. Each vehicle has two geared motors in a differential drive, so one DRV8833 driver is sufficient. The driver has overcurrent and thermal protection, but its supply must stay at or below 10.8 V. The 12 V motors therefore run at 10 V.
 
**Power.** A 2S2P Li-ion pack feeds two separate rails through a battery management system (BMS) and a main switch. The 5 V rail supplies the electronics and the 10 V rail supplies the motors, so a motor start does not pull down the supply of the radio. The radio and the GPS use the 3.3 V output of the ESP32 board.
 
The pin table is given in the System Architecture document, Section 3.2. It is still a planned assignment, because no breadboard test has been done. The pins for a heading sensor and wheel encoders are reserved, but these parts are optional.
 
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
 
&nbsp;
 
*Figure 3 – Hardware block diagram of a single vehicle*
 
Table 5 lists what differs between the roles.
 
*Table 5 – Role differences between vehicles*
 
| Feature | EV1 | RV2 | EV3 |
| :---- | :---: | :---: | :---: |
| Hardware | Identical | Identical | Identical |
| Wi-Fi AP \+ web chat | ✅ | ❌ | ✅ |
| MQTT gateway | ❌ | ❌ | ✅ |
| Packet forwarding | ❌(originates and terminates chat) | ✅ | ❌(originates and terminates chat) |
| Beacons, link monitoring, telemetry | ✅ (telemetry over LoRa to EV3) | ✅ (telemetry over LoRa to EV3) | ✅ (publishes directly to MQTT) |
| Repositioning | Limited: within 20 m of its deployment position, only with GPS (C-11, FR-31) | ✅ Full search and return | Limited: within 20 m of its deployment position, only with GPS (C-11, FR-31) |
 
### 4.4 Power Design
 
Table 6 gives the expected current of each consumer.
 
*Table 6 – Power budget (datasheet values and estimates)*
 
| Consumer | Rail | Typical Current | Peak Current | Notes |
| :---- | :---: | :---: | :---: | :---- |
| ESP32 (Wi-Fi AP active) | 5 V → 3.3 V | ≈ 120 mA | 240 mA | Peak during Wi-Fi transmission; typical value is an estimate for an AP with a few clients |
| ESP32 (Wi-Fi off, RV2) | 5 V → 3.3 V | ≈ 50 mA | ≈ 70 mA | CPU active, radio off |
| E22-900M22S | 3.3 V | 6.8 mA RX | 119 mA TX at 22 dBm | Average ≤ 18 mA at the 10% duty-cycle limit (C-02) |
| GPS | 3.3 V | ≈ 45 mA | ≈ 70 mA | Peak during satellite acquisition |
| 2 × motors | 10 V | ≈ 2 × 100 mA (assumed) | ≈ 2 × 500 mA stall (assumed) | No current data from the supplier; to be measured |
| **Total** |  | ≈ 190 mA at 5 V \+ 0.2 A at 10 V | ≈ 430 mA at 5 V \+ 1.0 A at 10 V | RV2 is about 70 mA lower on the 5 V rail |
 
&nbsp;
 
With converter losses included, the electronics draw about 1.0 W from the pack and the running motors about 2.4 W. The pack stores about 47 Wh, and we expect to use about 38 Wh before the low-battery limit of 6.8 V.
 
NFR-05 requires 60 minutes of mixed operation and then 30 minutes as a static relay. One hour of continuous driving would use about 3.4 Wh. Even if both motors were stalled for the whole hour, the vehicle would use about 13 Wh, which is one third of the usable energy. The static 30 minutes need about 0.5 Wh more. The estimate therefore meets NFR-05 with a wide margin.
 
These figures are calculated, not measured. Three values still need a bench test: the running and stall current of the motors, the temperature of the 3.3 V regulator on the ESP32 board (about 0.7 W of heat at peak current), and the accuracy of the battery voltage reading (≤ 0.1 V, HR-12). If the Seeed kits replace the ESP32 board and the E22 module, the first three rows of Table 6 must also be updated.
 
---
 
## 5\. Firmware and Communication Design
 
### 5.1 Firmware Architecture
 
All vehicles run one firmware built on the ESP32 Arduino core and FreeRTOS. Figure 4 shows its layers.
 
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
 
The firmware is organised into three layers above the ESP32 Arduino and FreeRTOS platform so that radio communication, positioning logic, and peripheral drivers can be developed and tested independently (`NFR-07`). The **Driver Layer** wraps hardware peripherals through C++ interfaces: RadioLib \[21\] for the SX1262 transceiver (1.8 V TCXO, RF switch, DIO1 interrupts), TinyGPS++ for UART2 NMEA parsing, four LEDC PWM channels for the DRV8833 motor driver, ADC1 (GPIO 34\) for battery voltage sensing, and the Wi-Fi AP/DNS/HTTP stack. The **Service Layer** implements the custom relay protocol, moving-average RSSI/SNR link monitoring, waypoint and step-based navigation, and flash configuration/CSV logging. The **Application Layer** coordinates the positioning state machine (`HOLD`, `SEARCH`, `RETURN`, `SAFE_STOP`), the captive-portal web chat server on EV1 and EV3, and periodic telemetry plus the MQTT gateway on EV3. To guarantee deterministic timing on the dual-core ESP32-WROOM-32, FreeRTOS tasks are split across both cores. Because the ESP-IDF Wi-Fi and TCP/IP stacks execute on Core 0 (`PRO_CPU`), `webTask` and `telemetryTask` are pinned to Core 0 at lower priorities. Time-critical `radioTask` (woken directly by DIO1 interrupt notifications) and `controlTask` (200 ms period with immediate override/obstacle wake-up) are pinned to Core 1 (`APP_CPU`). This isolation prevents HTTP or MQTT traffic from delaying packet forwarding (`NFR-15`) or emergency motor stops (`NFR-08`). Each vehicle loads its role (`EV1`, `RV2`, or `EV3`) and tuneable parameters from a flash configuration file (LittleFS/NVS) at startup, allowing field adjustments without recompiling (`HR-04`, `NFR-07`). All active tasks register with the ESP32 Task Watchdog Timer (TWDT) so that any firmware hang triggers an automatic reset and restores relaying within 30 s (`NFR-12`).&nbsp;
 
### 5.2 Radio Settings and Regulation
 
Table 7 lists the radio settings.
 
*Table 7 – LoRa radio parameters*
 
| Parameter | Value | Reason |
| :---- | :---: | :---- |
| Frequency | 869.525 MHz | EU868 band, 869.40–869.65 MHz sub-band (BTK limit: ≤ 500 mW e.r.p., ≤ 10% duty cycle \= 360 s/h) |
| Spreading factor | SF11 | Balances NLOS range (demodulation floor −17.5 dB) against airtime; configurable lower if range permits |
| Bandwidth | 250 kHz | Halves symbol time to 8.192 ms compared to 125 kHz, keeping Low Data Rate Optimization off |
| Coding rate | 4/5 | Low forward-error-correction overhead with standard LoRa robustness |
| Preamble / CRC | 8 symbols / On | Standard explicit header with hardware PHY CRC enabled |
| TX power | 22 dBm | Maximum E22-900M22S output (≈ 158 mW); with a typical 2–3 dBi whip antenna and pigtail loss, e.r.p. remains ≤ 25 dBm (below the 27 dBm / 500 mW BTK limit) |
| Sync word | `0x42` (private) | Non-default private sync word to ignore public LoRaWAN (`0x34`) and default (`0x12`) networks |
 
According to the time-on-air calculation \[22\], a 64-byte chat packet takes about 0.74 s per hop, and the background traffic of RV2 uses about 234 s per hour (6.5%) of the 360 s allowance.
 
Under the same calculation, a maximum-size 200-byte chat packet (211 bytes on air) requires 1.76 s, a 24-byte compact `TELEMETRY` frame (35 bytes total) requires 0.45 s, and `BEACON` or `ACK` frames require 0.29 s each. Because RV2 transmits its own beacons (every 10 s) and telemetry (every 25 s) while also forwarding EV1 telemetry, chat frames, and ACKs, it is the duty-cycle bottleneck. Setting `TELEMETRY_INTERVAL` to 25 s keeps RV2's calculated background load at 6.5% (104 s beacons + 65.2 s own telemetry + 65.2 s forwarded telemetry), leaving about 126 s/h (3.5%) for user traffic—enough for roughly 122 acknowledged 64-byte messages per hour within the BTK 10% limit (`C-02`). At runtime, each vehicle tracks transmitted airtime in a one-hour sliding window and defers non-critical transmissions as usage approaches 360 s/h (`FR-23`).&nbsp;
 
### 5.3 Relay Protocol
 
Table 8 lists the message types of the relay protocol.
 
*Table 8 – Message types*
 
| Type | Code | Sent By | Purpose |
| :---- | :---: | :---- | :---- |
| `DATA` (SRS: `chat`) | `0x1` | EV1, EV3 | End-to-end UTF-8 chat message (up to 200 bytes) addressed to the opposite end vehicle (`TTL = 1`, forwarded once by RV2). Triggers an end-to-end `ACK`; retransmitted up to `MAX_RETRY` times after `ACK_TIMEOUT` (`FR-35`, `FR-36`). |
| `ACK` | `0x2` | EV1, EV3 (for `DATA`); EV1, RV2 (for `COMMAND`) | End-to-end delivery confirmation (`TTL = 1`). Carries a 2-byte payload containing the acknowledged `Message ID` (plus status flag for commands) so the sender marks the chat message delivered or logs command confirmation (`FR-14`, `FR-22`, `FR-36`). |
| `BEACON` | `0x3` | All (EV1, RV2, EV3) | Periodic broadcast (`Destination ID = 0xFF`, `TTL = 0`, not forwarded) with a 4-byte payload (chain role, operating state, battery flag, sequence) so neighbours update RSSI/SNR moving averages (`FR-01`, `FR-02`, `FR-34`). |
| `TELEMETRY` | `0x4` | EV1, RV2 | Periodic 24-byte compact binary status packet addressed to EV3 (`TTL = 1`) carrying GPS lat/lon/fix, battery voltage, operating state, uptime and per-link RSSI/SNR/state; EV3 decodes and publishes it to MQTT (`FR-05`, `FR-37`). |
| `COMMAND` (SRS: `control`) | `0x5` | EV3 | Operator override (`stop`, `resume`, `goto` with optional lat/lon) received over MQTT and forwarded via LoRa (`TTL = 1`) to EV1 or RV2; the target executes it and replies with an `ACK` (`FR-06`, `FR-14`, `FR-37`). |
 
&nbsp;
 
All LoRa traffic uses a compact binary frame with 11 bytes of fixed overhead—a 7-byte header and a 4-byte integrity tag—followed by 0 to 200 bytes of encrypted payload, staying well below the 255-byte SX1262 FIFO limit \[23\]. The byte-level field layout is specified in Section 5.2 of the System Architecture document. The header carries the protocol version and message type (1 byte), `Source ID` (1 byte), `Destination ID` (1 byte), a per-source monotonic 16-bit `Message ID` (2 bytes), packed `hopCount` and `TTL` nibbles (1 byte), and payload length (1 byte). To prevent sequence numbers from restarting at zero after a watchdog reset (`NFR-12`), a boot-epoch offset is persisted in NVS. Payload confidentiality is provided by **AES-128-CTR** using a pre-shared network key and a 128-bit nonce derived from `Source ID`, `Message ID`, and `Version + Type`, which avoids block-padding overhead. Frame authenticity is verified with a 32-bit **AES-CMAC** Message Integrity Code (MIC) computed over the ciphertext and all immutable header fields. Intentionally excluding the mutable `hopCount / TTL` byte from the MIC allows RV2 to authenticate an incoming packet, decrement `TTL`, increment `hopCount`, and rebroadcast without decrypting or re-encrypting the payload, keeping forwarding overhead well below the 100 ms target (`NFR-15`). Before accepting or forwarding any frame, a node validates the protocol version, length, and MIC, discarding invalid packets immediately (`FR-35`). Each vehicle keeps a 32-entry ring buffer of recently seen `(Source ID, Message ID)` pairs to drop duplicates (`FR-21`). Packets addressed to another node are forwarded only when `TTL > 0`; `BEACON` frames are transmitted with `TTL = 0` so they remain strictly single-hop (`FR-34`). For `DATA` and `COMMAND` packets, the destination returns an end-to-end `ACK` carrying the original `Message ID`. If no `ACK` arrives within 5 s (`ACK_TIMEOUT`), the sender retransmits up to 2 times (`MAX_RETRY`) before reporting delivery failure (`FR-36`).&nbsp;
 
---
 
## 6\. Relay Positioning Algorithm
 
### 6.1 Link Quality Decision
 
Table 9 gives the thresholds at SF11. They use the average of the last three beacons.&nbsp;
 
*Table 9 – Link thresholds*
 
| Link state | Rule | Value |
| :---- | :---- | :---: |
| WEAK | SNR floor \+ margin \= −17.5 \+ 5.0 | below −12.5 dB |
| GOOD | WEAK threshold \+ hysteresis \= −12.5 \+ 2.0 | above −10.5 dB |
| LOST | No beacon within `BEACON_TIMEOUT` (three beacon intervals) | 30 s |
 
The trigger is SNR, not RSSI. The lowest SNR that LoRa can decode depends only on the spreading factor and is about −17.5 dB at SF11. The gap between the measured SNR and this floor therefore shows directly how close a link is to failing. RSSI does not show this, because the same value can be good at a quiet site and too weak at a noisy one. An SNR rule also stays valid if the spreading factor is changed later, since only the floor moves. RSSI is still logged and shown on the panel.
 
The 5 dB margin lets RV2 react before the link is lost. Averaging three beacons prevents a single bad packet from moving the vehicle. The cost is a slower reaction: with one beacon every 10 s, the average needs about 30 s to reflect a change completely.
 
Hysteresis means that the two limits are different. A link becomes WEAK below −12.5 dB, but it becomes GOOD again only above −10.5 dB. Between these values it keeps its previous state. With a single limit, an SNR that varies around that limit would make the vehicle start and stop repeatedly.
 
LOST is based on time instead of SNR, because a lost link gives no new measurements. A neighbour that has not been heard since start-up is not treated as LOST, so RV2 stays still during deployment (FR-25).
 
&nbsp;
 
### 6.2 State Machine
 
Figure 5 shows the state machine, and Table 10 explains each state.
 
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
 
&nbsp;
 
*Figure 5 – Relay positioning state machine*
 
*Table 10 – States of the positioning controller*
 
| State | Behaviour | Exit Condition |
| :---- | :---- | :---- |
| HOLD | Motors off. Keeps measuring both links with the moving average and stores the last good point while both links are GOOD. | A link becomes WEAK or LOST → SEARCH (not within `SEARCH_COOLDOWN` after a RETURN). Battery below `BATT_LOW` or operator stop → SAFE\_STOP. |
| SEARCH | Drives one `STEP_LENGTH` (2 m) toward the weaker neighbour, or toward the lost neighbour if a link is LOST, stops and waits for a fresh beacon from each neighbour (≤ `BEACON_INTERVAL`), then re-evaluates. Samples taken at the previous position are discarded. | Both links GOOD over a full `LINK_AVG_WINDOW` at the current position → HOLD. Cumulative distance reaches `MAX_SEARCH_DIST` (12 m, 6 steps) or the opposite link drops to WEAK → RETURN. |
| RETURN | Drives back to the last good point (arrival radius 5 m). If the search was started by a LOST link, sends a `recovery_failed` alert (FR-12). | Arrives at the last good point → HOLD. No last good point stored → HOLD and report. |
| SAFE\_STOP | Motors stop within 1 s (NFR-08); below `BATT_CRITICAL` the motor driver is disabled (FR-29). The vehicle keeps relaying, beaconing and sending telemetry. Entered from any state. | Operator resume → HOLD. After a battery stop, resume is accepted only if the pack voltage is back above `BATT_LOW`. |
 
**Worked example.** The SNR values below are illustrative, not measured. RV2 is in HOLD, both links are GOOD, and its position is stored as the last good point. A truck then parks between EV1 and RV2.
 
1. The average SNR of the EV1–RV2 link falls from −6 dB to −14 dB. This is below −12.5 dB, so the link becomes WEAK and RV2 enters SEARCH.  
2. RV2 drives 2 m toward EV1, which takes about 7 s at 0.3 m/s. It stops, discards the old samples and waits up to 10 s for a new beacon from each neighbour.  
3. The new value is −11.8 dB. This is between the two limits, so the link stays WEAK and RV2 takes another step.  
4. After the second step the value is −9.5 dB. RV2 stays there until three beacons confirm that both links are GOOD. It then returns to HOLD and stores the new position as the last good point.
 
If the link does not recover, RV2 stops searching after six steps (12 m). It also stops earlier if the RV2–EV3 link becomes WEAK, because repairing one link must not break the other. In both cases it enters RETURN and drives back to the last good point. A cool-down of 60 s then prevents it from repeating the same search immediately. RV2 forwards packets in every state, so messages can still pass while it moves.
 
**Only RV2 searches.** EV1 and EV3 must stay near their Wi-Fi users, so they move only when the operator sends a `goto` command, and at most 20 m from their deployment position. SRS v2 also allows an end vehicle to take steps by itself within this limit (FR-03, FR-11), but the design leaves this out so that only one vehicle searches at a time. Each beacon also carries the state of its sender. While an end vehicle reports that it is moving, RV2 does not start a new search. After the end vehicle stops, RV2 waits for three new beacons before it decides. The vehicles therefore never chase each other. An operator command always has priority over the state machine.
 
### 6.3 Alternatives and Limitations
 
**Alternatives.** Particle swarm optimisation (PSO), gradient search and signal maps can find a better position in theory, but they need measurements at many points. For a ground vehicle, every point costs driving time, battery energy and a wait for new beacons, while NFR-02 allows only 120 s for recovery. The SNR also varies by several dB between packets at the same place, so a calculated optimum may not be better than any position where both links are GOOD. With three vehicles in a line, the direction of the next step is already known. We therefore chose a threshold rule that is simple to test state by state. It finds an acceptable position, not the best one.
 
**GPS error.** The GPS error of about 5 m is larger than one 2 m step, so GPS cannot confirm that a step was completed. RV2 uses GPS only for the direction of the neighbour and for RETURN, and measures the step by driving time. Wheel slip will make some steps shorter or longer. The arrival radius of RETURN is 5 m, so RV2 may stop several metres from the stored point. Without a GPS fix, RV2 stays in HOLD and reports it. FR-26 asks for repositioning without GPS where feasible; in this design it is not feasible, because RV2 cannot calculate the direction of a step.
 
**Limited reach.** RV2 drives along the line toward its neighbour. This can take it out of a local weak spot, but not around a large building. Over long links, a 12 m move also changes the path loss very little: about 0.4 dB at 400 m with a path loss exponent of 3.25.
 
---
 
## 7\. User Interface and Monitoring
 
### 7.1 Web Chat Page
 
Figure 6 shows the planned layout of the chat page. EV1 and EV3 each create a password-protected Wi-Fi network and store the page in the flash memory of the ESP32. When a user joins the network, a captive portal directs the device to the page. No application or internet connection is needed. The page is required to work in Chrome on Android and Safari on iOS.
 
```
+--------------------------------------+
|  LoRa Relay Chat          EV1        |
+--------------------------------------+
|  Team:  Where are you now?           |
|                                      |
|      Me:  Near the north building    |
|                          delivered   |
|                                      |
|      Me:  We need water              |
|                          sending     |
+--------------------------------------+
|  [ Type a message...      ] [ Send ] |
+--------------------------------------+
```
 
&nbsp;
 
*Figure 6 – Web chat page (design mock-up)*
 
The user types a message of up to 200 bytes and sends it. The end vehicle gives the message an ID and transmits it over LoRa. The page first shows the message as "sending". It changes to "delivered" when the end-to-end acknowledgement arrives, or to "not delivered" after the last retry fails. The user therefore knows whether the message reached the other side.
 
Each page is designed to serve at least four devices at the same time. All devices connected to the same vehicle see one shared conversation, which includes at least the last 50 messages since power-on. The page is currently at the design stage and has not been tested on the ESP32.
 
### 7.2 Telemetry and Monitoring Panel
 
Telemetry lets the operator see the state of the chain. EV1 and RV2 each send a 24-byte telemetry packet over LoRa every 25 s. It contains the position, battery voltage, operating state, uptime and link metrics of the vehicle. EV3 decodes these packets and publishes them, together with its own data, to the Mosquitto \[24\] MQTT \[25\] broker on the operator laptop. A Node-RED \[26\] dashboard on the same laptop reads the topics and updates the panel. The path is therefore vehicle → LoRa → EV3 → MQTT → Node-RED.
 
The two intervals have different purposes. The LoRa interval of 25 s keeps RV2 within its duty-cycle limit. The panel must be updated at least every 30 s (NFR-06).
 
Table 11 lists the MQTT topics that EV3 and the operator laptop exchange, and Figure 7 shows the planned layout of the panel.
 
*Table 11 – MQTT topics*
 
&nbsp;
 
| Topic | Direction | Payload (JSON) | Rate |
| :---- | :---: | :---- | :---: |
| `lora/<id>/status` | EV3 → broker | `{"mode":"autonomous","state":"HOLD","batt":7.6,"uptime":1234}` | 30 s |
| `lora/<id>/link` | EV3 → broker | `{"links":[{"peer":"rv2","rssi":-98,"snr":4.5,"state":"GOOD"}]}` | 30 s |
| `lora/<id>/gps` | EV3 → broker | `{"lat":39.00000,"lon":32.00000,"fix":true}` | 30 s |
| `lora/<id>/alert` | EV3 → broker | `{"alert":"recovery_failed"}` | On event |
| `lora/chat` | EV3 → broker | `{"ts":"2026-12-12T13:14:00Z","from":"ev1","msgId":42,"text":"...","status":"delivered"}` | On event |
| `lora/ev3/online` | EV3 → broker (retained, Last Will) | `true` / `false` | On connect / disconnect |
| `lora/<id>/cmd` | Broker → EV3 | `{"cmd":"stop"}`, `{"cmd":"resume"}` or `{"cmd":"goto","lat":39.00000,"lon":32.00000}` | On event |
| `lora/<id>/ack` | EV3 → broker | `{"cmd":"stop","ok":true}` | On event |
 
&nbsp;
 
&nbsp;
 
```
+------------------+------------------+------------------+
|     EV1 card     |     RV2 card     |     EV3 card     |
+------------------+------------------+------------------+
|  Link view: EV1 <- RSSI/SNR -> RV2 <- RSSI/SNR -> EV3  |
+----------------------------+---------------------------+
|       Position plot        |          Chat log         |
+----------------------------+---------------------------+
|  Alerts and controls: Stop / Resume / Go to (vehicle)  |
+--------------------------------------------------------+
```
 
&nbsp;
 
&nbsp;
 
*Figure 7 – Monitoring panel (design mock-up)*
 
Each vehicle has a card with its mode, state, battery voltage and last contact time. The link view shows the RSSI and SNR of both links in green (GOOD), yellow (WEAK) or red (LOST). The operator can stop or resume each vehicle, or send it to a position with a `goto` command. If no acknowledgement arrives, the panel shows "command not delivered".
 
EV3 is marked offline when the broker receives its Last Will message. EV1 and RV2 are marked as not reporting after 75 s without telemetry, which equals three intervals. The panel needs no internet connection. It is at the design stage and has not been tested with the vehicles.
 
### 7.3 Logging
 
The design defines three logs, all in CSV format.
 
* **Vehicle log (ESP32 flash):** stores packet IDs, RSSI, SNR, position, battery voltage and events such as a lost or recovered link. End vehicles also record send and receive times. This log is needed for PDR, latency, recovery time and λ₂.  
* **Telemetry log (laptop):** stores the state, battery voltage, link metrics and position of each vehicle. It is needed for range and battery runtime.  
* **Chat and command log (laptop):** stores messages, operator commands and their delivery status. It is needed to check the override function.
 
Vehicle logs use GPS time, or uptime when there is no GPS fix. When the reserved flash space is full, the oldest entries are overwritten. If the laptop is disconnected, the vehicles continue to log locally (FR-18).
 
---
 
## 8\. Implementation Status
 
### 8.1 Hardware Status
 
The hardware is not complete on the submission date. The team has obtained LoRa modules, chassis parts and some of the battery cells. The remaining parts are on a request list prepared for the department. The final quantities will be confirmed when all parts are received. No vehicle has been assembled yet, so assembly and hardware tests move to CENG 408\. The CENG 407 demonstration will use an animation and a presentation.&nbsp;
 
Table 12 shows the state of the hardware on the submission date.
 
*Table 12 – Hardware status*
 
| Item | Needed | Available | Status |
| :---- | :---: | :---: | :---- |
| E22-900M22S LoRa modules | 3 | Yes&nbsp; | Purchased by the team; some Seeed SX1262 kits were also delivered (Section 2.5)&nbsp; |
| ESP32-WROOM-32 boards | 3 | No&nbsp; | On the department request list&nbsp; |
| 18650 cells (INR18650-32HE) | 12 | Partly&nbsp; | Some bought by the team; the rest are on the department request list&nbsp; |
| Chassis and mechanical parts | 3 | Yes&nbsp; | Purchased by the team&nbsp; |
| GPS, motor drivers, motors, antennas | 3 / 3 / 6 / 3 | No&nbsp; | On the department request list&nbsp; |
| Power parts (BMS, buck, boost, charger) | 3 each | No&nbsp; | On the department request list&nbsp; |
| Assembled vehicles | 3 | 0&nbsp; | Not started&nbsp; |
 
&nbsp;
 
### 8.2 Firmware Status
 
Table 13 shows the state of each firmware module.
 
*Table 13 – Firmware module status*
 
| Module | Layer | Responsibility | State |
| :---- | :---- | :---- | :---- |
| Radio driver | Driver | Configure SX1262 (RadioLib, 1.8 V TCXO, RF switch), handle DIO1 IRQs, send/receive frames, read RSSI/SNR | Not started |
| Vehicle I/O & Wi-Fi drivers | Driver | Parse GPS (UART2), drive motors (4× LEDC PWM), read battery ADC1 (GPIO 34), run Wi-Fi AP/DNS/HTTP (EV1, EV3) | Not started |
| Relay protocol | Service | Header parsing, AES-128-CTR / CMAC, forwarding, deduplication, end-to-end ACKs, retries, beacons, duty-cycle tracking | Not started |
| Link monitor | Service | Moving-average RSSI/SNR per neighbour, beacon timeout detection, link state (GOOD / WEAK / LOST) | Not started |
| Navigation | Service | Waypoint bearing/distance, fixed-length steps (time or optional IMU/encoder), 20 m end-vehicle radius limit | Not started |
| Config and logging | Service | Load/save flash parameters (LittleFS/NVS, boot counter) without recompiling; write ring-buffered local CSV log | Not started |
| Positioning controller | Application | Run state machine (HOLD, SEARCH, RETURN, SAFE\_STOP), handle operator overrides, obstacles and battery limits | Not started |
| Web chat server | Application | Serve browser chat UI on EV1/EV3 (≥ 4 clients, last 50 messages) and track delivery status | Not started |
| Telemetry / gateway | Application | EV1, RV2: build a TELEMETRY packet every `TELEMETRY_INTERVAL`. EV3: decode received telemetry, publish all vehicles' status and chat to MQTT, receive operator commands and forward them as COMMAND packets | Not started |
 
&nbsp;
 
As of 25 December 2026, the firmware architecture, module interfaces, FreeRTOS task split, and custom relay protocol specification have been finalised in the System Architecture document, while embedded firmware coding has not yet been merged into the project repository pending hardware assembly and bench setup. The repository is hosted at:
 
https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Adaptive-Autonomous-Multi-Robot-LoRa-Relay-Network-for-Remote-Communication
 
---
 
## 9\. Testing and Results
 
### 9.1 Test Plan and Status
 
Each requirement is linked to at least one test in the System Architecture document. Table 14 gives the status of the tests on the submission date.
 
*Table 14 – Test status*
 
| Test ID | Name | Pass Criterion | Status on 25 Dec |
| :---: | :---- | :---- | :---- |
| T-01 | Web chat send | Captive portal opens the chat page; message appears on EV3 page; sender sees sending, then delivered | Not started&nbsp; |
| T-02 | Two-hop relay | PDR ≥ 90 %; no message shown twice; packets with hop limit 0 not forwarded | Not started&nbsp; |
| T-03 | Link measurement and loss detection | Sender ID, RSSI and SNR recorded; averages kept; link classed degraded below the margin and lost after the beacon timeout; beacons not forwarded | Not started&nbsp; |
| T-04 | Repositioning | RV2 steps toward the weaker link and re-measures; holds when links are good; returns to the best position if margins worsen | Not started&nbsp; |
| T-05 | Telemetry and panel | Positions, battery, link metrics and modes of all vehicles shown and stored, updated at least every 30 s; user can stop and resume after ≤ 10 min briefing | Not started&nbsp; |
| T-06 | Latency | ≥ 90 % of delivered messages arrive within 10 s | Not started&nbsp; |
| T-07 | Battery runtime | ≥ 60 min mixed operation and a further ≥ 30 min relaying | Not started&nbsp; |
| T-08 | Base station loss | Telemetry stored locally and movement unaffected; EV1 not reporting after three intervals; EV3 offline by Last Will | Not started&nbsp; |
| T-09 | Operator override and safety | Motors stop within 1 s of receiving Stop; acknowledged and logged; relaying continues; Resume restarts from current position; failure shown when no ACK; main switch cuts power; speed ≤ 0.5 m/s | Not started&nbsp; |
| T-10 | End vehicle movement limit | Target beyond the limit rejected; no movement without a GPS fix; vehicle never ends more than 20 m from its deployment position | Not started&nbsp; |
| T-11 | Web chat access | 4 devices share one conversation with the last 50 messages; no app needed; first message sent within 2 min; AP usable at 20 m | Not started&nbsp; |
| T-12 | Security and packet validation | Payload unreadable without the key; bad packets discarded; non-default key and WPA2 in use | Not started&nbsp; |
| T-13 | Duty cycle and transmit power | Each vehicle ≤ 360 s per hour and ≤ 500 mW e.r.p.; sending deferred when the allowance is used up | Not started&nbsp; |
| T-14 | Controller and radio hardware | SX1262 module on SPI with TCXO; antenna, pigtail, mounting, decoupling and wiring as specified; one ESP32 runs all functions | Not started&nbsp; |
| T-15 | Power subsystem | 2S2P pack, BMS and charger as specified; 5.0 V rail; motor rail 10.0 V, never above 10.8 V; battery reading within 0.1 V at least every 10 s | Not started&nbsp; |
| T-16 | Drive and motor driver | Speed ≥ 0.15 m/s; independent PWM control; driver within rated voltage with protections | Not started&nbsp; |
| T-17 | GPS and operation without fix | Updates ≥ 1 Hz, about 5 m accuracy; without a fix, relaying continues and position is marked unavailable | Not started&nbsp; |
| T-18 | Packet processing delay | Forwarding delay beyond time on air ≤ 100 ms | Not started&nbsp; |
| T-19 | Optional sensors | Heading error ≤ 5°; encoders measure step length; battery current logged | Not started&nbsp; |
| T-20 | Link loss recovery | Restored within 120 s and recovery time logged; otherwise returns to last good position and reports failure; search respects all limits | Not started&nbsp; |
| T-21 | Acknowledgement and retries | End-to-end ACK marks delivered; retries after timeout; marked not delivered after the last retry | Not started&nbsp; |
| T-22 | Start-up | Role and neighbours loaded; vehicle stays still; missing neighbour or initialisation failure reported | Not started&nbsp; |
| T-23 | Low battery | Checked every 10 s; below low threshold: stops moving, reports, keeps relaying; below critical: motor power off | Not started&nbsp; |
| T-24 | Obstacle handling | Detected at ≥ 0.5 m; stops within 1 s, tries a sideways offset, holds if still blocked | Not started&nbsp; |
| T-25 | Experiment logs | Packet IDs, timestamps, link values, connectivity events and positions allow PDR, latency, range, recovery time and λ₂ to be computed | Not started&nbsp; |
| T-26 | Connectivity and range | λ₂ \> 0 for ≥ 90 % of each run; relayed distance ≥ 2 × direct range | Not started&nbsp; |
| T-27 | Watchdog recovery | Restarts and resumes relaying (and chat page) within 30 s | Not started&nbsp; |
| T-28 | Code structure | Separate modules with documented interfaces; parameters configurable without recompiling | Not started&nbsp; |
 
&nbsp;
 
### 9.2 Simulation Study
 
**Purpose:** The early simulator in the repository was used to check whether moving LoRa relays can carry messages that a direct link cannot. It was run for one simulated hour with 100 different seeds in each mode:
 
`python3 simulation/lora_relay_sim.py --headless 3600 --mode chain --seed 1`
 
**Model and assumptions:** The simulator is based on the earlier design. It models two moving clients, three moving relays and Bluetooth links to the phones, while the current design has one relay and Wi-Fi. Signal loss follows a log-distance model with shadowing, fading and four obstacles. One message is sent every second. Acknowledgements, retries, airtime and packet collisions are not modelled, and the radio parameters are not calibrated with field data. In chain mode, messages always pass through all three relays. In best-path mode, they take the best available route.
 
*Table 15 – Early simulation results (mean of 100 runs; PDR with relays is given with its 95% confidence interval; an outage is a period without a usable route)*
 
| Scenario | Runs (seeds) | PDR with relays | PDR without relays | Longest outage |
| :---- | :---: | :---: | :---: | :---: |
| Fixed chain order | 100 (1–100) | 46.2 ± 5.2% | 3.7% | 168 s |
| Best path | 100 (1–100) | 55.8 ± 4.9% | 3.7% | 195 s |
 
What Table 15 shows: Relays carry about half of the messages in a scenario where the direct link delivers almost none. The mean outage in chain mode covers the 98 runs in which an outage started and ended.
 
**What it cannot show:** The delivery ratio is below the 90% target of NFR-01, but it cannot be compared with that target, because the model has more hops than our design and no retries. The study also does not compare a fixed relay with a moving relay. A new simulator for the EV1–RV2–EV3 chain is planned for this comparison.
 
### 9.3 Bench Test Results
 
No bench test had been completed by the submission date. The planned tests are listed in Table 14\.
 
---
 
## 10\. Project Management
 
### 10.1 Work Packages and Schedule
 
The project is divided into seven work packages.&nbsp;
 
Table 16 compares the plan with the actual state.
 
*Table 16 – Planned and actual progress*
 
| Work package | Planned end | Actual state on 25 December | Reason for difference |
| :---- | :---: | :---- | :---- |
| WP1 Project Management | 28 Dec 2026 | In progress | – |
| WP2 Research and Literature Review | 17 Nov 2026 | Completed | – |
| WP3 Requirements Analysis | 29 Nov 2026 | Completed | – |
| WP4 System Design | 13 Dec 2026 | Completed | – |
| WP5 Implementation | 24 Dec 2026 | Not completed; no vehicle assembled and no firmware in the repository&nbsp; | Radio hardware changed at the end of November; parts still missing&nbsp; |
| WP6 Integration and Testing | 27 Dec 2026 | Not started&nbsp; | Depends on WP5&nbsp; |
| WP7 Documentation and Presentation | 28 Dec 2026 | In progress | – |
 
The research, requirements and design work packages were completed, and their documents were submitted. The delay is in the implementation. The Project Plan showed hardware assembly on 14–18 December, but the parts were not complete and assembly did not start. Bench and field tests depend on assembly, so they could not start either.
 
The remaining work moves to CENG 408\. The new target for obtaining the missing parts and assembling the vehicles is February 2027\. Firmware development follows in February and March, and the tests are planned for April (Section 11.2). The critical path has not changed: hardware assembly, bench and integration tests, field tests, and then the final demonstration. Assembly is therefore the first task of the new term.
 
For CENG 407, WP7 continues until the demonstration on 28 December.
 
### 10.2 Team Contributions
 
Table 17 lists the responsibility and the work of each member.
 
*Table 17 – Team contributions*
 
| Member | Responsibility | Contribution this semester |
| :---- | :---- | :---- |
| Osman Eren ŞAHİN | Project coordination, wiki, document integration | Coordinated the team and the wiki, prepared the Project Plan, wrote the introduction and overview sections of the SRS and the System Architecture, and merged this report. |
| Mehmet Çağrı BARAN | Hardware design and assembly, power subsystem | Led the literature survey and worked on the hardware selection and Project Plan. |
| Emre Can AYDIN | Embedded firmware, LoRa relay protocol | Worked on the architecture design, firmware structure and relay protocol. |
| Berkin TAŞ | Relay positioning algorithm, navigation and motor control | Worked on the architecture design and the relay positioning algorithm. |
| Furkan MUTLU | Telemetry, MQTT gateway and monitoring panel | Led the requirements gathering, worked on telemetry and monitoring, and prepared the early simulator. |
 
 
### 10.3 Budget
 
The planned hardware cost for three vehicles is 9,177.26 TL including VAT, against a budget of about 10,000 TL. This total comes from the list prices in the Order List and excludes shipping, chassis, capacitors, resistors and adapter boards. The team plans to share the cost with the department. The team bought the LoRa modules, the chassis parts and some of the battery cells, and the remaining parts are on the request list for the department. The final cost is not known yet, because the purchases are not complete and prices may change.
 
### 10.4 Risks
 
The delivery risk in the Project Plan did occur. The first radio kit was out of stock, so the design was changed at the end of November. The new LoRa modules have been purchased, and some of the original kits also arrived in December. However, the vehicles were not assembled between 14 and 18 December as planned. Bench and field tests could therefore not start, and this work moves to CENG 408\. One risk was added: repositioning may help less than expected, because the early simulation does not measure its effect. Table 18 lists the risks that remain open.&nbsp;
 
*Table 18 – Open risks for CENG 408*
 
| Risk | Current state | Action |
| :---- | :---- | :---- |
| Component delivery delay | Occurred; LoRa modules purchased, some original kits delivered in December, vehicles not assembled&nbsp; | Check the parts against the Order List, order missing parts before the spring term and use an alternative supplier if needed&nbsp; |
| Implementation and integration take longer than planned&nbsp; | Occurred; no firmware in the repository and no bench test yet&nbsp; | Build the two-hop chat relay first, then telemetry, then repositioning&nbsp; |
| E22-900M22S soldering (1.27 mm pads) | Open; no module has been tested on a vehicle or breadboard&nbsp; | Use an adapter board; keep a spare module |
| GPS accuracy (about 5 m) too low for 2 m steps | Open | Use time-based moves; add a heading sensor or wheel encoders |
| Shorter range than expected | Open | Raise the antenna; adjust radio settings within the duty-cycle limit |
| Repositioning improves delivery less than expected&nbsp; | New; effect not measured yet (Section 9.2)&nbsp; | Measure SNR at several positions in the field, then tune the thresholds and the RETURN rule&nbsp; |
 
---
 
## 11\. Conclusion and Future Work
 
### 11.1 Conclusion
 
This project addresses text communication between two groups that have no shared network. The proposed solution is a chain of three ground vehicles in which the middle vehicle measures its LoRa links and changes its position when one of them weakens.
 
During CENG 407, the team reviewed the related work, defined 71 requirements and designed the hardware, firmware, relay protocol, positioning algorithm and monitoring interface. The main design change was replacing Meshtastic with a custom relay protocol. This allows one ESP32 to run the radio, the motors and the web chat page, and gives the team control over link measurement and airtime.
 
The calculations indicate that the design can stay within the 10% duty-cycle limit. This result is based on time-on-air calculations and has not been confirmed by field measurements. The LoRa modules have been purchased, but the vehicles have not been assembled and the firmware has not been tested on the hardware. The design has therefore not been verified by measurements yet. An early simulation showed that relays can carry messages where a direct link delivers almost none, but it models the previous design (Section 9.2).
 
The main open question is whether a moving relay keeps the chain connected better than a fixed one under real conditions. This question will be answered in CENG 408 through outdoor tests against the targets in Table 1\.
 
### 11.2 Plan for CENG 408
 
The months below are targets. They will be checked against the CENG 408 calendar when it is published.
 
1. **February 2027 – Hardware:** Obtain the missing parts, decide whether the delivered Seeed kits or the E22 modules will be used, and assemble the three vehicles. Check the power rails, motor current, GPS and radio on the bench (T-14 to T-17).  
2. **February–March 2027 – Firmware:** Implement the two-hop chat relay first, then telemetry and the monitoring panel, and finally navigation and the positioning state machine.  
3. **April 2027 – Tests:** Complete the bench and integration tests. Then test outdoors in dry weather against the targets in Table 1, at a site agreed with the advisor.  
4. **May 2027 – Evaluation:** Compare a fixed relay with a moving relay at the same site by delivery ratio, recovery time and energy use. Compare returning to the last good point with returning to the best observed point (FR-08), and use the logged SNR values to calibrate the simulator.
 
The final demonstration follows at the end of the spring term.
 
---
 
## References
 
\[1\] A. W.-L. Wong, S. L. Goh, M. K. Hasan, and S. Fattah, "Multi-Hop and Mesh for LoRa Networks: Recent Advancements, Issues, and Recommended Applications," ACM Computing Surveys, vol. 56, no. 6, Art. no. 136, pp. 1–43, 2024\. doi: 10.1145/3638241
 
\[2\] Bilgi Teknolojileri ve İletişim Kurumu (BTK), "Frekans Tahsisinden Muaf Telsiz Cihaz ve Sistemleri — Teknik Ölçütler (Kısa Mesafe Erişimli Telsiz Cihazları)." \[Online\]. Available: [https://www.btk.gov.tr/uploads/pages/sinif1-teknik-olcut.pdf](https://www.btk.gov.tr/uploads/pages/sinif1-teknik-olcut.pdf)
 
\[3\] J. A. Azevedo and F. Mendonça, "A Critical Review of the Propagation Models Employed in LoRa Systems," *Sensors*, vol. 24, no. 12, Art. no. 3877, 2024\. doi: 10.3390/s24123877
 
\[4\] M. Rademacher, H. Linka, T. Horstmann, and M. Henze, "Path Loss in Urban LoRa Networks: A Large-Scale Measurement Study," in *Proc. IEEE 94th Vehicular Technology Conf. (VTC2021-Fall)*, 2021\. doi: 10.1109/VTC2021-Fall52928.2021.9625531 (preprint: arXiv:2109.07768)
 
\[5\] T. G. Durand and M. J. Booysen, "Performance Evaluation of a Mesh-Topology LoRa Network," *Sensors*, vol. 25, no. 5, Art. no. 1602, 2025\. doi: 10.3390/s25051602
 
\[6\] G. A. Hernandez Ortiz, E. S. Quiroz Puentes, and J. de J. Rugeles, "Resilience Analysis in Off-Grid LoRa Mesh Networks: Evaluation of Meshtastic Profiles in Long-Range Propagation Scenarios," arXiv:2605.17063, 2026\. \[Online\]. Available: [https://arxiv.org/abs/2605.17063](https://arxiv.org/abs/2605.17063)
 
\[7\] R. Garzon Andosilla and J. Rugeles, "A Meshtastic-based LoRa Mesh System for Smart Campus Applications: From Solar-Powered Sensing to Containerized Data Management," arXiv:2605.20379, 2026\. \[Online\]. Available: [https://arxiv.org/abs/2605.20379](https://arxiv.org/abs/2605.20379)
 
\[8\] Y. Wang, L. Pan, Y. Qu, T. Wang, and N. Ayanian, "Connectivity Maintenance and Recovery for Multi-Robot Motion Planning" (v1 titled "Distributed Connectivity Maintenance and Recovery for Quadrotor Motion Planning"), arXiv:2510.03504, 2025\. \[Online\]. Available: [https://arxiv.org/abs/2510.03504](https://arxiv.org/abs/2510.03504)
 
\[9\] J. Kim, P. Ladosz, and H. Oh, "Optimal communication relay positioning in mobile multi-node networks," *Robotics and Autonomous Systems*, vol. 129, Art. no. 103517, 2020\. doi: 10.1016/j.robot.2020.103517
 
\[10\] Meshtastic Project, "Meshtastic Documentation." \[Online\]. Available: [https://meshtastic.org/docs/](https://meshtastic.org/docs/) (accessed Nov. 16, 2026).
 
\[11\] M. Fiedler, "Algebraic connectivity of graphs," *Czechoslovak Mathematical Journal*, vol. 23, no. 98, pp. 298–305, 1973\.
 
\[12\] M. M. Zavlanos, M. B. Egerstedt, and G. J. Pappas, "Graph-Theoretic Connectivity Control of Mobile Robot Networks," *Proceedings of the IEEE*, vol. 99, no. 9, pp. 1525–1540, Sep. 2011\. doi: 10.1109/JPROC.2011.2157884
 
\[13\] P. Ghosh, A. Gasparri, J. Jin, and B. Krishnamachari, "Robotic Wireless Sensor Networks," in *Mission-Oriented Sensor Networks and Systems: Art and Science, Vol. 2: Advances*, H. M. Ammari, Ed. Cham, Switzerland: Springer, 2019, pp. 545–595. doi: 10.1007/978-3-319-92384-0\_16 (preprint: arXiv:1705.05415)
 
\[14\] V. K. Mehta and F. Arrichiello, "Connectivity maintenance by robotic Mobile Ad-hoc NETwork," arXiv:1312.2526, 2013\. \[Online\]. Available: [https://arxiv.org/abs/1312.2526](https://arxiv.org/abs/1312.2526)
 
\[15\] R. Iakovlev and A. Saveliev, "Approach to Implementation of Local Navigation of Mobile Robotic Systems in Agriculture with the Aid of Radio Modules," *Telfor Journal*, vol. 12, no. 2, pp. 92–97, 2020\. doi: 10.5937/telfor2002092I
 
\[16\] M. Naderi Soorki, H. Aghajari, S. Ahmadinabi, H. Bakhtiari Babadegani, C. Chaccour, and W. Saad, "Catch Me If You Can: Deep Meta-RL for Search-and-Rescue using LoRa UAV Networks," arXiv:2306.02911, 2023\. \[Online\]. Available: [https://arxiv.org/abs/2306.02911](https://arxiv.org/abs/2306.02911)
 
\[17\] D. P. Caniago et al., "Swarm Robot Communication Using ESP-NOW Mesh Protocol for Multi-Agent Coordination in Indoor Navigation," Journal Européen des Systèmes Automatisés (JESA), vol. 59, no. 5, pp. 1263–1274, 2026\. doi: 10.18280/jesa.590507
 
\[18\] IEEE Recommended Practice for Software Requirements Specifications, IEEE Std 830-1998.
 
\[19\] Espressif Systems, "ESP32 Series Datasheet" and "ESP32 Technical Reference Manual." Available: [https://www.espressif.com](https://www.espressif.com)
 
\[20\] Chengdu Ebyte Electronic Technology Co., Ltd., "E22-900M22S User Manual."
 
\[21\] J. Gromeš, "RadioLib: Universal wireless communication library for embedded devices." Available: [https://github.com/jgromes/RadioLib](https://github.com/jgromes/RadioLib)
 
\[22\] Semtech Corporation, "AN1200.13: LoRa Modem Designer's Guide."
 
\[23\] Semtech Corporation, "SX1261/2 Long Range, Low Power, sub-GHz RF Transceiver – Data Sheet."
 
\[24\] Eclipse Foundation, "Eclipse Mosquitto: An open source MQTT broker." Available: [https://mosquitto.org](https://mosquitto.org)
 
\[25\] OASIS, "MQTT Version 5.0," OASIS Standard, 2019\. \[Online\]. Available: [https://mqtt.org/](https://mqtt.org/)
 
\[26\] OpenJS Foundation, "Node-RED." Available: [https://nodered.org](https://nodered.org)
 
---
 
## Appendix A. Mandatory Project Report Supplement Form
 
The completed form is published on a separate wiki page: [Project Report Appendix](Project-Report-Appendix).
 
---
 
## Appendix B. Project Documents
 
| Document | Version | Link |
| :---- | :---: | :---- |
| Literature and Technology Review | 1.0 | [Literature Review](Literature-and-Technology-Review) |
| Hardware Proposal | 1.0 | [Hardware Proposal](Hardware-Proposal) |
| Order List | – | [Order List](Order-List) |
| Software Requirements Specification | 2.0 | [System Requirements](System-Requirements) |
| System Architecture | 1.0 | [System Architecture](System-Architecture) |
| Project Plan | 1.0 | [Project Plan](Project-Plan) |
| Source code | 552b6da&nbsp; | [Repository](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Adaptive-Autonomous-Multi-Robot-LoRa-Relay-Network-for-Remote-Communication) |
 
&nbsp;