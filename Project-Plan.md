# Project Plan

**Project:** Adaptive Autonomous Multi-Robot LoRa Relay Network for Remote Communication **Course:** CENG 407 – Innovative System Design and Development I, Fall 2026–2027 **Advisor:** Faris Serdar TAŞEL **Last Updated:** 13 December 2026

---

## Table of Contents

1. [Team Members and Roles](#1-team-members-and-roles)  
2. [Work Packages](#2-work-packages)  
3. [Gantt Chart](#3-gantt-chart)  
4. [Task Assignments](#4-task-assignments)  
5. [Milestones and Deliverables](#5-milestones-and-deliverables)  
6. [Risks and Contingency](#6-risks-and-contingency)  
7. [Revision History](#7-revision-history)

---

## 1\. Team Members and Roles

| Member | Student ID | Primary Responsibility | Secondary Responsibility |
| :---- | :---: | :---- | :---- |
| Osman Eren ŞAHİN | 202311065 | Project coordination, wiki, document integration | Web chat interface, monitoring setup |
| Mehmet Çağrı BARAN | 202111076 | Hardware design and assembly, power subsystem | Component procurement |
| Emre Can AYDIN | 202311015 | Embedded firmware, LoRa relay protocol | Integration testing |
| Berkin TAŞ | 202211066 | Relay positioning algorithm, navigation and motor control | Hardware assembly |
| Furkan MUTLU | 202311055 | Telemetry, MQTT gateway and monitoring panel | Testing, traceability and documentation |

---

## 2\. Work Packages

The project is divided into the following work packages (WPs). Each WP has a lead who tracks its progress; tasks inside a WP may be shared.

| WP | Name | Description | Start | End | Lead | Output |
| :---: | :---- | :---- | :---: | :---: | :---- | :---- |
| WP1 | Project Management | Meetings, task tracking, advisor communication, wiki upkeep | 2026-10-01 | 2026-12-28 | Osman Eren ŞAHİN | Meeting notes, Project Plan |
| WP2 | Research and Literature Review | Survey of related work, technologies and hardware options | 2026-10-12 | 2026-11-17 | Mehmet Çağrı BARAN | Literature and Technology Review, Hardware Proposal |
| WP3 | Requirements Analysis | Functional, non-functional and hardware requirements, use cases | 2026-11-10 | 2026-11-29 | Osman Eren ŞAHİN | SRS v2, Order List |
| WP4 | System Design | Architecture, module design, interfaces, diagrams, design decisions | 2026-11-30 | 2026-12-13 | Emre Can AYDIN | System Architecture document |
| WP5 | Implementation | Vehicle assembly, ESP32 firmware, web chat, monitoring panel | 2026-12-07 | 2026-12-24 | Emre Can AYDIN | Three working vehicles, firmware repository |
| WP6 | Integration and Testing | Bench, integration and outdoor field tests | 2026-12-18 | 2026-12-27 | Furkan MUTLU | Test logs, Test Report |
| WP7 | Documentation and Presentation | Final report, demo preparation, presentation | 2026-12-14 | 2026-12-28 | Osman Eren ŞAHİN | Final Report, PoC Demo |

### WP Details

#### WP1 – Project Management

- **Objective:** Coordinate the team so that every CENG 407 deliverable is completed on time, and keep the project wiki up to date as the single source of project documents.  
- **Tasks:**  
  - **T1.1 Team Formation and Topic Selection (1 – 12 Oct 2026):** Form the five-member team, select the project topic with the advisor, and set up the GitHub repository and wiki.  
  - **T1.2 Weekly Meetings and Progress Tracking (12 Oct – 28 Dec 2026):** Hold weekly team meetings and regular advisor meetings, keep the task page updated, and follow up on deadlines and open issues.  
  - **T1.3 Project Plan (7 – 13 Dec 2026):** Define the work packages, task assignments, milestones and risks, and publish the Project Plan with its Gantt chart on the wiki.  
- **Dependencies:** None; this work package runs for the whole semester and supports all other work packages.  
- **Deliverables:** Project Plan wiki page, task page, meeting notes.

#### WP2 – Research and Literature Review

- **Objective:** Examine existing studies and technologies related to multi-hop LoRa networks, mobile relays and robotic platforms. Based on this research, identify suitable hardware options for the vehicles.  
- **Tasks:**  
  - **T2.1 Literature Survey (12 Oct – 10 Nov 2026):** Research the basics of LoRa and LoRaWAN, as well as LoRa mesh networks such as Meshtastic. The study will also cover mobile relays, maintaining network connectivity, robot-based LoRa systems and BTK regulations for the 868 MHz band. Different hardware options, including microcontrollers, LoRa transceivers, GPS modules, motor drivers and batteries, will be compared in terms of their features and prices.  
  - **T2.2 Literature Review Writing (1 – 17 Nov 2026):** Prepare the Literature and Technology Review based on the research findings. This section will explain the main gap in existing studies and how the project aims to address it. The completed review, along with the Hardware Proposal and Cost Table, will be uploaded to the project wiki.  
- **Dependencies:** This work package will begin after the team is formed and the project topic is selected (T1.1).  
- **Deliverables:** Literature and Technology Review, Hardware Proposal and Cost Table, all published on the project wiki.

#### WP3 – Requirements Analysis

- **Objective:** Determine the main functions of the system and the requirements it needs to meet. These requirements will also serve as a reference during the design and testing stages.  
- **Tasks:**  
  - **T3.1 Requirements Gathering (10 – 22 Nov 2026):** Identify the project stakeholders and their needs, define the main use cases (UC-01 to UC-07), and consider the limitations related to BTK regulations, available budget, project schedule and the test environment.  
  - **T3.2 SRS Writing (18 – 29 Nov 2026):** Prepare the Software Requirements Specification (SRS), including functional, non-functional and hardware requirements. Each requirement will have a priority level and a corresponding verification method. The traceability matrix and Bill of Materials will also be included. During the final revision (SRS v2), some changes were made to the hardware and communication approach. The previously planned Seeed Wio-SX1262 kit, which was out of stock, and Meshtastic were replaced with an ESP32 and an EBYTE E22-900M22S module for each vehicle. A custom relay protocol was also selected for communication between the vehicles.  
- **Dependencies:** This work package is based on the technology research and hardware decisions made in WP2 (T2.1 and T2.2).  
- **Deliverables:** Software Requirements Specification v2 and the updated Order List, both published on the project wiki.

#### WP4 – System Design

- **Objective:** Use the requirements defined in SRS v2 to develop a detailed hardware and software design that can be used during the construction and testing of the vehicles.  
- **Tasks:**  
  - **T4.1 Architecture Design (30 Nov – 10 Dec 2026):** Develop the overall system architecture and define how messages will be exchanged between vehicles. This task also includes preparing the hardware block diagram, pin assignments, power budget and differences between vehicle roles. On the software side, the firmware structure, FreeRTOS tasks, LoRa communication settings, packet format, relay positioning state machine and monitoring interface will be designed. Different options will be considered, and the reasons behind the final design decisions will be documented.  
  - **T4.2 System Architecture Document (5 – 13 Dec 2026):** Prepare the System Architecture document and show how each requirement is connected to the relevant hardware or software component and its test method. The main project risks will also be identified, along with possible backup solutions if any problems occur.  
- **Dependencies:** This work package uses the requirements of SRS v2 (WP3).  
- **Deliverables:** System Architecture document published on the project wiki.

#### WP5 – Implementation

- **Objective:** Build the three identical ground vehicles (EV1, RV2, EV3) and implement the ESP32 firmware, custom LoRa relay protocol, browser-based chat interface, and base-station monitoring panel for the Fall 2026 proof of concept.  
- **Tasks:**  
  - **T5.1 Hardware Assembly (14 – 20 Dec 2026):** Mount and wire the ESP32-WROOM-32, EBYTE E22-900M22S LoRa module (with 1.27 → 2.54 mm adapter/wires and decoupling capacitors), GY-NEO6MV2 GPS, DRV8833 motor driver, dual 12 V gear motors, 2S2P 18650 battery pack with 2S BMS, MP1584EN 5 V buck, XL6009 10 V boost, and 100 kΩ / 47 kΩ battery voltage divider on each vehicle chassis.  
  - **T5.2 Core Software Modules (7 – 24 Dec 2026):** Implement the modular ESP32 FreeRTOS firmware using RadioLib, covering the custom LoRa relay protocol (header, AES-128 encryption, forwarding, deduplication, end-to-end ACKs, retries, beacons, and BTK duty-cycle accounting), RSSI/SNR link monitoring, threshold-based repositioning state machine, motor/GPS/battery drivers, local CSV logging, and the EV3 MQTT gateway. Work starts on available ESP32 development boards before the vehicle parts arrive.  
  - **T5.3 User Interface (14 – 24 Dec 2026):** Develop the Wi-Fi AP captive-portal web chat page served from EV1 and EV3 flash memory (supporting ≥ 4 concurrent clients and 50 messages) and configure the offline Node-RED monitoring dashboard with the local Mosquitto MQTT broker on the operator laptop.  
- **Dependencies:** Starts after WP4 (System Architecture) and delivery of BOM components (especially the E22-900M22S modules and 18650 cells).  
- **Deliverables:** Three assembled relay vehicles, ESP32 vehicle firmware repository (Git), captive-portal web chat UI, and base-station Node-RED/Mosquitto monitoring setup.

#### WP6 – Integration and Testing

- **Objective:** Verify hardware safety, firmware modules, two-hop LoRa communication, autonomous repositioning, and base-station telemetry through bench, integration, and outdoor field tests against the SRS requirements.  
- **Tasks:**  
  - **T6.1 Unit and Integration Tests (18 – 26 Dec 2026):** Perform breadboard and bench checks (ESP32 3.3 V regulator temperature, DRV8833 motor stall current, ADC1 battery divider calibration), verify RadioLib TX/RX, packet encryption/deduplication, duty-cycle limits, captive-portal chat delivery, and end-to-end EV1–RV2–EV3 relaying with MQTT telemetry and stop/resume overrides.  
  - **T6.2 Field Test (24 – 27 Dec 2026):** Conduct outdoor dry-weather experiments with NLOS obstacles to test link degradation and link-loss recovery (UC-01, UC-02), measure PDR, end-to-end latency, achieved range, recovery time, battery runtime, and export CSV logs for offline algebraic connectivity (λ₂) analysis.  
- **Dependencies:** Depends on WP5 (T6.1 starts as soon as initial hardware and firmware modules are ready; T6.2 requires all three integrated vehicles and an advisor-approved test site).  
- **Deliverables:** Bench/integration test logs, field experiment CSV datasets, and Test Report mapping results to SRS requirements.

#### WP7 – Documentation and Presentation

- **Objective:** Consolidate the semester's design, implementation, and proof-of-concept test results into the CENG 407 Final Report and prepare the live PoC demonstration.  
- **Tasks:**  
  - **T7.1 Final Report (14 – 25 Dec 2026):** Compile the CENG 407 Final Report summarising the literature review, SRS, system architecture, hardware/software implementation, PoC test findings, and the roadmap for full field evaluation in CENG 408\.  
  - **T7.2 Demo Preparation (24 – 28 Dec 2026):** Finalise vehicle firmware configurations, charge and check battery packs, rehearse the live two-hop web chat, telemetry dashboard, and manual override scenarios, and prepare presentation slides for the 28 December 2026 PoC Demo.  
- **Dependencies:** Depends on WP4, WP5, and WP6 (T7.1 runs in parallel with late WP5/WP6; T7.2 follows T6.2).  
- **Deliverables:** CENG 407 Final Report (M5, 25 December 2026), presentation slides, and Proof-of-Concept Demo (M6, 28 December 2026).

---

## 3\. Gantt Chart

The chart below covers the CENG 407 semester (1 October 2026 – 5 January 2027\) and is rendered automatically by GitHub from the Mermaid code. Status keywords: done \= finished, active \= in progress, crit \= on the critical path to the PoC Demo, milestone \= deadline. Status is as of 13 December 2026\.

```mermaid
gantt
    title Adaptive Autonomous Multi-Robot LoRa Relay Network — CENG 407 Project Plan
    dateFormat YYYY-MM-DD
    axisFormat %d %b

    section WP1 Project Management
    T1.1 Team formation and topic selection [All]                     :done, t11, 2026-10-01, 2026-10-12
    T1.2 Weekly meetings and progress tracking [Osman Eren]           :active, t12, 2026-10-12, 2027-01-05
    T1.3 Project Plan wiki page [Osman Eren, Mehmet Çağrı]            :done, t13, 2026-12-07, 2026-12-13

    section WP2 Research
    T2.1 Literature survey [Mehmet Çağrı]                             :done, t21, 2026-10-12, 2026-11-10
    T2.2 Literature Review writing [All]                              :done, t22, 2026-11-01, 2026-11-17

    section WP3 Requirements
    T3.1 Requirements gathering [Furkan]                              :done, t31, 2026-11-10, 2026-11-22
    T3.2 SRS writing [All]                                            :done, t32, 2026-11-18, 2026-11-29

    section WP4 System Design
    T4.1 Architecture design [Emre Can, Berkin]                       :done, t41, 2026-11-30, 2026-12-10
    T4.2 System Architecture document [All]                           :done, t42, 2026-12-05, 2026-12-13

    section WP5 Implementation
    T5.1 Hardware assembly EV1/RV2/EV3 [Mehmet Çağrı, Berkin]         :crit, t51, 2026-12-14, 2026-12-18
    T5.2 Firmware, LoRa relay protocol, drivers [Emre Can, Berkin]    :t52, 2026-12-07, 2026-12-24
    T5.3 Captive-portal chat, Node-RED panel [Osman Eren, Furkan]     :t53, 2026-12-10, 2026-12-24

    section WP6 Integration and Testing
    T6.1 Unit, bench and integration tests [Emre Can, Furkan]         :crit, t61, 2026-12-18, 2026-12-26
    T6.2 Outdoor NLOS field test [All]                                :crit, t62, 2026-12-24, 2026-12-27

    section WP7 Documentation
    T7.1 Final Report [All]                                           :t71, 2026-12-14, 2026-12-25
    T7.2 Demo preparation [All]                                       :crit, t72, 2026-12-24, 2026-12-28

    section Milestones
    M1 Literature Review                                              :done, milestone, m1, 2026-11-17, 0d
    M2 SRS                                                            :done, milestone, m2, 2026-11-29, 0d
    M3 Project Plan                                                   :done, milestone, m3, 2026-12-13, 0d
    M4 System Architecture                                            :done, milestone, m4, 2026-12-13, 0d
    M5 Final Report                                                   :milestone, m5, 2026-12-25, 0d
    M6 PoC Demo                                                       :crit, milestone, m6, 2026-12-28, 0d
```

**Critical path:** T5.1 Hardware assembly → T6.1 Unit, bench and integration tests → T6.2 Field test → T7.2 Demo preparation → M6 PoC Demo. Hardware assembly was re-scheduled to start on 14 December 2026 (originally 1 December) because it had not started by the Project Plan deadline; its end date of 18 December is kept so that integration testing can begin on time. Any further slip in T5.1 directly delays the field test and the demo. The field test (T6.2) starts while the final integration tests are still running, and demo preparation (T7.2) runs in parallel with the field test.

## 4\. Task Assignments

| Task ID | Task | WP | Assigned To | Start | End | Status |
| :---- | :---- | :---- | :---- | :---- | :---- | :---- |
| T1.1 | Team formation and topic selection | WP1 | All | 2026-10-01 | 2026-10-12 | ✅ Done |
| T1.2 | Weekly meetings and progress tracking | WP1 | Osman Eren ŞAHİN | 2026-10-12 | 2027-01-05 | 🔄 In progress |
| T1.3 | Project Plan wiki page | WP1 | Osman Eren ŞAHİN, Mehmet Çağrı BARAN | 2026-12-07 | 2026-12-13 | ✅ Done |
| T2.1 | Literature survey | WP2 | Mehmet Çağrı BARAN | 2026-10-12 | 2026-11-10 | ✅ Done |
| T2.2 | Literature Review writing | WP2 | All | 2026-11-01 | 2026-11-17 | ✅ Done |
| T3.1 | Requirements gathering | WP3 | Furkan MUTLU | 2026-11-10 | 2026-11-22 | ✅ Done |
| T3.2 | SRS writing | WP3 | All | 2026-11-18 | 2026-11-29 | ✅ Done |
| T4.1 | Architecture design | WP4 | Emre Can AYDIN, Berkin TAŞ | 2026-11-30 | 2026-12-10 | ✅ Done |
| T4.2 | System Architecture document | WP4 | All | 2026-12-05 | 2026-12-13 | ✅ Done |
| T5.1 | Hardware assembly | WP5 | Mehmet Çağrı BARAN, Berkin TAŞ | 2026-12-14 | 2026-12-18 | ⏳ Planned |
| T5.2 | Core software modules | WP5 | Emre Can AYDIN, Berkin TAŞ | 2026-12-07 | 2026-12-24 | ⏳ Planned |
| T5.3 | User interface | WP5 | Osman Eren ŞAHİN, Furkan MUTLU | 2026-12-10 | 2026-12-24 | ⏳ Planned |
| T6.1 | Unit, bench and integration tests | WP6 | Emre Can AYDIN, Furkan MUTLU | 2026-12-18 | 2026-12-26 | ⏳ Planned |
| T6.2 | Field test | WP6 | All | 2026-12-24 | 2026-12-27 | ⏳ Planned |
| T7.1 | Final Report | WP7 | All | 2026-12-14 | 2026-12-25 | ⏳ Planned |
| T7.2 | Demo preparation | WP7 | All | 2026-12-24 | 2026-12-28 | ⏳ Planned |

### 4.1 Workload Summary

| Member | Assigned Tasks |
| :---- | :---- |
| Osman Eren ŞAHİN | T1.2, T1.3, T5.3 |
| Mehmet Çağrı BARAN | T1.3, T2.1, T5.1 |
| Emre Can AYDIN | T4.1, T5.2, T6.1 |
| Berkin TAŞ | T4.1, T5.1, T5.2 |
| Furkan MUTLU | T3.1, T5.3, T6.1 |

Tasks marked "All" are shared by the whole team and are not listed above.

&nbsp;

---

## 5\. Milestones and Deliverables

| \# | Milestone / Deliverable | Due Date | Related WP | Status |
| :---: | :---- | :---: | :---: | :---: |
| M1 | Literature Review | 2026-11-17 | WP2 | ✅ Submitted |
| M2 | System Requirements (SRS) | 2026-11-29 | WP3 | ✅ Submitted |
| M3 | Project Plan | 2026-12-13 | WP1 | ✅ Submitted |
| M4 | System Architecture | 2026-12-13 | WP4 | ✅ Submitted |
| M5 | Final Report | 2026-12-25 | WP7 | ⏳Planned |
| M6 | Proof-of-Concept Demo | 2026-12-28 | WP5–WP7 | ⏳Planned |

---

## 6\. Risks and Contingency

| Risk | Likelihood | Impact | Mitigation |
| :---- | :---: | :---: | :---- |
| Component delivery delay or out of stock (especially E22-900M22S modules and 18650 cells) | High | High | Use an alternative supplier; start firmware work on available ESP32 development boards |
| E22-900M22S soldering / adapter problem (1.27 mm pads) | Medium | High | Use a 1.27 → 2.54 mm adapter board; keep a spare module |
| Implementation and integration take longer than planned | High | High | Start integration tests as soon as the first modules work; deliver the two-hop chat relay first, then telemetry and repositioning |
| Exams and other coursework reduce available time | High | Medium | Split tasks between members, follow progress weekly and finish critical tasks early |
| RF obstacles make the range shorter than expected | Medium | Medium | Raise the antenna; shorten the step length; adjust radio settings within the duty-cycle limit |
| LoRa traffic exceeds the 10% duty-cycle limit | Medium | Medium | Send telemetry and beacons less often; shorten packets; lower the spreading factor if the link margin allows |
| GPS accuracy (about 5 m) too low for short repositioning steps | High | Medium | Use time-based moves (dead reckoning); add a heading sensor or wheel encoders if needed |
| Battery life too short for tests or the demo | Low | Medium | Bring spare charged packs; lower the beacon and telemetry rates |
| Bad weather or no approved test site delays the field test | Medium | High | Agree on the site with the advisor early; keep spare test days; fall back to a smaller test in a covered or indoor area |

---

## 7\. Revision History

| Version | Date | Author | Changes |
| :---: | :---: | :---- | :---- |
| 1.0 | 2026-12-13 | Osman Eren ŞAHİN | Initial project plan |

&nbsp;

