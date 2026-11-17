# Hardware Proposal
## Adaptive Autonomous Multi-Robot LoRa Relay Network for Remote Communication

**Çankaya University — Computer Engineering Department — CENG 407**  
**Revision date:** 17 November 2026  
**Scope:** Three mobile relay robots and two phone-connected endpoint nodes

## 1. Purpose and Selection Criteria

This proposal evaluates the hardware required to implement the three-car prototype described in the *Literature and Technology Review*, particularly Sections 7.1, 7.2 and 7.5. The system will relay short text messages between two phone users and reposition the robots using measured link quality. Each robot must support local motion control, LoRa packet forwarding, RSSI/SNR monitoring, position logging and battery monitoring.

Hardware selection prioritises firmware compatibility, electrical compatibility, measurable energy consumption and total integration cost. Manufacturer specifications are distinguished from proposed design targets and illustrative calculations. No communication range, operating time or local purchase price is presented as an experimentally verified result.

| Criterion | Selection requirement | Evidence required before final selection |
| --- | --- | --- |
| Mesh compatibility | Supported Meshtastic board and regional radio variant | Exact board revision and successful firmware installation |
| Local autonomy | Motion control operates without Wi-Fi or a laptop | Standalone movement and stop tests |
| Radio measurements | Per-packet RSSI/SNR and reception timestamps available | Logged packets from the selected API/firmware |
| Positioning | Outdoor position logging and short-distance motion estimation | GNSS logs and encoder calibration |
| Power integrity | Motor starts do not reset the radio or controller | Supply-voltage measurements under load |
| Procurement | Identifiable parts, replacement availability and documented cost | Dated supplier quotations including tax and delivery |

## 2. Proposed System Architecture

The complete communication path is:

**Phone A → BLE → Endpoint A → LoRa → Relay 1 → Relay 2 → Relay 3 → Endpoint B → BLE → Phone B.**

This requires **five LoRa nodes**, since ordinary phones do not contain LoRa transceivers. The longest intended chain has four radio links; firmware forwarding limits must accommodate all three intermediate relays.

Two controller arrangements are feasible:

| Arrangement | Advantages | Integration requirements |
| --- | --- | --- |
| One MCU per robot runs Meshtastic and robot control | Fewer boards and interconnections | Custom firmware integration, GPIO audit and verification that motor tasks do not delay radio processing |
| Meshtastic radio board plus a separate motion MCU | Separates motor timing from mesh operation; allows independent development | Additional board, power budget and a validated serial/protobuf connection |

**Proposed baseline:** begin with an ESP32-S3/SX1262 Meshtastic board and a separate motion controller on each car. This is an engineering recommendation for prototype integration, rather than a requirement imposed by the literature. A single-MCU design can follow once timing and firmware compatibility are demonstrated. Radio metadata reports the signal received from the immediate transmitting node; a packet's original sender must not automatically be treated as that RF neighbour.

## 3. Microcontroller Options

### 3.1 Quantitative Comparison

“ESP32” identifies a family rather than one processor. The original draft's ESP32-C3 example must therefore be distinguished from the classic ESP32 and ESP32-S3. Likewise, Pico W uses **RP2040**, while Pico 2 W uses **RP2350**. Specifications below are nominal hardware capabilities, not application benchmarks. [1–4]

| Candidate | CPU | Maximum clock | On-chip SRAM | Flash | Proposed role |
| --- | --- | --- | --- | --- | --- |
| Classic ESP32 | Dual-core Xtensa LX6 on common dual-core variants | 240 MHz | 520 KB | Board-dependent | Existing supported radio boards or motion controller |
| ESP32-C3 | Single-core 32-bit RISC-V | 160 MHz | 400 KB, including cache allocation | Module-dependent | Motion controller or custom radio integration |
| ESP32-S3 | Dual-core Xtensa LX7 | 240 MHz | 512 KB | Module-dependent; optional PSRAM | Preferred MCU in the integrated LoRa board |
| Raspberry Pi Pico W | Dual-core Arm Cortex-M0+ | 133 MHz | 264 KB | 2 MB onboard | Alternative motion controller |
| Raspberry Pi Pico 2 W | Two active Arm Cortex-M33 or two Hazard3 RISC-V cores | 150 MHz | 520 KB | 4 MB onboard | Motion controller with additional memory headroom |

All listed wireless candidates provide Wi-Fi and Bluetooth LE hardware, but application support depends on the firmware target. Hardware radio capability alone does not establish Meshtastic BLE support. Pico 2's Arm and RISC-V modes are alternatives; its processor options do not mean four cores can run simultaneously. [1–5]

### 3.2 Selection Rationale

**ESP32-S3:** preferred for the mesh subsystem because supported integrated ESP32-S3/SX1262 boards are available. Select a specific board rather than assembling a generic MCU and radio before confirming firmware support. [5,6]

**ESP32-C3:** remains a viable controller candidate. RISC-V instruction-set choice alone is not evidence of poor library support; peripheral drivers, firmware targets and available GPIOs determine suitability. Its single core requires workload testing if networking and motor control share the device. [1]

**Pico W:** provides less SRAM than the ESP32-C3, classic ESP32 and ESP32-S3. Its value as a motion controller is its peripheral support and separation from mesh processing, rather than a memory advantage. Wi-Fi is optional for that role; a non-wireless Pico may also be quoted. [2,3]

**Pico 2 W:** offers more SRAM than Pico W and secure-boot/OTP facilities. These protect device startup and provisioned secrets when configured appropriately; they do not by themselves provide encrypted messaging. Firmware support must be checked before using RP2350 as the primary mesh controller. Clock frequency alone cannot establish which platform performs best. [4,5]

## 4. Long-Range Communication Hardware

### 4.1 SX1262 and SX1276 Transceivers

| Parameter | SX1262 | SX1276 | Relevance |
| --- | --- | --- | --- |
| Advertised maximum conducted TX power | +22 dBm, approximately 158 mW | +20 dBm, 100 mW | Chip capability, not permitted deployment power |
| Advertised low RX current | 4.6 mA | 9.9 mA | Relevant to continuously listening relays |
| Advertised best sensitivity | Down to −148 dBm | Down to −148 dBm | Depends on modem settings; not a range guarantee |
| Host connection | SPI | SPI | Applies to a discrete transceiver/module |
| Proposed status | Preferred | Fallback for existing hardware | Use matching modem settings across the mesh |

Sources: Semtech product specifications. [7,8] These figures describe transceiver operating conditions; regulators, MCU activity, displays, GNSS and module RF circuitry add consumption. Sensitivity values must be compared at the same spreading factor, bandwidth and error-rate conditions. The best advertised sensitivity should not be used as the sensitivity of every Meshtastic preset.

Using the advertised RX figures, the SX1262 reduces radio receive current by approximately **54%** relative to the SX1276. At an assumed 3.3 V, the difference is approximately **17.5 mW**, or **0.14 Wh over eight hours**. This is an illustrative radio-only calculation. It does not imply a 54% reduction in total robot energy consumption.

### 4.2 Integrated Board Candidates

| Candidate | Relevant hardware | Selection considerations |
| --- | --- | --- |
| Heltec LoRa32 V3/V3.1 | ESP32-S3 and SX1262 | Documented Meshtastic target; choose the 863–870 MHz variant; external GNSS required for this design |
| LILYGO T-Beam S3-Core | ESP32-S3 and SX1262; GNSS-equipped T-Beam family | Compare the exact kit/revision, GNSS receiver, exposed interfaces and power arrangement |
| MCU board plus discrete SX1262 module | Independently selected controller and radio | Requires validated pin mapping, RF-switch/clock configuration and firmware target |
| Existing SX1276 Meshtastic board | Revision-dependent MCU and SX1276 | Acceptable fallback after confirming regional variant and firmware compatibility |

The first two are concrete implementations of the ESP32/Heltec/T-Beam options mentioned in the review. Meshtastic documents both families, but revisions must not be treated as interchangeable. [5,6] Obtain the schematic before reserving pins for motors or sensors.

### 4.3 Band and Antenna

The proposed baseline uses an **868 MHz-class module and an antenna matched to its operating band**, consistent with the review. Final frequency, bandwidth, transmit power and airtime settings must be checked against the applicable BTK technical criteria before field operation. This proposal does not adopt the transceiver's maximum TX rating as an operating setting.

| Nominal frequency | Calculated free-space quarter wavelength | Hardware implication |
| --- | --- | --- |
| 433 MHz | 17.3 cm | Longer reference whip |
| 868 MHz | 8.6 cm | More compact reference whip |

Lengths are calculated using **L = c/(4f)**. Actual antenna dimensions depend on construction and tuning. Use a vertical omnidirectional antenna on a mechanically stable mast, with consistent mounting height across the three cars. Record antenna model, gain, cable loss and height in every field trial. The antenna must be clear of motor wiring and large conductive obstructions as far as the chassis permits. Range remains a field-test result because terrain, ground reflections and antenna installation affect it.

## 5. Chassis, Motors and Motor Drivers

### 5.1 Drive Platform

| Option | Advantages for this prototype | Constraints |
| --- | --- | --- |
| 2WD differential drive with caster | Two motor channels; straightforward wheel odometry | Caster performance and traction depend on the surface |
| 4WD skid-steer chassis | Four driven wheels; candidate for uneven surfaces | Higher motor count, turning losses and current demand |

**Proposed baseline:** three identical 2WD chassis for flat-to-moderate terrain, with two geared DC motors and encoders per car. Record motor rated voltage, stall current, wheel diameter, gear ratio, encoder counts per wheel revolution, loaded mass and ground clearance. Select motors and gearing after a loaded driving test rather than relying on an unloaded speed specification.

### 5.2 Motor Driver

The review proposes **TB6612FNG** and identifies L298N as an alternative. The TB6612FNG provides two brushed-DC motor channels. Toshiba lists **1.2 A average and 3.2 A peak output current as absolute maximum ratings**; these are not guaranteed continuous operating currents for an arbitrary breakout board. [9]

Use the TB6612FNG only after checking the motor's startup/stall demand, supply voltage and the breakout's thermal capability. For 4WD, placing two motors on one channel requires checking their combined demand. If these checks fail, specify a higher-current MOSFET driver. An L298N module may support an initial bench demonstration if already available, but its suitability must be assessed through voltage-drop and temperature measurements rather than module advertising.

## 6. Positioning and Motion Sensors

| Hardware from the review | Data provided | Proposed use | Limitation |
| --- | --- | --- | --- |
| u-blox NEO-M8N | GNSS position; manufacturer specifies 2.5 m autonomous horizontal accuracy under stated CEP conditions | Outdoor position logs and return toward previously successful areas | Not sufficient alone for centimetre-scale movement or obstacle avoidance |
| Bosch BNO055 | 9-axis sensing and onboard orientation fusion | Candidate for fused orientation if available | Bosch marks it as not recommended for new designs |
| TDK/InvenSense MPU-6050 | 6-axis accelerometer/gyroscope | Relative motion and turn estimation | No magnetometer; yaw estimation drifts |
| Wheel encoders | Left/right wheel rotation | Short movements, speed feedback and odometry | Slip and wheel calibration introduce error |

Sources: u-blox, Bosch and TDK. [10–13] GNSS accuracy is a statistical specification under test conditions, not a maximum field error. BNO055 magnetometer-based heading also needs testing near motors and chassis metal.

**Proposed baseline:** GNSS and encoders on each car, with the IMU selected after availability and heading tests. Include a front distance sensor and contact bumper as additions to the review's hardware list. Their exact models remain open; measure detection distance, stopping distance and outdoor behaviour before selecting them. GNSS and IMU data do not replace local obstacle sensing.

For encoder sizing, **distance per count = π × wheel diameter / counts per wheel revolution**. An illustrative 65 mm wheel with 360 effective counts per wheel revolution gives approximately **0.57 mm per count**. This is nominal resolution, not positioning accuracy; wheel slip may dominate the error.

## 7. Power Supply and Energy Budget

The review proposes a **2S Li-ion pack** with separate regulation for motors and electronics. For conventional 4.2 V-per-cell chemistry, this corresponds to approximately **7.4 V nominal and 8.4 V fully charged**. Match the battery, protection circuit and charger to the selected cell chemistry.

| Power branch | Proposed implementation | Sizing evidence |
| --- | --- | --- |
| Motors | Direct battery feed only if motor voltage permits; otherwise regulated motor rail | Startup/stall demand and driver temperature |
| Electronics | Buck-regulated board input; regulated 3.3 V where required | Peak load, regulator efficiency and voltage ripple |
| Battery monitoring | Pack voltage measurement and current sensor in the pack supply path | Calibration and sufficient current range |
| Protection and charging | Protected pack/BMS, fuse, switch and matching 2S charger | Battery and connector ratings |

A development board's onboard single-cell charger must not be connected to a 2S pack. Use the board's specified regulated input. Separate high-current motor wiring from sensor/RF wiring and provide a common signal ground with suitable decoupling.

**Illustrative runtime estimate — assumptions, not measured performance:**

| Quantity | Assumed value |
| --- | --- |
| Battery capacity | 2.2 Ah at 7.4 V nominal |
| Nominal stored energy | 16.3 Wh |
| Usable-energy allowance | 80%, giving approximately 13.0 Wh |
| Electronics draw at the battery | 1.0 W |
| Average motor-branch draw while moving | 6.0 W |
| Fraction of time moving | 25% |
| Estimated average battery power | 1.0 + 0.25 × 6.0 = 2.5 W |
| Estimated runtime | 13.0 / 2.5 = approximately 5.2 hours |

The same assumptions give approximately 13 hours while stationary and 1.9 hours when continuously moving. These examples show why movement duration must be measured alongside radio consumption. Replace all assumed loads with battery-side measurements from the assembled car.

## 8. Preliminary Bill of Materials

Quantities assume separate radio and motion controllers, three 2WD robots and two phone endpoints. This is a quantity baseline; final part numbers and costs require quotations.

| Item | Per car | Three cars | Endpoint/shared requirement | Total baseline |
| --- | --- | --- | --- | --- |
| ESP32-S3/SX1262 radio board | 1 | 3 | 2 endpoint boards | 5 |
| Matched LoRa antenna and required pigtail | 1 set | 3 sets | 2 endpoint sets | 5 sets |
| Motion-controller board | 1 | 3 | — | 3 |
| 2WD chassis with two encoder-equipped motors | 1 set | 3 sets | — | 3 sets |
| Dual-channel motor driver | 1 | 3 | — | 3 |
| GNSS module and antenna | 1 set | 3 sets | — | 3 sets, fewer if integrated |
| IMU breakout, model pending | 1 | 3 | — | 3 |
| Front distance sensor and contact bumper | 1 set | 3 sets | — | 3 sets |
| Protected 2S battery pack | 1 | 3 | Separate endpoint power | 3 plus endpoint supplies |
| Electronics regulator, monitoring and wiring | 1 set | 3 sets | Endpoint USB/power leads | 3 sets plus endpoint leads |
| Mast, enclosure, mounts, fuse and switch | 1 set | 3 sets | Endpoint enclosures as needed | 3 robot sets plus endpoint hardware |
| Matching 2S charger | — | — | At least 1 shared unit | 1 minimum |
| Laptop for logging | — | — | 1 existing unit assumed | No purchase assumed |

Do not count an integrated GNSS receiver twice. A 4WD substitution changes motor and driver quantities. Endpoint batteries are separate from robot battery packs. A spare radio board and spare motor driver are recommended additions, outside the baseline.

For each quote, record **exact SKU/revision, quantity, unit price in TRY, VAT status, shipping, stock status and quote date**. The original proposal identifies Robo90 and Robolink Market as local supplier candidates. Their earlier stock notes are not treated as current availability. [14]

**Total procurement cost = Σ(quantity × quoted unit price) + taxes not included + delivery + spares.** No current TRY total is asserted without quotations.

## 9. Validation and Final Selection

| Test | Measurement | Proposed acceptance criterion |
| --- | --- | --- |
| Firmware/API | Firmware version, phone pairing and serial packet logs | Both endpoints exchange messages and all cars expose usable reception metadata |
| Mesh forwarding | Numbered packets over the intended four-link chain | At least 90% end-to-end delivery at a documented test spacing, consistent with the review's target |
| Power integrity | Minimum rail voltage and reset count during motor starts | Rails remain within component limits; zero unintended resets during a proposed 30-minute mixed-operation test |
| Motion control | Encoder distance, turn error and stopping distance | Repeatable short moves; obstacle stopping distance remains within measured sensor coverage |
| RF installation | PDR, RSSI/SNR and latency with motors stopped and running | Motor interference quantified; installation revised if reliability falls below the agreed target |
| Energy | Wh consumed stationary, moving and repositioning | Runtime estimate updated using measured loads and usable battery capacity |
| Repositioning | Delivery, recovery time, distance moved and energy | Compare static and mobile relays under the same documented scenario |

Measurements should retain packet counts, test duration, payload size, antenna height, modem settings and trial conditions. Lost packets do not provide RSSI/SNR, so received-packet signal statistics must be reported alongside delivery ratio and data age. Before a fleet purchase, validate one car and two endpoint nodes, then replicate the proven hardware configuration.

## 10. Recommended Configuration

The proposed first prototype uses **three identical 2WD cars**, each carrying an **ESP32-S3/SX1262 radio board**, a separate motion MCU, a driver sized to the selected motors, GNSS, wheel encoders, local obstacle sensing and a protected 2S battery with regulated electronics power. Two additional BLE-capable LoRa nodes connect the phones to the mesh. The preferred radio is SX1262; SX1276 remains a fallback for existing hardware. Pico W and Pico 2 W remain controller alternatives, with selection based on firmware integration, measured resource use and quotations.

This configuration follows the review's ESP32–SX1262 baseline while making endpoint hardware, sensing limitations, power assumptions and procurement quantities explicit. Final commitment depends on the single-car integration tests and dated supplier quotations.

## References

Manufacturer and project documentation checked on 17 November 2026. Reference numbers are local to this proposal.

[1] Espressif Systems, [ESP32-C3 Datasheet](https://documentation.espressif.com/esp32-c3_datasheet_en.html).

[2] Espressif Systems, [Chip Series Comparison](https://docs.espressif.com/projects/esp-idf/en/v5.0.2/esp32/hw-reference/chip-series-comparison.html).

[3] Raspberry Pi, [Raspberry Pi Pico specifications](https://www.raspberrypi.com/products/raspberry-pi-pico/).

[4] Raspberry Pi, [Pico microcontroller boards](https://www.raspberrypi.com/documentation/microcontrollers/pico-series.html).

[5] Meshtastic Project, [Supported Hardware Overview](https://meshtastic.org/docs/hardware/devices/).

[6] Meshtastic Project, [Heltec LoRa 32 hardware documentation](https://meshtastic.org/docs/hardware/devices/heltec-automation/lora32/).

[7] Semtech, [SX1262 product specifications](https://www.semtech.com/products/wireless-rf/lora-connect/sx1262).

[8] Semtech, [SX1276 product specifications](https://www.semtech.com/products/wireless-rf/lora-connect/sx1276).

[9] Toshiba, [TB6612FNG product specifications and datasheet](https://toshiba.semicon-storage.com/eu/semiconductor/product/general-purpose-logic-ics/detail.TB6612FNG.html).

[10] u-blox, [NEO-M8 Data Sheet](https://content.u-blox.com/sites/default/files/NEO-M8_DataSheet_%28UBX-13003366%29.pdf).

[11] Bosch Sensortec, [BNO055 product status](https://www.bosch-sensortec.com/en/products/smart-sensor-systems/bno055).

[12] Bosch Sensortec, [BNO055 Datasheet](https://www.bosch-sensortec.com/media/boschsensortec/downloads/datasheets/bst-bno055-ds000.pdf).

[13] TDK, [MPU-6050 product information](https://product.tdk.com/en/search/sensor/mortion-inertial/imu/info?part_no=MPU-6050).

[14] Local supplier candidates retained from the original proposal: [Robo90 ESP32 search](https://www.robo90.com/arama?q=esp32), [Robolink Market ESP32 search](https://www.robolinkmarket.com/arama?q=esp32), [Pico W listing](https://www.robolinkmarket.com/raspberry-pi-pico-w), and [Pico 2 W listing](https://www.robolinkmarket.com/raspberry-pi-pico-2-w-header-baglantili). Prices and stock have not been reverified.

[15] Project document, *Literature and Technology Review: Adaptive Autonomous Multi-Robot LoRa Relay Network for Remote Communication*, supplied with this proposal; Sections 2, 5, 7 and 9. The review identifies [BTK technical criteria](https://www.btk.gov.tr/uploads/pages/sinif1-teknik-olcut.pdf) as the regulatory source; the applicable revision must be checked before field operation.
