# Appendix A: Mandatory Project Report Supplement Form

**CENG 407 – Innovative System Design and Development I**, Fall 2026–2027

**Project:** Adaptive Autonomous Multi-Robot LoRa Relay Network for Remote Communication

**Advisor:** Faris Serdar TAŞEL

**Related report:** [Final Report](Final-Report)

---

## 1. Basic Science, Mathematics, and Computer Engineering Foundations (PÇ2)

*Explain which topics you learned in your basic science, mathematics, and computer engineering courses you used in carrying out the project, and for what purpose (course, topic, purpose).*

The project used topics from the following courses:

* **Physics II and Electrical Circuit Analysis I (EE 205):** electromagnetic waves, voltage, current, power and Ohm’s law. We used them to understand radio path loss, prepare the power budget and design the 100 kΩ / 47 kΩ battery voltage divider.
* **Calculus and Basic Linear Algebra:** logarithms, matrices and eigenvalues. We used them for signal levels in dB, time-on-air calculations and the algebraic connectivity λ₂, which is an eigenvalue of the graph Laplacian matrix.
* **Probability and Statistics:** mean, variance and confidence intervals. We used them for the moving average of the SNR and for the 95% confidence intervals of the simulation results.
* **Data Structures (CENG 218) and Algorithms (CENG 383):** graphs, ring buffers and complexity. We modelled the vehicles as a graph, chose a ring buffer to detect duplicate packets, and compared a simple threshold rule with optimisation methods.
* **Computer Networks (CENG 393):** packet headers, acknowledgements, retransmission, hop limit, HTTP and DNS. We used them to design the relay protocol and the web chat page.
* **Operating Systems (CENG 328):** tasks, priorities and scheduling. We used them to divide the firmware into FreeRTOS tasks on two processor cores.
* **Software Engineering (CENG 396) and Object Oriented Programming (CENG 241):** requirements analysis, use cases, traceability and modular design. We used them for the SRS, the System Architecture document and the layered firmware structure.

## 2. Independent & Lifelong Learning — Newly Learned Tools and Techniques (PÇ4, PÇ11)

*Explain the techniques, resources, and tools that were not previously learned in any course but learned and used for the project.*

The team learned the following topics through self-study, using datasheets, official documentation and research papers:

* **LoRa radio:** spreading factor, link margin, time on air and the BTK rules for licence-exempt devices. They were used to select the radio settings and to check the duty cycle.
* **SX1262 transceiver, E22-900M22S module and RadioLib:** module interfaces, TCXO and RF switch control. They were used in the hardware and driver design.
* **Meshtastic and LoRa mesh networks:** studied in the literature review and compared with a custom protocol.
* **ESP32 and FreeRTOS:** dual-core task allocation, captive portal, flash storage and watchdog. They were used in the firmware design.
* **MQTT, Eclipse Mosquitto and Node-RED:** used to design the telemetry path and the monitoring panel.
* **AES-128-CTR and AES-CMAC:** used to design packet encryption and integrity checking.
* **Connectivity maintenance in multi-robot systems:** used to define the positioning rule and the evaluation metric λ₂.
* **GitHub Wiki, Markdown and Mermaid:** used for shared documentation and diagrams.

The firmware has not been implemented yet. The tools related to it have therefore been used only at the design level in CENG 407, and they will be applied in CENG 408.

## 3. Changes to Proposed Techniques, Resources, and Tools (PÇ4)

*Explain whether there have been any changes to the techniques, resources, and tools specified in the project proposal document; if so, explain these changes along with the reasons for them.*

Yes, there were changes. The main ones are:

* **Network software:** Meshtastic was replaced by a custom relay protocol. Meshtastic occupies the whole microcontroller and does not provide the Wi-Fi access point needed by the chat page.
* **Radio hardware:** the Seeed XIAO ESP32S3 and Wio-SX1262 kit was replaced in the design by an ESP32-WROOM-32 and an EBYTE E22-900M22S module, because the kit was out of stock at the end of November. Some of the original kits were delivered in December. The final choice will be made before assembly.
* **User access:** a browser-based chat page over Wi-Fi replaced the phone application, so that users need no installation and iOS devices are also supported.
* **GPS receiver:** the NEO-M8N was replaced by the NEO-6M. It costs about one third as much, and its accuracy of about 5 m is enough for logging and for returning to a known position.
* **Motor driver:** the TB6612FNG was replaced by the DRV8833 because of its lower price and built-in protection. The motors run at 10 V because of the voltage limit of this driver.

The reasons and the alternatives are documented in Section 8 of the System Architecture document.

## 4. Limitations of Techniques, Resources, and Tools (PÇ4)

*What kinds of limitations did the techniques, resources, and tools you used in the project have? Please explain whether you took these limitations into account while developing the project.*

Yes, these limitations were taken into account in the design:

* **LoRa data rate and duty cycle:** each vehicle may transmit for at most 360 s per hour. The system therefore carries only short text messages and low-rate telemetry, and each vehicle tracks its own airtime. The calculated background load of the relay vehicle is 6.5%.
* **GPS accuracy:** an error of about 5 m is larger than one 2 m search step. Short steps are therefore timed, and GPS is used only for direction and for returning to the last good point.
* **SNR measurements:** values change from packet to packet. The average of three beacons and a 2 dB hysteresis are used to prevent unnecessary movement.
* **ESP32 resources:** memory and pins are limited. The chat page is designed for at least four devices and the last 50 messages, and radio tasks run on a separate core from Wi-Fi.
* **DRV8833 driver:** the supply voltage must not exceed 10.8 V, so the motor rail is set to 10 V.
* **Simulation:** the early simulator models the previous design with three relays. It is not calibrated with field data and does not include acknowledgements, airtime or packet collisions. Its results are therefore used only as a first check, not to predict field performance.

## 5. Addressing Future Requirements (PÇ3)

*Explain what you did to address requirements that may arise in the future for your project. (For example: What did you do to facilitate software maintenance for the project? How did you design the system you developed to handle future demand if usage increases significantly? Did you plan for extra capacity in the hardware design to accommodate additional demands?)*

* **Software maintenance:** the firmware is designed in three layers with separate modules, so one part can be changed without affecting the others. All vehicles use the same firmware, and the role of a vehicle is read from a configuration file. Thresholds and radio settings can be changed without recompiling. The documents and code are kept on GitHub.
* **Protocol:** the packet header contains a version field, so the format can be extended later. The source and destination fields can also support more vehicles.
* **Increase in usage:** the calculation leaves about 126 s of airtime per hour on the relay vehicle, which is enough for about 122 acknowledged 64-byte messages. For more traffic, the telemetry interval can be increased or the spreading factor can be lowered. Networks with more than three vehicles need a new routing method and are outside the current scope.
* **Spare hardware capacity:** pins are reserved for a heading sensor, wheel encoders and a current sensor. The battery pack stores about 47 Wh, which is well above the estimated need for the required operating time. All vehicles have identical hardware, so one can replace another.

## 6. Realistic Constraints and Conditions (PÇ3)

*Taking into account the six types of constraints listed below, explain what realistic constraints were identified in the Project Proposal Form, what additional constraints arose during the project process, and what steps you took to overcome these constraints.*

The constraints were first defined in the project documents and were updated during the design.

* **a. Economic constraints and cost:** the hardware budget is about 10,000 TL. The planned cost for three vehicles is 9,177.26 TL including VAT, or about 3,059 TL per vehicle, excluding shipping, chassis and small parts. We reduced the cost with off-the-shelf modules, the lower-priced GPS receiver and open-source software. The team plans to share the cost with the department. A payback period was not calculated, because the prototype is not a commercial product.
* **b. Environmental issues and sustainability:** the electronics of a vehicle are estimated to use about 1 W. The batteries are rechargeable, and the modules can be removed and used again. Used Li-ion cells must be taken to battery collection points. The project is related to UN Sustainable Development Goals 9 (Industry, Innovation and Infrastructure) and 11 (Sustainable Cities and Communities), because it supports communication where infrastructure is missing.
* **c. Manufacturability:** availability was the most important additional constraint. The first radio kit went out of stock, and missing parts delayed assembly. We selected another module that was available and documented alternatives. The E22 module has a narrow 1.27 mm pad pitch, so an adapter board or hand-soldered wires are planned. No custom circuit board is needed.
* **d. Health and safety:** the speed is limited to 0.5 m/s, the motors must stop within 1 s of a stop command, and each vehicle has a main power switch. A battery management system protects the Li-ion pack. The chat page is designed to be used without training. The prototype is not CE-certified and will be tested only in a controlled area.
* **e. Ethical and legal dimensions:** the radio settings follow the BTK limits of 500 mW e.r.p. and 10% duty cycle. IEEE Std 830-1998 was used as a guide for the SRS. The software libraries are open source, and the sources used are cited. For privacy, users do not enter a name or phone number, and messages are encrypted over LoRa. Because the laptop log contains message texts, test participants must be informed, and the logs must be used only for evaluation in line with KVKK.
* **f. Social and political dimensions:** the system is intended for people without cellular coverage, such as field teams. It is designed to work on ordinary Android and iOS devices without an application, a subscription or internet access. National radio rules limit the frequency and power, so the settings must be checked again before use in another country. Some parts are imported, which affects price and delivery time.

## 7. Individual Team Member Contributions (PÇ8)

*Explain how each member of the project team contributed to the project (specify each member's name, role, completed tasks, and deliverables).*

The roles follow the Project Plan. All members also contributed to the literature review, the SRS, the System Architecture document and this report.

* **Osman Eren ŞAHİN – Project coordinator:** coordinated the team and the wiki, prepared the Project Plan with Mehmet Çağrı Baran, wrote the introduction and overview sections, designed the web chat page and merged the documents. Deliverables: project wiki, Project Plan, merged final report.
* **Mehmet Çağrı BARAN – Hardware and power subsystem:** led the literature survey, wrote the review sections on connectivity maintenance and the research gap, and prepared the hardware requirements and the vehicle hardware design. Deliverables: hardware block diagram, pin assignment and power budget.
* **Emre Can AYDIN – Embedded firmware and relay protocol:** led the system design work package and designed the firmware structure, the radio settings and the packet format. Deliverables: firmware architecture and relay protocol design.
* **Berkin TAŞ – Positioning algorithm, navigation and motor control:** designed the link thresholds, the state machine and the coordination rules between the vehicles. Deliverables: positioning algorithm design.
* **Furkan MUTLU – Telemetry, MQTT gateway and monitoring panel:** led the requirements gathering and worked on the telemetry, panel and logging design and on the test plan. He also prepared the early simulator. Deliverables: telemetry and panel design, test plan, early simulator.