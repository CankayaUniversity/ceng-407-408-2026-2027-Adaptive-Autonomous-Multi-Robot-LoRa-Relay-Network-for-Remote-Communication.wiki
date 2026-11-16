# ÇANKAYA UNIVERSITY

**COMPUTER ENGINEERING DEPARTMENT** **CENG 407 — 2026/2027 — LITERATURE AND TECHNOLOGY REVIEW**

**Adaptive Autonomous Multi-Robot LoRa Relay Network for Remote Communication**

---

## Abstract

Reliable communication is hard to establish in remote, disaster-stricken or infrastructure-less areas where there is no cellular coverage. LoRa radio offers long range at very low power, but its links degrade sharply with non-line-of-sight (NLOS) obstacles, terrain and distance. This project uses three low-cost autonomous ground robots ("relay cars") that carry LoRa transceivers, monitor link quality (RSSI and SNR) and reposition themselves to keep a multi-hop LoRa mesh connected between two remote clients. This review covers LoRa physical-layer fundamentals and Turkey’s regulatory limits, multi-hop LoRa mesh networking with Meshtastic, RF propagation and site-planning models, graph-theoretic connectivity maintenance for mobile robots, related robot-plus-LoRa systems, and the hardware/software building blocks for a 3-car prototype. We conclude that existing work studies either LoRa meshes with static nodes or robot relay positioning without LoRa-specific constraints. An RSSI/SNR-driven repositioning loop on a LoRa mesh is the gap this project targets.

---

## 1\. Introduction

Modern field operations, from wilderness search and rescue (SAR) to post-disaster recovery and subterranean exploration, often take place where there is no cellular coverage or fixed network infrastructure. A static wireless sensor network is often impractical in these settings because clients move unpredictably and terrain geometry is complex. Combining mobile robotics with low-power wide-area network (LPWAN) technology offers a resilient alternative: **Adaptive Autonomous Multi-Robot LoRa Relay Network**.

The system deploys autonomous ground vehicles equipped with LoRa transceivers. Each vehicle monitors link quality, measured as the Received Signal Strength Indicator (RSSI) and the Signal-to-Noise Ratio (SNR), and adjusts its position to bridge communication gaps between stationary or mobile client nodes. In our prototype, the clients are two phones that exchange text messages through the relay cars.

The review draws on four domains: (1) multi-hop and mesh LoRa networks \[1\]–\[5\]; (2) robotic connectivity maintenance; (3) terrain-aware RF propagation and site planning \[14\]–\[18\]; and (4) lightweight telemetry middleware (MQTT) \[19\].

**Research questions.** This review addresses the following questions:

- **RQ1.** What does the literature say about the achievable range and reliability of multi-hop LoRa links, and how do they degrade with obstacles and hop count?  
- **RQ2.** How can mobile robots decide where to stand so that the network stays connected (relay positioning / connectivity maintenance)?  
- **RQ3.** Which hardware and software building blocks are appropriate for a 3-car prototype?  
- **RQ4.** What is not solved yet, and where does our project fit?

---

## 2\. LoRa Fundamentals

**Chirp spread spectrum and radio parameters.** LoRa is a proprietary physical-layer (PHY) modulation based on Chirp Spread Spectrum (CSS). Its high sensitivity and robustness against Doppler shift and multipath fading are what make long-range, low-power links possible. Three parameters define the range-versus-data-rate trade-off \[1\]. The **spreading factor** SF ∈ {7, …, 12} increases range and noise immunity, but each step roughly doubles the Time-on-Air (ToA) and halves the data rate. The **bandwidth** BW (typically 125, 250 or 500 kHz) shortens ToA as it widens, at the cost of receiver sensitivity. The **coding rate** CR (4/5 to 4/8) adds forward error correction (FEC) overhead against burst interference. In a dense relay network a high SF is costly: the longer ToA increases the probability of packet collisions and uses up the duty-cycle budget faster.

**Link metrics: RSSI and SNR.** RSSI (in dBm) is the received signal power, and SNR (in dB) is the ratio of signal to noise floor. Because of its spread-spectrum processing gain, LoRa can demodulate below the noise floor, down to about −7.5 dB SNR at SF7 and −20 dB at SF12. SNR is therefore a direct measure of the remaining *link margin* for a given SF. We use RSSI and SNR as the feedback signal for repositioning for three reasons. They are reported for free with every received packet by SX126x/SX127x transceivers and by Meshtastic. They need no extra sensors or infrastructure. And they reflect the actual channel, including obstacles and terrain, rather than an idealised distance-based model \[14\], \[16\].

**Regulatory limits in Türkiye.** Licence-exempt LoRa operation in Türkiye falls under BTK's *Regulation on Radio Equipment and Systems Exempt from Frequency Allocation* (*Frekans Tahsisinden Muaf Telsiz Cihaz ve Sistemleri Hakkında Yönetmelik*, Resmî Gazete, 27 Nov. 2018, no. 30608), and the technical limits are set out in BTK's Class 1 technical-criteria tables \[20\]. The limits relevant to LoRa are:

| Band | Max. power | Duty cycle / access condition |
| :---- | :---- | :---- |
| 433.05–434.79 MHz | 10 mW e.r.p. | ≤10 % duty cycle |
| 863–870 MHz (general) | 25 mW e.r.p. | ≤0.1 % duty cycle or LBT; ≤1 % if restricted to 865–868 MHz |
| 868–868.6 MHz | 25 mW e.r.p. | ≤1 % duty cycle or LBT+AFA |
| 868.7–869.2 MHz | 25 mW e.r.p. | ≤0.1 % duty cycle or LBT+AFA |
| 869.4–869.65 MHz | 500 mW e.r.p. | ≤10 % duty cycle or LBT+AFA |
| 869.7–870 MHz | 25 mW e.r.p. | ≤1 % duty cycle or LBT+AFA |

&nbsp;

LBT is listen-before-talk and AFA is adaptive frequency agility. Duty cycle is the percentage of a one-hour observation window (unless stated otherwise) during which a single transmitter is active \[20\]. At 0.1 %, 1 % and 10 %, a node may transmit for 3.6 s, 36 s and 360 s per hour, respectively. In most of the 863–870 MHz range this severely limits how much robot-coordination traffic can share the channel with client messages. The 869.4–869.65 MHz sub-band, which contains Meshtastic's `EU_868` default frequency (869.525 MHz), is far less restrictive \[20\]. The same 433 MHz limits appear in the European recommendation ERC/REC 70-03 \[21\].

&nbsp;

**Low throughput.** LoRa data rates range from about 0.3 kbps to roughly 27 kbps \[1\], and payloads are typically below 255 bytes. LoRa is therefore well suited to telemetry and short text, but not to real-time control traffic. Caniago et al. make this point explicitly: LoRa excels at long range but is unsuitable for real-time multi-robot coordination because of its very low throughput, which is why they chose ESP-NOW for their indoor swarm \[22\]. Our design follows the same reasoning. LoRa carries client messages and low-rate link-state beacons, and each car's motion control runs **locally** on board instead of being commanded over the radio.

---

## 3\. Multi-hop LoRa Networks and Meshtastic

**Limits of the star topology.** Standard LoRaWAN uses a single-hop star-of-stars topology: end devices talk directly to gateways, which forward to a central network server. This is a limitation for ad-hoc deployment, because a gateway with backhaul and a network server must exist before any two devices can communicate \[3\], \[4\]. In remote or post-disaster areas, neither can be assumed.

**Mesh alternatives.** Wong and Goh classify multi-hop LoRa routing into flooding-based, proactive (table-driven), reactive (on-demand) and hybrid/clustered protocols \[1\]. Proactive protocols keep routing tables current but carry heavy control-packet overhead over low-bandwidth LoRa links. Reactive and managed-flooding protocols are preferred when the topology changes often, as it does with moving robot nodes. Durand and Booysen propose and evaluate a mesh-topology LoRa network and show that the concept is viable, although LoRa mesh networking is still not standardised \[2\].

**Meshtastic.** Meshtastic is open-source, off-grid mesh firmware for low-power microcontrollers (ESP32, nRF52, RP2040) paired with Semtech SX126x/SX127x transceivers \[5\]. Every node is both an end device and a router, using managed flooding combined with CSMA/CA \[3\]. Its core mechanisms are:

- **Managed flooding with SNR-based contention.** Before rebroadcasting, a node listens to the channel (Channel Activity Detection). Nodes that received the packet with a *lower* SNR, which usually means they are farther from the sender, get a shorter contention window. Long-distance hops therefore rebroadcast first, and nearby nodes that hear the rebroadcast cancel their own redundant transmissions \[5\].  
- **Hop limit and duplicate suppression.** Every packet has a decrementing `hop_limit` (default 3, maximum 7\) and a unique packet ID. Nodes cache recently seen IDs, which prevents routing loops and broadcast storms \[5\].  
- **Device roles.** A node can be configured as `CLIENT`, `ROUTER`, `REPEATER` and so on. A relay car can use a router-type role that prioritises forwarding over end-user functions \[5\].

**Modem presets.** Meshtastic packages SF/BW/CR combinations into named presets, from `SHORT_FAST` (SF7, 250 kHz) through `MEDIUM_FAST` (SF9) and the default `LONG_FAST` (SF11, 250 kHz) to `LONG_SLOW` (SF12, 125 kHz) \[5\]. Hernandez Ortiz et al. evaluated these presets in long-range propagation scenarios. They found three performance tiers, determined mainly by spreading factor: short/fast presets have low latency but short reach, medium presets offer a balance, and long/slow presets give the greatest range and resilience at the cost of much longer airtime \[3\]. **Our choice:** we start with `LONG_FAST`, the Meshtastic default. It gives near-maximum range while keeping ToA (and duty-cycle use) far below `LONG_SLOW`. Because our cars actively shorten link distances, we expect to test `MEDIUM_FAST` in later experiments to cut per-hop latency.

**Cost of extra hops.** Every additional hop adds latency, consumes additional airtime against the duty-cycle budget, and multiplies the per-hop packet-loss probability. End-to-end delivery ratio therefore falls as hop count grows \[1\]. Under managed flooding, a packet is also dropped once its `hop_limit` is used up. For our system, the relay cars should keep the number of hops as small as possible while keeping every hop's SNR margin positive.

---

## 4\. RF Propagation and Site Planning

*This section explains, without going into electromagnetic theory, why a LoRa link gets weaker and what that means for where a relay car should stand.*

***Signals get weaker with distance, and faster when there are obstacles.** A radio signal loses strength as it travels; this loss is called path loss. The most common way to estimate it is the **log-distance model** \[14\]. In plain terms it says:*

```
signal loss  ≈  fixed loss at 1 m  +  10 · n · log₁₀(distance)  +  random variation
```

*The only number that really matters for us is **n**, the path-loss exponent, which describes how "hostile" the environment is:*

| *Environment* | *Typical n* | *What it means* |
| :---- | :---- | :---- |
| *Open field, clear line of sight* | *≈ 2* | *Doubling the distance costs about 6 dB* |
| *Buildings, trees, uneven ground* | *≈ 2.7 – 4* | *The same doubling costs up to about 12 dB* |

*So obstacles do not just add a fixed penalty — they make every extra metre more expensive. The "random variation" term means that two points at the same distance can still have quite different signal quality.*

***What measurement studies tell us.** Two field studies are especially relevant:*

* *Linka et al. measured LoRa links in a semi-urban area in Germany and found that predictions improve when the model also uses **terrain (elevation) data** — hills and valleys matter \[15\].*  
* *Rademacher et al. mounted LoRa sensors on garbage trucks and collected more than 112,000 measurements over 230 days in a city. They found that the simple log-distance model works reasonably well in practice and published updated values of n for urban areas \[16\]. We can reuse these values in our simulator (Section 7.6).*

*Azevedo and Mendonça review the many other propagation models in use for LoRa, from simple formulas to detailed terrain-based tools \[14\]; for a computer-engineering project, the log-distance model is accurate enough and easy to implement.*

***Planning tools.** The **Meshtastic Site Planner** \[17\] does this calculation for us on a real map: it uses elevation data and a terrain-aware model (Longley-Rice / ITM) to colour the areas a node can probably reach. We can use it to guess good relay spots before going to the field.*

***Why antenna height matters (the Fresnel zone).** A radio signal does not need only a clear straight line between the two antennas; it also needs a clear, oval-shaped region around that line, called the Fresnel zone \[18\]. If the ground or obstacles enter this region, the signal weakens even when the antennas can "see" each other. For a 1 km link at 868 MHz, the radius of this region is about 9 m at the middle of the link, and at least 60 % of that radius (≈5.5 m) should be kept clear. An antenna only 20–30 cm above the ground cannot meet this, so the ground itself blocks part of the signal. This is one of the main reasons why low, car-mounted LoRa nodes reach shorter distances than nodes on a roof or a hill.&nbsp;*

***What this means for our robots.** The relay cars cannot raise their antennas by several metres, but they can do two things that the literature shows to be effective:*

1. ***Shorten the link** they are responsible for — because loss grows with the logarithm of distance, moving closer to a weak neighbour gives a measurable improvement.*  
2. ***Move to a better spot** — a small rise, an open clearing, or a corner with line of sight to both neighbours.*

*Propagation models and the Site Planner tell us where good spots are likely to be; the RSSI/SNR values measured on every received packet tell the car whether it has actually found one. Our repositioning rule in Section 5 is built on this second, measurement-based approach.*

---

## 5\. Mobile Relays and Connectivity Maintenance

**Graph model.** Following Mehta and Arrichiello \[6\] and Zavlanos et al. \[7\], we model the robots and clients as an undirected graph that changes over time. Each node (car or phone) is a vertex. Each usable LoRa link is an edge, and its weight reflects the quality of that link: it is high for a strong link and falls toward zero as the link weakens. A standard tool for analysing such a graph is its Laplacian matrix, built from how strongly each node is connected to its neighbours. The second-smallest eigenvalue of this matrix, λ₂, is called the **algebraic connectivity** or Fiedler value \[11\]. It summarises the connectivity of the whole network in one number. The graph is connected, meaning a multi-hop path exists between every pair of nodes, **if and only if λ₂ \> 0**. A larger λ₂ means a more robust network that is harder to split into separate parts \[7\], \[8\].

**Gradient-based control.** Mehta and Arrichiello show that each robot can compute how λ₂ would change if it moved slightly in any direction, and then move in the direction that increases λ₂ most \[6\]. In practice this pulls robots toward the weakest links in the network, which are the links whose loss would split the graph. Strengthening them first prevents the network from partitioning. Connectivity maintenance can also be combined with other goals, such as obstacle avoidance or reaching a mission target, through behavioural control or artificial potential fields \[6\].

**Local vs. global, centralised vs. distributed.** Local methods require every existing link to stay alive. They are simple, but they are overly restrictive because they forbid link changes that would not actually disconnect the network. Global methods only require that the network as a whole stays connected (λ₂ \> 0), so individual links may break as long as an alternative path exists \[7\], \[12\]. Zavlanos et al. survey both centralised and distributed algorithms for maintaining and increasing connectivity \[7\]. Schuresko and Cortés derive motion rules that each robot can follow using only local information while still preserving the connectivity of the whole network \[9\]. Choi, Lee and Oh show that connectivity can be improved by keeping weighted distances between agents small, which avoids expensive optimisation \[10\].

**Relay positioning with communication-quality prediction.** Kim, Ladosz and Oh study where relay nodes should be placed in a network of moving nodes. They predict how good communication will be at candidate positions and choose positions using network-level quality metrics, in an indoor multi-agent setting \[13\].

**Recovery after failure.** Maintaining connectivity is not always possible. Links can drop temporarily, or the robots may start out disconnected. Wang et al. propose a distributed framework that keeps robots connected during motion planning and also brings them back together when connectivity has been lost. They validate it on small quadrotors \[12\]. Varadharajan, Adams and Beltrame study how a robot swarm can stay connected even when individual robots fail \[23\].

**Our simplification.** The methods above are designed for large teams in which no single robot can see the whole graph. With only three cars and two clients (five nodes), our topology is a chain: Client A → Car 1 → Car 2 → Car 3 → Client B. In a chain, every link is a bridge, so losing any single link splits the network. Keeping the network connected is therefore the same as keeping every link alive. We can check this directly by testing whether each link’s SNR margin stays above the demodulation threshold for the current spreading factor, without computing λ₂. We use the following RSSI/SNR-threshold rule as our baseline:

* Each car tracks a filtered (moving-average) RSSI/SNR to its upstream and downstream neighbours.  
* If a link’s SNR falls below a margin threshold (e.g. 5 dB above the SF demodulation floor), the car on that link moves toward the weaker neighbour.  
* If both links are healthy, the car holds its position to save energy.  
* Moves are short and followed by re-measurement, because of small-scale fading (Section 9).

This rule is a defensible baseline for three reasons:

* **It is a known approach.** In a chain, keeping every link alive is equivalent to keeping the network connected, so the rule is a special case of local connectivity maintenance \[7\].  
* **It measures the real channel.** Measured SNR already includes obstacle and terrain effects that a distance-based model ignores \[15\], \[16\].  
* **It adds no coordination traffic.** It uses only the beacons and position reports that Meshtastic already sends, so the scarce LoRa channel is left for client messages (Section 2).

If the fleet grows, the λ₂-based gradient method \[6\] is the natural extension. In this project, we compute λ₂ offline from the logged link data as an evaluation metric (Section 9).

---

## 6\. Related Robot \+ LoRa Systems

| Work | Platform | Radio / protocol | Positioning method | Evaluation | Limitation |
| :---- | :---- | :---- | :---- | :---- | :---- |
| Iakovlev & Saveliev, Telfor J. 2020 \[24\] | Agricultural mobile robotic platforms \+ up to 20 Ryze Tello UAVs carrying ESP32 LoRa modules | LoRa mesh | Localisation from received signal strength over a mesh of UAV-borne radio modules | Localisation error ≈8–17 m (3–12 UAVs); average platform position deflection ≈16–57 m | Uses the mesh for *navigation/localisation*, not to relay client traffic; localisation error ≈8–17 m |
| Naderi Soorki et al., arXiv 2306.02911 \[25\] | UAV as flying LoRa gateway | LoRa | Deep meta-RL trajectory control using RSSI/SNR feedback | SAR time slots (141 → 50, deep RL vs. meta-RL); average distance between UAV trajectories under the two policies (619 m vs. 1930 m) | Aerial, single gateway; needs heavy learning and training data; not a multi-hop ground relay chain |
| Caniago et al., JESA 2026 \[22\] | Custom ESP32 differential-drive robots, indoor lab (≈10 × 12 m) | ESP-NOW mesh | Formation control | PDR 92.4–99.2 %, single-hop latency 12.6–36.8 ms, RSSI, formation stability (FSI) for 3/5/7 robots | Short range (≈8–10 m), indoor only; argues LoRa is unsuitable for real-time coordination (no direct comparison) |
| Kim, Ladosz & Oh, RAS 2020 \[13\] | Multi-agent (indoor) | Generic, not LoRa-specific | Optimal relay positioning with communication-quality prediction | Network communication-quality metrics (WCC, GMC, mGMC) | Indoor setting; no LoRa-specific constraints (duty cycle, SF, low throughput) |
| Wang et al., arXiv 2510.03504 \[12\] | Crazyflie nano-quadrotors | Generic proximity model (R \= 40 m) | Real-time MPC–CLF–CBF planner for connectivity maintenance and recovery | Success rate, makespan, % time connected; simulation (4–12 robots) \+ experiments with 8 Crazyflies | Distance-based link model; not LoRa; aerial platform; centralised computation in the experiments |
| Meshtastic ground-robot deployments (e.g. RoboFlock) | Ground robot | Meshtastic | GPS waypoints | Project documentation only (no evaluation reviewed) | Robot is a mesh *user*; no autonomous relay repositioning |
| **Ours** | **3 low-cost ground cars \+ 2 phone clients** | **LoRa mesh (Meshtastic)** | **RSSI/SNR-threshold-driven repositioning** | **PDR, RSSI/SNR, latency per hop, range, time to restore connectivity, energy (Section 9\)** | **Small scale; flat-to-moderate terrain** |

&nbsp;

**Sibling project.** The *Autonomous Aerial LoRa Relay System with Offline Ground Control* in our organisation tackles the same problem from the air. Aerial relays get height cheaply and can cross obstacles. Ground relays have much longer endurance, lower cost and simpler regulatory and safety constraints, but they are bound by terrain and low antenna height when compared to aerial relays. The two approaches are complementary, which points toward heterogeneous UAV–UGV relay teams.

---

## 7\. Technology Review

### 7.1 Microcontroller

| Criterion | ESP32 (e.g. ESP32-S3) | Raspberry Pi Pico W (RP2040) | Raspberry Pi Pico 2 W (RP2350) |
| :---- | :---- | :---- | :---- |
| CPU | Dual-core Xtensa LX6/LX7, up to 240 MHz | Dual-core Cortex-M0+, 133 MHz | Dual-core Cortex-M33 (or RISC-V), 150 MHz |
| SRAM | 520 KB (S3: 512 KB \+ optional PSRAM) | 264 KB | 520 KB |
| Wireless | Wi-Fi \+ Bluetooth/BLE | Wi-Fi \+ BLE (CYW43439) | Wi-Fi \+ BLE (CYW43439) |
| Meshtastic support | Mature, most boards (Heltec, T-Beam, etc.) | Supported (RP2040 \+ SX126x) | Newer, more limited support |
| Secure boot | Yes (Secure Boot v2, flash encryption) | No | Yes (signed boot, OTP keys) |
| Cost | Low | Lowest | Low |
| Library support | Very large (Arduino, ESP-IDF, RadioLib) | Good (Arduino-Pico, MicroPython) | Growing |

**Choice: ESP32.** It has the most mature Meshtastic support, built-in BLE for the phone clients and Wi-Fi for an MQTT bridge. It has enough headroom to run motor control and the repositioning loop alongside the radio, and it supports secure boot. The Pico W is a cheaper fallback for a secondary motor-control MCU.

### 7.2 LoRa Module, Band and Antenna

| Criterion | SX1262 | SX1276 |
| :---- | :---- | :---- |
| Generation | Newer (SX126x) | Older (SX127x) |
| Max TX power | \+22 dBm | \+20 dBm |
| RX current | ≈4.6 mA | ≈10–12 mA |
| Sensitivity | down to ≈−148 dBm | down to ≈−148 dBm |
| Meshtastic | Preferred on current boards | Supported (legacy boards) |

**Choice: SX1262 at 868 MHz.** The SX1262 draws about half the receive current, which matters because a relay listens almost continuously. It is also the transceiver used on current Meshtastic boards. The **868 MHz** band (Meshtastic `EU_868` region) has a less congested channel and smaller antennas (a quarter-wave whip is ≈8.6 cm, versus ≈17 cm at 433 MHz). 433 MHz offers somewhat better diffraction around obstacles and a looser 10 % duty cycle \[21\], but needs larger antennas. In Türkiye we must stay within the 868 MHz limits \[20\]. **Antenna:** a vertical, omnidirectional quarter-wave or ½-wave whip, mounted as high on the car as is mechanically safe (on a mast), to reduce blockage (Section 4).

### 7.3 Firmware / Protocol

| Option | Pros | Cons |
| :---- | :---- | :---- |
| **Meshtastic** | Ready-made managed-flooding mesh, encryption, phone apps over BLE, MQTT gateway, RSSI/SNR exposed through the serial/protobuf API | Less control over the MAC layer; flooding overhead |
| Custom protocol on RadioLib/raw LoRa | Full control of routing, timing and beacons | Must implement and debug mesh, reliability and encryption ourselves; no phone app |

**Choice: Meshtastic.** It delivers client messaging (phone → BLE → node → mesh) out of the box and is designed for exactly our multi-hop use case \[3\], \[5\]. The car controller reads per-packet RSSI/SNR and neighbour information from the node through the Meshtastic serial/protobuf API. All repositioning logic therefore runs on the car, and the radio channel is reserved for client traffic and Meshtastic's own low-rate beacons.

### 7.4 Telemetry: MQTT

MQTT is a lightweight OASIS-standard publish/subscribe protocol for constrained devices and unreliable networks \[19\]. Nodes publish to hierarchical topics (e.g. `robot/relay_1/telemetry`) through a broker such as Eclipse Mosquitto. MQTT offers three QoS levels (0: at most once, 1: at least once, 2: exactly once) and *Last Will and Testament* messages that immediately report a disconnected node. Meshtastic has a built-in MQTT module (protobuf/JSON) \[5\]. A car or base node with Wi-Fi backhaul can bridge mesh traffic to a laptop for logging GPS positions, battery voltage and the per-link RSSI/SNR matrix. This telemetry is used for **evaluation and monitoring only**. Control does not depend on it.

### 7.5 Robot Platform and Sensing

- **Chassis and drive:** 2WD/4WD DC-gear-motor car chassis; **TB6612FNG** dual H-bridge driver (more efficient than the L298N).  
- **Positioning:** **u-blox NEO-M8N** GNSS module (≈2–3 m accuracy outdoors) for logging link quality against position and for returning to known good spots.  
- **Heading/motion:** **BNO055** or MPU-6050 IMU for heading estimation; optional wheel encoders for odometry.  
- **Power:** 2S Li-ion pack with separate regulation for motors and electronics. Propulsion uses far more energy than LoRa transmission, so movement must be minimised.

### 7.6 Simulation

Before field tests, we will build a lightweight **Python simulator**. Nodes move on a 2-D map, link quality is computed with the log-distance model (with urban/vegetation coefficients from \[16\]) plus Gaussian shadowing, and the repositioning rule from Section 5 is evaluated against λ₂ and per-link SNR. ITM-based coverage maps from the Meshtastic Site Planner \[17\] can be imported for terrain-aware scenarios. ROS 2/Gazebo is an optional extension if time allows.

---

## 8\. Comparative Analysis, Research Gap and Contribution

### 8.1 Gap

The comparison in Section 6 suggests a distinction in the focus of existing work. Studies of LoRa meshes have primarily considered static or human-carried nodes \[2\]–\[4\], while research on robot relay positioning and connectivity maintenance has generally relied on generic, distance-based radio models. Such models may not fully capture LoRa-specific constraints, including low throughput, duty-cycle limitations, and the trade-off between spreading factor, communication range, and airtime \[6\], \[7\], \[12\], \[13\]. The studies most closely related to our approach also consider different applications of LoRa: one uses a LoRa mesh for robot localisation \[24\], while another employs a single aerial gateway controlled through deep meta-RL \[25\]. Based on the literature reviewed, we have not identified prior work that specifically investigates the use of a chain of repositionable ground relays to carry client traffic over a LoRa mesh.

### 8.2 Contribution

This project contributes:

* **A prototype system:** three low-cost ground cars acting as mobile relays on a Meshtastic LoRa mesh, keeping two phone clients connected over multiple hops.  
* **A repositioning loop:** an RSSI/SNR-driven rule in which each car decides locally from measured link quality, so no extra coordination traffic is placed on the scarce LoRa channel.  
* **An evaluation:** experiments that measure both network performance and mobility cost, comparing static and actively repositioned relays (Section 9).

### 8.3 Scope and Non-goals

The prototype will not:

* prove optimality or scalability for large fleets (we use a threshold rule, not a full λ₂ optimiser);  
* operate on rough or steep terrain (the cars are low-cost, hobby-grade chassis);  
* provide real-time video or high-bandwidth data (LoRa throughput forbids it);  
* learn policies with RL/MARL (left as future work);  
* certify regulatory compliance beyond configuring power and duty cycle within BTK limits.

### 8.4 Future directions

- **Joint radio and motion adaptation:** first adjust each node’s transmit power, and the mesh-wide modem preset if needed, and move a car only when radio adaptation is no longer enough. Per-link spreading-factor adaptation would require a custom MAC layer, because Meshtastic requires all nodes on a channel to share the same preset.  
- **Learning-based positioning:** decentralised multi-agent reinforcement learning (MARL) \[26\], trained in RF-aware simulators, for highly non-linear environments.  
- **Heterogeneous UAV–UGV relay teams:** ground cars provide endurance, and drones briefly lift an antenna over steep obstructions (see the sibling aerial project).

---

## 9\. Evaluation Metrics (planned)

| Metric | How it will be measured |
| :---- | :---- |
| **RSSI (dBm) / SNR (dB)** | Logged per received packet at every hop from the Meshtastic API, and compared to the SF-specific demodulation floor (e.g. −20 dB at SF12). |
| **Packet Delivery Ratio (PDR)** | Client A sends N numbered messages at fixed intervals; PDR \= messages received at Client B / N. |
| **End-to-end latency per hop count** | Timestamped send/receive on both phones (time-synchronised); latency reported separately for 1, 2, 3 and 4 hops. |
| **Achieved range** | Maximum Client A–Client B GPS distance at which PDR stays ≥ 90 %, with and without active relay repositioning. |
| **Time to restore connectivity** | One client is moved out of range, or a relay car is switched off; we measure the time from the first lost packet until delivery resumes. |
| **Algebraic connectivity λ₂** | Computed offline from the logged link matrix to verify that λ₂ \> ε \> 0 over the experiment. |
| **Duty-cycle utilisation** | Cumulative ToA per node per hour (from packet counts and preset), compared to the BTK limit. |
| **Energy use of the cars** | Battery voltage/current logged over the experiment; total distance travelled from GNSS/odometry. |
| **Collision count** | Number of contacts with obstacles or other cars during repositioning. |

**Known measurement challenges.** Small position changes of half a wavelength (≈17 cm at 868 MHz) can cause large small-scale fading swings. RSSI/SNR must therefore be spatially and temporally filtered (averaged over several packets and positions) before the car acts on it. Idealised simulator path loss will also differ from field results because of foliage, ground reflection from low antennas and non-isotropic antenna patterns, so simulation results will be validated with field measurements.

---

## 10\. Conclusion

This review covered LoRa physical-layer trade-offs and Turkish regulatory limits, multi-hop LoRa meshes and Meshtastic's managed flooding, terrain-aware propagation models and Fresnel-zone effects, graph-theoretic connectivity maintenance for mobile robots, and related robot–LoRa systems. The gap is that LoRa mesh research mostly uses static nodes, while robot relay-positioning research ignores LoRa's low throughput, duty cycle and SF trade-offs. Next semester we will build three ESP32 \+ SX1262 relay cars running Meshtastic and implement the RSSI/SNR-threshold repositioning loop, first in a Python simulator and then in the field. We will evaluate them with PDR, latency per hop, achieved range, time to restore connectivity and energy use.

This review addressed four research questions:

* **RQ1:** LoRa supports long-range communication, but obstacles and low antenna height reduce reliability. Multi-hop relaying extends coverage while increasing latency, airtime and opportunities for packet loss.  
* **RQ2:** Robots can maintain connectivity by monitoring filtered RSSI/SNR and making short movements that improve weak links while preserving neighbouring connections.  
* **RQ3:** The proposed prototype uses three ESP32–SX1262 relay cars running Meshtastic, with motor drivers, local motion control and GNSS.  
* **RQ4:** The reviewed literature leaves a gap in ground robots that autonomously reposition under LoRa-specific constraints. Our project addresses this through a three-car prototype.

&nbsp;

---

## References

\[1\] A. W.-L. Wong, S. L. Goh, M. K. Hasan, and S. Fattah, "Multi-Hop and Mesh for LoRa Networks: Recent Advancements, Issues, and Recommended Applications," ACM Computing Surveys, vol. 56, no. 6, Art. no. 136, pp. 1–43, 2024\. doi: 10.1145/3638241

\[2\] T. G. Durand and M. J. Booysen, "Performance Evaluation of a Mesh-Topology LoRa Network," *Sensors*, vol. 25, no. 5, Art. no. 1602, 2025\. doi: 10.3390/s25051602

\[3\] G. A. Hernandez Ortiz, E. S. Quiroz Puentes, and J. de J. Rugeles, "Resilience Analysis in Off-Grid LoRa Mesh Networks: Evaluation of Meshtastic Profiles in Long-Range Propagation Scenarios," arXiv:2605.17063, 2026\. \[Online\]. Available: [https\://arxiv.org/abs/2605.17063](https://arxiv.org/abs/2605.17063)

\[4\] R. Garzon Andosilla and J. Rugeles, "A Meshtastic-based LoRa Mesh System for Smart Campus Applications: From Solar-Powered Sensing to Containerized Data Management," arXiv:2605.20379, 2026\. \[Online\]. Available: [https\://arxiv.org/abs/2605.20379](https://arxiv.org/abs/2605.20379)

\[5\] Meshtastic Project, "Meshtastic Documentation." \[Online\]. Available: [https\://meshtastic.org/docs/](https://meshtastic.org/docs/) (accessed Nov. 16, 2026).

\[6\] V. K. Mehta and F. Arrichiello, "Connectivity maintenance by robotic Mobile Ad-hoc NETwork," arXiv:1312.2526, 2013\. \[Online\]. Available: [https\://arxiv.org/abs/1312.2526](https://arxiv.org/abs/1312.2526)

\[7\] M. M. Zavlanos, M. B. Egerstedt, and G. J. Pappas, "Graph-Theoretic Connectivity Control of Mobile Robot Networks," *Proceedings of the IEEE*, vol. 99, no. 9, pp. 1525–1540, Sep. 2011\. doi: 10.1109/JPROC.2011.2157884

\[8\] P. Ghosh, A. Gasparri, J. Jin, and B. Krishnamachari, "Robotic Wireless Sensor Networks," in *Mission-Oriented Sensor Networks and Systems: Art and Science, Vol. 2: Advances*, H. M. Ammari, Ed. Cham, Switzerland: Springer, 2019, pp. 545–595. doi: 10.1007/978-3-319-92384-0\_16 (preprint: arXiv:1705.05415)

\[9\] M. Schuresko and J. Cortés, "Distributed motion constraints for algebraic connectivity of robotic networks," in *Proc. 47th IEEE Conf. Decision and Control (CDC)*, Cancún, Mexico, 2008\.

\[10\] S. Choi, K. Lee, and S. Oh, "A Multi-Agent Coverage Algorithm with Connectivity Maintenance," in *Proc. IEEE Int. Conf. Multisensor Fusion and Integration for Intelligent Systems (MFI)*, Daegu, Korea, 2017, pp. 512–517. doi: 10.1109/MFI.2017.8170372

\[11\] M. Fiedler, "Algebraic connectivity of graphs," *Czechoslovak Mathematical Journal*, vol. 23, no. 98, pp. 298–305, 1973\.

\[12\] Y. Wang, L. Pan, Y. Qu, T. Wang, and N. Ayanian, "Connectivity Maintenance and Recovery for Multi-Robot Motion Planning" (v1 titled "Distributed Connectivity Maintenance and Recovery for Quadrotor Motion Planning"), arXiv:2510.03504, 2025\. \[Online\]. Available: [https\://arxiv.org/abs/2510.03504](https://arxiv.org/abs/2510.03504)

\[13\] J. Kim, P. Ladosz, and H. Oh, "Optimal communication relay positioning in mobile multi-node networks," *Robotics and Autonomous Systems*, vol. 129, Art. no. 103517, 2020\. doi: 10.1016/j.robot.2020.103517

\[14\] J. A. Azevedo and F. Mendonça, "A Critical Review of the Propagation Models Employed in LoRa Systems," *Sensors*, vol. 24, no. 12, Art. no. 3877, 2024\. doi: 10.3390/s24123877

\[15\] H. Linka, M. Rademacher, O. G. Aliu, and K. Jonas, "Path Loss Models for Low-Power Wide-Area Networks: Experimental Results using LoRa," in *Proc. 23rd ITG-Fachtagung Mobilkommunikation – Technologien und Anwendungen*, Osnabrück, Germany, May 2018\.

\[16\] M. Rademacher, H. Linka, T. Horstmann, and M. Henze, "Path Loss in Urban LoRa Networks: A Large-Scale Measurement Study," in *Proc. IEEE 94th Vehicular Technology Conf. (VTC2021-Fall)*, 2021\. doi: 10.1109/VTC2021-Fall52928.2021.9625531 (preprint: arXiv:2109.07768)

\[17\] Meshtastic Project, "Meshtastic Site Planner." \[Online\]. Available: [https\://meshtastic.org/docs/software/site-planner/](https://meshtastic.org/docs/software/site-planner/)

\[18\] T. S. Rappaport, *Wireless Communications: Principles and Practice*, 2nd ed. Upper Saddle River, NJ, USA: Prentice Hall, 2002\.

\[19\] OASIS, "MQTT Version 5.0," OASIS Standard, 2019\. \[Online\]. Available: [https\://mqtt.org/](https://mqtt.org/)

\[20\] Bilgi Teknolojileri ve İletişim Kurumu (BTK), "Frekans Tahsisinden Muaf Telsiz Cihaz ve Sistemleri — Teknik Ölçütler (Kısa Mesafe Erişimli Telsiz Cihazları)." \[Online\]. Available: [https\://www\.btk.gov.tr/uploads/pages/sinif1-teknik-olcut.pdf](https://www.btk.gov.tr/uploads/pages/sinif1-teknik-olcut.pdf)

\[21\] CEPT/ECC, "ERC Recommendation 70-03: Relating to the use of Short Range Devices (SRD)," ECO Documentation Database. \[Online\]. Available: [https\://docdb.cept.org/](https://docdb.cept.org/)

\[22\] D. P. Caniago et al., "Swarm Robot Communication Using ESP-NOW Mesh Protocol for Multi-Agent Coordination in Indoor Navigation," Journal Européen des Systèmes Automatisés (JESA), vol. 59, no. 5, pp. 1263–1274, 2026\. doi: 10.18280/jesa.590507

\[23\] V. S. Varadharajan, B. Adams, and G. Beltrame, "Failure-Tolerant Connectivity Maintenance for Robot Swarms," arXiv:1905.04771, 2019\. \[Online\]. Available: [https\://arxiv.org/abs/1905.04771](https://arxiv.org/abs/1905.04771)

\[24\] R. Iakovlev and A. Saveliev, "Approach to Implementation of Local Navigation of Mobile Robotic Systems in Agriculture with the Aid of Radio Modules," *Telfor Journal*, vol. 12, no. 2, pp. 92–97, 2020\. doi: 10.5937/telfor2002092I

\[25\] M. Naderi Soorki, H. Aghajari, S. Ahmadinabi, H. Bakhtiari Babadegani, C. Chaccour, and W. Saad, "Catch Me If You Can: Deep Meta-RL for Search-and-Rescue using LoRa UAV Networks," arXiv:2306.02911, 2023\. \[Online\]. Available: [https\://arxiv.org/abs/2306.02911](https://arxiv.org/abs/2306.02911)

\[26\] R. S. Sutton and A. G. Barto, *Reinforcement Learning: An Introduction*, 2nd ed. Cambridge, MA, USA: MIT Press, 2018\.

\[27\] RoboFlock Project, "RoboFlock Documentation." \[Online\]. Available: https\://roboflock-documentation.readthedocs.io/en/latest/&nbsp;