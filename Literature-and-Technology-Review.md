# ÇANKAYA UNIVERSITY

**COMPUTER ENGINEERING DEPARTMENT** **CENG 407 — 2026/2027 — LITERATURE AND TECHNOLOGY REVIEW**

**Adaptive Autonomous Multi-Robot LoRa Relay Network for Remote Communication**

---

## Abstract

Reliable communication is hard to establish in remote, disaster-stricken or infrastructure-less areas where there is no cellular coverage. LoRa radio offers long range at very low power, but its links degrade sharply with non-line-of-sight (NLOS) obstacles, terrain and distance. This project uses three low-cost autonomous ground robots ("relay cars") that carry LoRa transceivers, monitor link quality (RSSI and SNR) and reposition themselves to keep a multi-hop LoRa mesh connected between two remote clients. This review covers LoRa physical-layer fundamentals and Turkish regulatory limits, multi-hop LoRa mesh networking with Meshtastic, RF propagation and site-planning models, graph-theoretic connectivity maintenance for mobile robots, related robot-plus-LoRa systems, and the hardware/software building blocks for a 3-car prototype. We conclude that existing work studies either LoRa meshes with static nodes or robot relay positioning without LoRa-specific constraints. An RSSI/SNR-driven repositioning loop on a LoRa mesh is the gap this project targets.

---

## 1\. Introduction

Modern field operations, from wilderness search and rescue (SAR) to post-disaster recovery and subterranean exploration, often take place where there is no cellular coverage or fixed network infrastructure. A static wireless sensor network is often impractical in these settings because clients move unpredictably and terrain geometry is complex. Combining mobile robotics with low-power wide-area network (LPWAN) technology offers a resilient alternative: an **Adaptive Autonomous Multi-Robot LoRa Relay Network**.

The system deploys autonomous ground vehicles equipped with LoRa transceivers. Each vehicle monitors link quality, measured as the Received Signal Strength Indicator (RSSI) and the Signal-to-Noise Ratio (SNR), and adjusts its position to bridge communication gaps between stationary or mobile client nodes. In our prototype, the clients are two phones that exchange text messages through the relay cars.

The review draws on four domains: (1) multi-hop and mesh LoRa networks \[1\]–\[5\]; (2) robotic connectivity maintenance with algebraic graph theory \[6\]–\[13\]; (3) terrain-aware RF propagation and site planning \[14\]–\[18\]; and (4) lightweight telemetry middleware (MQTT) \[19\].

**Research questions.** This review addresses the following questions:

- **RQ1.** What does the literature say about the achievable range and reliability of multi-hop LoRa links, and how do they degrade with obstacles and hop count?  
- **RQ2.** How can mobile robots decide where to stand so that the network stays connected (relay positioning / connectivity maintenance)?  
- **RQ3.** Which hardware and software building blocks are appropriate for a 3-car prototype?  
- **RQ4.** What is not solved yet, and where does our project fit?

---

## 2\. LoRa Fundamentals

**Chirp spread spectrum and radio parameters.** LoRa is a proprietary physical-layer (PHY) modulation based on Chirp Spread Spectrum (CSS). Its high sensitivity and robustness against Doppler shift and multipath fading are what make long-range, low-power links possible. Three parameters define the range-versus-data-rate trade-off \[1\]. The **spreading factor** SF ∈ {7, …, 12} increases range and noise immunity, but each step roughly doubles the Time-on-Air (ToA) and halves the data rate. The **bandwidth** BW (typically 125, 250 or 500 kHz) shortens ToA as it widens, at the cost of receiver sensitivity. The **coding rate** CR (4/5 to 4/8) adds forward error correction (FEC) overhead against burst interference. In a dense relay network a high SF is costly: the longer ToA increases the probability of packet collisions and uses up the duty-cycle budget faster.

**Link metrics: RSSI and SNR.** RSSI (in dBm) is the received signal power, and SNR (in dB) is the ratio of signal to noise floor. Because of its spread-spectrum processing gain, LoRa can demodulate below the noise floor, down to about −7.5 dB SNR at SF7 and −20 dB at SF12. SNR is therefore a direct measure of the remaining *link margin* for a given SF. We use RSSI and SNR as the feedback signal for repositioning for three reasons. They are reported for free with every received packet by SX126x/SX127x transceivers and by Meshtastic. They need no extra sensors or infrastructure. And they reflect the actual channel, including obstacles and terrain, rather than an idealised distance-based model \[14\], \[16\].

**Regulatory limits in Türkiye.** Licence-exempt LoRa operation in Türkiye falls under BTK's *Regulation on Radio Equipment and Systems Exempt from Frequency Allocation* (*Frekans Tahsisinden Muaf Telsiz Cihaz ve Sistemleri Hakkında Yönetmelik*, 2018). That regulation replaced the 2012 Short Range Device (KET) regulation, and the technical limits are set out in BTK's technical criteria tables \[20\]. For general-purpose short-range devices in the **863–870 MHz** band, the limit is **25 mW e.r.p.** with a **≤0.1 % duty cycle**, which may be raised to **1 %** if operation is restricted to 865–868 MHz \[20\]. The **433.05–434.79 MHz** band is harmonised under CEPT ERC/REC 70-03 at **10 mW e.r.p.** with a **≤10 % duty cycle** \[21\]. Duty cycle is defined as the fraction of an observation window (by default one hour) during which the transmitter is active \[20\]. At 1 %, a node may transmit for only 36 s per hour. This severely limits how much robot-coordination traffic can share the channel with client messages.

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

**Path loss models.** Azevedo and Mendonça classify the propagation models used for LoRa into **empirical** (log-distance, Okumura–Hata, COST-231), **site-specific/deterministic** (ray tracing, terrain-based) and **theoretical** (free-space, two-ray) models. The log-distance model is the usual starting point \[14\]:

```
PL(d) = PL(d₀) + 10 · n · log₁₀(d / d₀) + X_σ
```

where n is the path-loss exponent (n \= 2 in free space, typically 2.7–4 in built-up or vegetated areas) and X\_σ is zero-mean Gaussian shadowing.

**Measurement studies.** Linka et al. ran an extensive measurement campaign in a semi-urban area in Germany and evaluated the Longley-Rice Irregular Terrain Model (ITM), which uses real elevation data. They showed that terrain data improves path-loss prediction \[15\]. Rademacher et al. carried out a large-scale urban study using sensors mounted on garbage trucks, covering about 200 km² over 230 days with more than 112,000 samples. They found that the log-distance model and other empirical models give reasonable estimates, and they published new log-distance coefficients for urban LoRa \[16\].

**Meshtastic Site Planner.** The Meshtastic Site Planner applies ITM/Longley-Rice together with SPLAT\! and SRTM digital elevation data to predict coverage over real terrain \[17\]. It is useful for estimating, before deployment, where relay positions are likely to have good coverage.

**Fresnel zone and antenna height.** Free line-of-sight is not enough on its own. Obstacles that intrude into the **first Fresnel zone** cause diffraction loss and phase-cancelling reflections. The radius at a point at distances d₁ and d₂ from the two ends of a link is \[18\]:

```
F₁ = √( λ · d₁ · d₂ / (d₁ + d₂) )
```

At 868 MHz (λ ≈ 0.345 m) and the midpoint of a 1 km link, F₁ ≈ 9.3 m. The usual design rule is to keep at least 60 % of this radius clear (≈5.6 m). A car-mounted antenna 20–30 cm above the ground is therefore always deeply inside the Fresnel zone, and ground reflection and near-ground losses dominate. This is why low-mounted LoRa nodes reach much shorter ranges than elevated ones.

**Why this matters for us.** NLOS obstacles, terrain elevation and low antenna height are exactly what the relay cars must compensate for. A car cannot raise its antenna by metres, but it *can* move to a point with better Fresnel clearance, such as a small rise, a clearing or a corner with line of sight to both neighbours. It can also shorten the link it is responsible for, which reduces path loss by 10 · n · log₁₀(d). Propagation models tell us *where* such points are likely to be. Online RSSI/SNR measurements tell the car whether it has actually found one.

---

## 5\. Mobile Relays and Connectivity Maintenance

**Graph model.** Following Mehta and Arrichiello \[6\] and Zavlanos et al. \[7\], the robots and clients form an undirected, dynamic graph G \= (V, E). Vertices are nodes at positions pᵢ ∈ ℝ², and edges are usable LoRa links with weights aᵢⱼ derived from distance or signal quality. With the weighted adjacency matrix A and degree matrix D \= diag(dᵢ), the graph Laplacian is L \= D − A. Its eigenvalues satisfy 0 \= λ₁ ≤ λ₂ ≤ … ≤ λ\_N. The second-smallest eigenvalue λ₂ is the **algebraic connectivity** (Fiedler value) \[11\]. The graph is connected, meaning a multi-hop path exists between every pair of nodes, **if and only if λ₂ \> 0**. A larger λ₂ means a more robust network \[7\], \[8\].

**Gradient-based control.** Mehta and Arrichiello show that each robot can move along the gradient of λ₂ with respect to its own position \[6\]:

```
uᵢ = ∂λ₂/∂pᵢ = Σ_{j ∈ Nᵢ} (∂aᵢⱼ/∂pᵢ) · (v₂,ᵢ − v₂,ⱼ)²
```

Here v₂ is the Fiedler eigenvector. Ascending this gradient strengthens the weakest links and prevents partitioning. Connectivity maintenance can be combined with obstacle avoidance and mission tracking through null-space behavioural control or artificial potential fields \[6\].

**Local vs. global, centralised vs. distributed.** *Local* methods keep every existing edge alive, which is simple but overly restrictive. *Global* methods only require λ₂ \> 0, so individual links may break \[7\], \[12\]. Zavlanos et al. survey centralised and distributed algorithms for maintaining and increasing connectivity, ranging from convex optimisation to subgradient methods \[7\]. Schuresko and Cortés derive distributed motion constraints that preserve algebraic connectivity \[9\]. Choi, Lee and Oh show that λ₂ can be maximised by minimising a weighted sum of inter-agent distances, which avoids expensive semidefinite optimisation \[10\].

**Relay positioning with communication-quality prediction.** Kim, Ladosz and Oh address optimal relay positioning in mobile multi-node networks. They predict communication quality and evaluate positions with network-level metrics, in an indoor multi-agent setting \[13\].

**Recovery after failure.** Wang et al. propose a distributed MPC–CLF–CBF framework that maintains connectivity with control barrier functions. It uses control Lyapunov functions to *recover* connectivity from initially disconnected configurations or temporary losses, validated on Crazyflie quadrotors \[12\]. Varadharajan, Adams and Beltrame study failure-tolerant connectivity maintenance for robot swarms, so that the network survives the loss of individual robots \[23\].

**Our simplification.** The full methods above are designed for large teams in which no single robot can see the whole graph. With only **three cars and two clients (N \= 5\)**, the topology is effectively a chain (Client A → Car 1 → Car 2 → Car 3 → Client B) or a small mesh. Connectivity can be checked directly by testing whether every link's SNR margin is above the demodulation threshold for the current SF, without computing eigenvectors. We therefore use an **RSSI/SNR-threshold-driven repositioning rule** as our baseline:

1. Each car tracks a filtered (moving-average) RSSI/SNR to its upstream and downstream neighbours.  
2. If a link's SNR falls below a margin threshold (e.g. 5 dB above the SF demodulation floor), the car on that link moves toward the weaker neighbour.  
3. If both links are healthy, the car holds its position to save energy.  
4. Moves are short and followed by re-measurement, because of small-scale fading (Section 9).

This rule is a defensible baseline for three reasons. For small N, keeping every edge alive is equivalent to λ₂ \> 0, so it is a special case of local connectivity maintenance \[7\]. Measured SNR includes obstacle and terrain effects that a disk or distance model ignores \[15\], \[16\]. And it needs no exchange of positions or eigenvectors over the scarce LoRa channel (Section 2). The λ₂ gradient method \[6\] remains the natural extension if the fleet grows.

---

## 6\. Related Robot \+ LoRa Systems

| Work | Platform | Radio / protocol | Positioning method | Evaluation | Limitation |
| :---- | :---- | :---- | :---- | :---- | :---- |
| Iakovlev & Saveliev, Telfor J. 2020 \[24\] | Agricultural mobile robotic platforms \+ UAV swarm carrying radio modules | LoRa mesh | Localisation from signal-level analysis over a mesh of UAV-borne radio modules | Position error ≈8–17 m; average platform position deflection ≈16–57 m | Uses the mesh for *navigation/localisation*, not to relay client traffic; accuracy at tens-of-metres level |
| Naderi Soorki et al., arXiv 2306.02911 \[25\] | UAV as flying LoRa gateway | LoRa | RSSI-based, deep meta-RL trajectory control (POMDP) | Number of SAR time slots (141 → 50 with meta-RL vs. deep RL); trajectory deviation from optimum (619 m vs. 1930 m) | Aerial, single gateway; needs heavy learning and training data; not a multi-hop ground relay chain |
| Caniago et al. \[22\] | Small swarm robots, indoor | ESP-NOW mesh | Formation control | PDR, latency, RSSI, formation stability for 3/5/7 robots | Short range, indoor only; LoRa explicitly rejected for real-time coordination |
| Kim, Ladosz & Oh, RAS 2020 \[13\] | Multi-agent (indoor) | Generic radio model | Optimal relay positioning with communication-quality prediction | Network communication-quality metrics | Not LoRa-specific; ignores duty cycle, SF and low throughput |
| Wang et al., arXiv 2510.03504 \[12\] | Quadrotors (Crazyflie) | Generic (proximity-based) | MPC–CLF–CBF, connectivity maintenance and recovery | Success rate, makespan, recovery in simulation \+ 4-drone experiment | Distance-based link model; not LoRa; aerial platform |
| Meshtastic ground-robot deployments (e.g. RoboFlock) | Ground robot | Meshtastic | GPS waypoints | Field use | Robot is a mesh *user*; no autonomous relay repositioning |
| **Ours** | **3 low-cost ground cars \+ 2 phone clients** | **LoRa mesh (Meshtastic)** | **RSSI/SNR-threshold-driven repositioning** | **PDR, RSSI/SNR, latency per hop, range, time to restore connectivity, energy (Section 9\)** | **Small scale; flat-to-moderate terrain** |

**Sibling project.** The *Autonomous Aerial LoRa Relay System with Offline Ground Control* in our organisation tackles the same problem from the air. Aerial relays get height and Fresnel clearance cheaply and can cross obstacles. Ground relays have much longer endurance, lower cost and simpler regulatory and safety constraints, but they are bound by terrain and low antenna height. The two approaches are complementary, which points toward heterogeneous UAV–UGV relay teams (Section 8).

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

**Choice: SX1262 at 868 MHz.** The SX1262 draws about half the receive current, which matters because a relay listens almost continuously. It is also the transceiver used on current Meshtastic boards. The **868 MHz** band (Meshtastic `EU_868` region) has a less congested channel and smaller antennas (a quarter-wave whip is ≈8.6 cm, versus ≈17 cm at 433 MHz). 433 MHz offers somewhat better diffraction around obstacles and a looser 10 % duty cycle \[21\], but needs larger antennas. In Türkiye we must stay within the 863–870 MHz limits (25 mW e.r.p.; 0.1 %, or 1 % within 865–868 MHz) \[20\]. Note that Meshtastic's `EU_868` default frequency (869.525 MHz) lies in a sub-band that should be checked against BTK's table, and the transmit power should be capped in firmware. **Antenna:** a vertical, omnidirectional quarter-wave or ½-wave whip, mounted as high on the car as is mechanically safe (on a mast), to reduce Fresnel-zone blockage (Section 4).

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
- **Obstacle sensing:** **VL53L1X** time-of-flight or HC-SR04 ultrasonic sensors (front and corners) for reactive obstacle avoidance.  
- **Power:** 2S Li-ion pack with separate regulation for motors and electronics. Propulsion uses far more energy than LoRa transmission, so movement must be minimised.

### 7.6 Simulation

Before field tests, we will build a lightweight **Python simulator**. Nodes move on a 2-D map, link quality is computed with the log-distance model (with urban/vegetation coefficients from \[16\]) plus Gaussian shadowing, and the repositioning rule from Section 5 is evaluated against λ₂ and per-link SNR. ITM-based coverage maps from the Meshtastic Site Planner \[17\] can be imported for terrain-aware scenarios. ROS 2/Gazebo is an optional extension if time allows.

---

## 8\. Comparative Analysis, Research Gap and Contribution

### 8.1 Gap

The table in Section 6 supports the following claim. Existing work **either** studies LoRa meshes with static or human-carried nodes \[2\]–\[4\], **or** studies robot relay positioning and connectivity maintenance with generic, distance-based radio models that ignore LoRa-specific constraints such as very low throughput, duty-cycle limits and the SF range/airtime trade-off \[6\], \[7\], \[12\], \[13\]. The work closest to ours that uses LoRa uses the mesh for robot *localisation* \[24\], or uses a *single aerial* gateway controlled by deep meta-RL \[25\]. Neither uses a chain of ground relays that reposition themselves to carry client traffic.

### 8.2 Contribution

An **RSSI/SNR-driven repositioning loop for three low-cost ground cars on a Meshtastic LoRa mesh**. The cars make decisions locally from measured link quality, keep coordination traffic off the scarce LoRa channel, and keep two phone clients connected over multiple hops. The system is evaluated with both network and mobility metrics.

### 8.3 Scope and Non-goals

The prototype will **not**:

- prove optimality or scalability for large fleets (we use a threshold rule, not a full λ₂ optimiser);  
- operate on rough or steep terrain (the cars are low-cost on-road/off-road toys);  
- provide real-time video or high-bandwidth data (LoRa throughput forbids it);  
- learn policies with RL/MARL (left as future work);  
- certify regulatory compliance beyond configuring power and duty cycle within BTK limits.

### 8.4 Future directions

- **Joint radio and motion adaptation:** adapt SF/BW/TX power first, and move only when link adaptation is no longer enough.  
- **Learning-based positioning:** decentralised MARL trained in RF-aware simulators for highly non-linear environments.  
- **Heterogeneous UAV–UGV relay teams:** ground cars for endurance, with drones briefly lifting an antenna over steep obstructions (see the sibling aerial project).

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

---

## References

\[1\] A. W.-L. Wong and S. L. Goh, "Multi-Hop and Mesh for LoRa Networks: Recent Advancements, Issues, and Recommended Applications," *ACM Computing Surveys*, vol. 56, no. 6, pp. 1–37, 2024\. doi: 10.1145/3638241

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

\[12\] Y. Wang, Y. Qu, T. Wang, L. Pan, and N. Ayanian, "Connectivity Maintenance and Recovery for Multi-Robot Motion Planning" (v1 titled "Distributed Connectivity Maintenance and Recovery for Quadrotor Motion Planning"), arXiv:2510.03504, 2025\. \[Online\]. Available: [https\://arxiv.org/abs/2510.03504](https://arxiv.org/abs/2510.03504)

\[13\] J. Kim, P. Ladosz, and H. Oh, "Optimal communication relay positioning in mobile multi-node networks," *Robotics and Autonomous Systems*, vol. 129, Art. no. 103517, 2020\. doi: 10.1016/j.robot.2020.103517

\[14\] J. A. Azevedo and F. Mendonça, "A Critical Review of the Propagation Models Employed in LoRa Systems," *Sensors*, vol. 24, no. 12, Art. no. 3877, 2024\. doi: 10.3390/s24123877

\[15\] H. Linka, M. Rademacher, O. G. Aliu, and K. Jonas, "Path Loss Models for Low-Power Wide-Area Networks: Experimental Results using LoRa," in *Proc. 23rd ITG-Fachtagung Mobilkommunikation – Technologien und Anwendungen*, Osnabrück, Germany, May 2018\.

\[16\] M. Rademacher, H. Linka, T. Horstmann, and M. Henze, "Path Loss in Urban LoRa Networks: A Large-Scale Measurement Study," in *Proc. IEEE 94th Vehicular Technology Conf. (VTC2021-Fall)*, 2021\. doi: 10.1109/VTC2021-Fall52928.2021.9625531 (preprint: arXiv:2109.07768)

\[17\] Meshtastic Project, "Meshtastic Site Planner." \[Online\]. Available: [https\://meshtastic.org/docs/software/site-planner/](https://meshtastic.org/docs/software/site-planner/) (accessed Nov. 16, 2026).

\[18\] T. S. Rappaport, *Wireless Communications: Principles and Practice*, 2nd ed. Upper Saddle River, NJ, USA: Prentice Hall, 2002\.

\[19\] OASIS, "MQTT Version 5.0," OASIS Standard, 2019\. \[Online\]. Available: [https\://mqtt.org/](https://mqtt.org/)

\[20\] Bilgi Teknolojileri ve İletişim Kurumu (BTK), "Frekans Tahsisinden Muaf Telsiz Cihaz ve Sistemleri — Teknik Ölçütler (Kısa Mesafe Erişimli Telsiz Cihazları)." \[Online\]. Available: [https\://www\.btk.gov.tr/uploads/pages/sinif1-teknik-olcut.pdf](https://www.btk.gov.tr/uploads/pages/sinif1-teknik-olcut.pdf) (accessed Nov. 16, 2026).

\[21\] CEPT/ECC, "ERC Recommendation 70-03: Relating to the use of Short Range Devices (SRD)," ECO Documentation Database. \[Online\]. Available: [https\://docdb.cept.org/](https://docdb.cept.org/)

\[22\] D. P. Caniago, L. Hernando, R. D. Permatasari, M. A. Bora, et al., "Swarm Robot Communication Using ESP-NOW Mesh Protocol for Multi-Agent Coordination in Indoor Navigation," International Information and Engineering Technology Association (IIETA). \[Online\]. Available: [https\://iieta.org/node/23449](https://iieta.org/node/23449)

\[23\] V. S. Varadharajan, B. Adams, and G. Beltrame, "Failure-Tolerant Connectivity Maintenance for Robot Swarms," arXiv:1905.04771, 2019\. \[Online\]. Available: [https\://arxiv.org/abs/1905.04771](https://arxiv.org/abs/1905.04771)

\[24\] R. Iakovlev and A. Saveliev, "Approach to Implementation of Local Navigation of Mobile Robotic Systems in Agriculture with the Aid of Radio Modules," *Telfor Journal*, vol. 12, no. 2, pp. 92–97, 2020\. doi: 10.5937/telfor2002092I

\[25\] M. Naderi Soorki, H. Aghajari, S. Ahmadinabi, H. Bakhtiari Babadegani, C. Chaccour, and W. Saad, "Catch Me If You Can: Deep Meta-RL for Search-and-Rescue using LoRa UAV Networks," arXiv:2306.02911, 2023\. \[Online\]. Available: [https\://arxiv.org/abs/2306.02911](https://arxiv.org/abs/2306.02911)

\[26\] R. S. Sutton and A. G. Barto, *Reinforcement Learning: An Introduction*, 2nd ed. Cambridge, MA, USA: MIT Press, 2018\.