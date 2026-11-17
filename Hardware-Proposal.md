# Possible Hardware for the LoRa Relay Robots

The following hardware options cover processing, LoRa communication, mobility, positioning and power. They extend the components discussed in the *Literature and Technology Review*. Specifications describe individual devices; board revisions, firmware support and operating conditions affect how those capabilities can be used.

## Microcontrollers

### ESP32 Family

ESP32 boards can handle packet processing, sensor interfaces and local motor control, while Wi-Fi and Bluetooth LE provide connections to monitoring tools and phones. The family includes different processor architectures and memory capacities, so the exact model matters. [1,2]

| Specification | Classic ESP32¹ | ESP32-C3 | ESP32-S3 |
| --- | --- | --- | --- |
| Processor | Dual-core Xtensa LX6 | Single-core 32-bit RISC-V | Dual-core Xtensa LX7 |
| Maximum clock | 240 MHz | 160 MHz | 240 MHz |
| On-chip SRAM | 520 KB | 400 KB, including cache allocation | 512 KB |
| Flash | Module-dependent | Module-dependent | Module-dependent |
| Wireless hardware | Wi-Fi and Bluetooth/BLE | Wi-Fi and BLE | Wi-Fi and BLE |
| Possible application | Mesh node or motor controller | Compact controller or custom radio node | Integrated mesh node with additional processing tasks |

¹ Common dual-core variants; some classic ESP32 variants differ.

**Advantages:** ESP32-based LoRa boards are documented by Meshtastic, and integrated boards reduce the wiring needed between the microcontroller and radio. ESP-IDF and Arduino support provide options for sensor and motor-control development. [2,5]

**Limitations:** Available GPIOs depend on the board because the radio, display and other peripherals already occupy pins. Running mesh firmware and motor control on the same MCU requires firmware integration and attention to task timing. ESP32-C3's RISC-V architecture does not by itself establish whether a particular library or Meshtastic target is supported.

### Raspberry Pi Pico W

Pico W uses the **RP2040**, with two Arm Cortex-M0+ cores, a maximum clock of **133 MHz**, **264 KB SRAM** and **2 MB onboard flash**. Its wireless hardware provides Wi-Fi and Bluetooth. [3]

It can serve as a separate motor and sensor controller connected to a LoRa board over a serial interface. Its programmable I/O hardware is useful for peripheral interfacing, including encoder inputs. A non-wireless Pico is also an option when connectivity is handled entirely by another board.

**Advantages:** Documented C/C++ tools, flexible peripherals and a straightforward role as a dedicated motion controller.

**Limitations:** It has less SRAM than the ESP32 options above. A separate LoRa transceiver is required, and Meshtastic support must be checked for the exact board arrangement. Bluetooth hardware availability does not guarantee that the selected Meshtastic firmware provides a BLE phone connection. [3,5]

### Raspberry Pi Pico 2 W

Pico 2 W uses the **RP2350**, with two active Arm Cortex-M33 or two Hazard3 RISC-V cores at up to **150 MHz**, **520 KB SRAM** and **4 MB onboard flash**. The Arm and RISC-V configurations are alternatives, rather than four simultaneously active cores. [4]

Compared with Pico W, it offers approximately **97% more SRAM** and **twice the onboard flash**. It is a candidate for motion control with larger sensor buffers or more complex positioning logic.

**Advantages:** Additional memory, a choice of processor architecture, and secure-boot/OTP facilities for protecting firmware startup and provisioned secrets. [4]

**Limitations:** A separate LoRa radio is required. Secure boot does not itself encrypt messages, and firmware support should be confirmed before treating Pico 2 W as a complete Meshtastic node. Higher clock speed alone does not establish application performance.

## LoRa Transceivers and Integrated Boards

### SX1262 and SX1276

Both Semtech transceivers can provide the LoRa link used for short messages and low-rate telemetry. Their receive-current figures are particularly relevant because relay nodes spend substantial time listening. [6,7]

| Specification | SX1262 | SX1276 |
| --- | --- | --- |
| Maximum conducted TX power | +22 dBm, approximately 158 mW | +20 dBm, 100 mW |
| Advertised low RX current | 4.6 mA | 9.9 mA |
| Advertised best sensitivity | Down to −148 dBm | Down to −148 dBm |
| Host interface | SPI | SPI |
| Main advantage | Lower radio receive consumption | Useful where compatible hardware is already available |
| Main limitation | Module configuration and firmware must match | Higher receive consumption |

The advertised RX figures imply approximately **54% lower receive current** for SX1262. This comparison covers the radio, rather than the complete robot: the MCU, regulators, sensors and motors add their own consumption.

Sensitivity depends on spreading factor, bandwidth and other measurement conditions. The −148 dBm figure is a best-case specification, rather than a value applicable to every modem preset. Likewise, maximum chip TX power is a hardware capability; usable power depends on the operating band and applicable limits.

### Heltec LoRa32 and LILYGO T-Beam

Integrated boards combine the MCU, LoRa radio and supporting circuitry, reducing assembly work compared with separate modules. These are concrete examples of the Heltec and T-Beam families mentioned in the literature review. [5,8]

| Hardware option | Main components | Advantages | Limitations |
| --- | --- | --- | --- |
| Heltec LoRa32 V3/V3.1 | ESP32-S3, SX1262 and OLED display | Documented Meshtastic target; integrated radio and display | External GNSS required; peripheral pin allocation needs checking |
| LILYGO T-Beam S3-Core | ESP32-S3 and SX1262, within the GNSS-equipped T-Beam family | Can combine radio, processing and positioning in one board assembly | Exact kit, GNSS hardware and power arrangement depend on revision |
| MCU plus discrete SX1262 module | Independently selected controller and radio | Flexible component and connector choices | More wiring; pin mapping, RF-switch/clock configuration and firmware target must be compatible |
| Existing SX1276-based board | Board-dependent MCU and SX1276 | Can reuse available equipment | Higher radio RX consumption; revision and regional compatibility vary |

An integrated board can run alongside a dedicated motor MCU, or its MCU can also handle robot control through custom firmware. The first arrangement adds hardware but separates motion timing from mesh processing; the second reduces component count but increases software integration work.

## Antennas

The literature review considers **433 MHz and 868 MHz** hardware. Antennas and radio modules need to match the selected frequency band.

| Antenna option | Approximate reference length | Advantages | Limitations |
| --- | --- | --- | --- |
| 433 MHz quarter-wave whip | 17.3 cm | Omnidirectional coverage with vertical mounting | Longer antenna and greater mounting-space requirement |
| 868 MHz quarter-wave whip | 8.6 cm | More compact for a small robot | Performance remains sensitive to mounting and ground proximity |
| Half-wave whip | Depends on band and construction | Alternative omnidirectional installation | Larger assembly; feed and mounting requirements depend on design |

Quarter-wave values are calculated from **L = c/(4f)** and are reference dimensions, rather than guaranteed finished-antenna lengths. A mast can increase antenna height, while flexible mounting can reduce mechanical damage. Connector type, antenna gain, cable loss and separation from motors are relevant selection factors. Communication range cannot be inferred from antenna length or transceiver sensitivity alone.

## Chassis and Drive Motors

The review identifies **2WD and 4WD geared-DC-motor chassis** as practical options.

| Feature | 2WD differential drive with caster | 4WD skid-steer chassis |
| --- | --- | --- |
| Motor count | 2 | Usually 4 |
| Motor-control channels | 2 | 2 grouped channels or 4 individual channels |
| Main advantage | Simpler wiring and wheel odometry | Four driven wheels can improve traction on suitable surfaces |
| Main limitation | Caster and traction behaviour depend on terrain | Greater current demand and wheel slip during skid turns |
| Relevant use | Flat surfaces and controlled outdoor areas | Surfaces where additional driven wheels are useful |

Motor specifications worth comparing are **rated voltage, stall current, loaded speed, gear ratio and encoder availability**. Chassis comparisons should include payload, ground clearance, wheel diameter and space for the battery and antenna mast. A lightweight chassis may reduce propulsion demand, but must still support the electronics and battery securely.

## Motor Drivers

### TB6612FNG

TB6612FNG is a dual H-bridge driver for two brushed DC motors. Toshiba lists **1.2 A average output current** and **3.2 A peak output current** as absolute maximum ratings. These figures are limits, rather than guaranteed operating currents for every breakout board. [9]

**Advantages:** Two motor channels and support for direction control, braking and standby make it suitable for small differential-drive platforms.

**Limitations:** Suitability depends on motor startup/stall demand and board cooling. Connecting two motors to one channel on a 4WD chassis increases the combined current that channel must carry.

### L298N

L298N is another dual H-bridge option mentioned in the review. It can be considered when a module is already available or its electrical characteristics match the motors. Compared with a suitable MOSFET driver, its voltage drop and heat dissipation can reduce efficiency. Motor-terminal voltage and cooling requirements therefore matter alongside the module's advertised current rating. [15]

For either driver, **motor stall current and thermal performance** are more useful selection criteria than unloaded motor current.

## Positioning and Motion Sensors

### u-blox NEO-M8N GNSS

NEO-M8N provides outdoor position information for associating signal quality with location and returning toward previously successful relay positions. The manufacturer specifies **2.5 m autonomous horizontal accuracy under stated CEP conditions**. This is a statistical specification, rather than a maximum position error. [10]

**Advantages:** Absolute outdoor coordinates and position logs without wheel-odometry accumulation.

**Limitations:** Buildings, vegetation and antenna placement affect reception. Metre-scale accuracy is insufficient by itself for short repositioning steps or obstacle detection. An integrated GNSS-equipped LoRa board can avoid a separate receiver module.

### BNO055 and MPU-6050 IMUs

| Specification | Bosch BNO055 | TDK/InvenSense MPU-6050 |
| --- | --- | --- |
| Sensing | 9-axis: accelerometer, gyroscope and magnetometer | 6-axis: accelerometer and gyroscope |
| Orientation processing | Onboard sensor fusion | Orientation estimation requires suitable processing/software |
| Possible application | Fused orientation and heading | Relative motion and turn estimation |
| Main limitation | Magnetic interference and calibration; Bosch marks it as not recommended for new designs | No magnetometer; yaw estimates drift over time |

Sources: Bosch and TDK. [11–13] Both can complement wheel odometry. BNO055's additional magnetometer does not guarantee reliable heading near motors or ferrous chassis parts.

### Wheel Encoders

Encoders measure wheel rotation for speed feedback, travelled distance and relative turning. They complement GNSS during short movements.

**Nominal distance per count = π × wheel diameter / effective counts per wheel revolution.**

For example, a **65 mm wheel** with **360 effective counts per wheel revolution** gives approximately **0.57 mm per count**. This calculated resolution does not account for wheel slip, tyre deformation or calibration error. Encoder specifications should state whether counts refer to the motor shaft or wheel shaft and whether quadrature decoding is included.

## Batteries and Power Electronics

### 2S Li-ion Battery Pack

A 2S pack, as discussed in the review, connects two cell groups in series. With conventional 4.2 V-per-cell Li-ion chemistry, it provides approximately **7.4 V nominal** and **8.4 V fully charged**.

| Characteristic | Relevance |
| --- | --- |
| Capacity in Ah | Indicates charge capacity; comparisons also need voltage |
| Energy in Wh | Allows comparison across different pack voltages |
| Continuous and peak current ratings | Must cover motor demand and electronics |
| Protection circuit/BMS | Must suit the cell chemistry, series count and load |
| Mass and dimensions | Affect chassis payload and available space |

For illustration, **7.4 V × 2.2 Ah ≈ 16.3 Wh** nominal energy. Runtime depends on usable capacity, regulator losses and the proportion of time spent moving; capacity alone does not establish endurance.

### Regulators and Monitoring

| Hardware | Possible use | Selection considerations |
| --- | --- | --- |
| Buck converter | Supply electronics from the 2S pack | Input range must include full-charge voltage; output voltage, peak current and ripple must suit the load |
| Separate motor supply branch | Keep motor-current paths separate from sensitive electronics | Motor voltage rating, wiring resistance and decoupling |
| Voltage divider/ADC input | Estimate pack voltage | ADC input range and calibration |
| Current-monitoring module | Measure battery current and energy use | Current range, shunt loss and measurement resolution |
| Matching 2S charger | Charge the selected pack | Cell chemistry and charge voltage compatibility |

A board designed for a single-cell battery input cannot accept a 2S pack directly. The appropriate regulated input and charger depend on the exact development board and battery arrangement.

## References

[1] Espressif Systems, [ESP32-C3 Datasheet](https://documentation.espressif.com/esp32-c3_datasheet_en.html).

[2] Espressif Systems, [Chip Series Comparison](https://docs.espressif.com/projects/esp-idf/en/v5.0.2/esp32/hw-reference/chip-series-comparison.html).

[3] Raspberry Pi, [Raspberry Pi Pico specifications](https://www.raspberrypi.com/products/raspberry-pi-pico/).

[4] Raspberry Pi, [Pico microcontroller boards](https://www.raspberrypi.com/documentation/microcontrollers/pico-series.html).

[5] Meshtastic, [Supported Hardware Overview](https://meshtastic.org/docs/hardware/devices/).

[6] Semtech, [SX1262 specifications](https://www.semtech.com/products/wireless-rf/lora-connect/sx1262).

[7] Semtech, [SX1276 specifications](https://www.semtech.com/products/wireless-rf/lora-connect/sx1276).

[8] Meshtastic, [Heltec LoRa 32 documentation](https://meshtastic.org/docs/hardware/devices/heltec-automation/lora32/).

[9] Toshiba, [TB6612FNG specifications and datasheet](https://toshiba.semicon-storage.com/eu/semiconductor/product/general-purpose-logic-ics/detail.TB6612FNG.html).

[10] u-blox, [NEO-M8 Data Sheet](https://content.u-blox.com/sites/default/files/NEO-M8_DataSheet_%28UBX-13003366%29.pdf).

[11] Bosch Sensortec, [BNO055 product information](https://www.bosch-sensortec.com/en/products/smart-sensor-systems/bno055).

[12] Bosch Sensortec, [BNO055 Datasheet](https://www.bosch-sensortec.com/media/boschsensortec/downloads/datasheets/bst-bno055-ds000.pdf).

[13] TDK, [MPU-6050 product information](https://product.tdk.com/en/search/sensor/mortion-inertial/imu/info?part_no=MPU-6050).

[14] Project document, *Literature and Technology Review: Adaptive Autonomous Multi-Robot LoRa Relay Network for Remote Communication*, Sections 7.1, 7.2 and 7.5.

[15] STMicroelectronics, [L298 specifications and datasheet](https://www.st.com/en/motor-drivers/l298.html).

Local supplier links from the original draft: [Robo90](https://www.robo90.com/arama?q=esp32), [Robolink Market](https://www.robolinkmarket.com/arama?q=esp32), [Pico W](https://www.robolinkmarket.com/raspberry-pi-pico-w) and [Pico 2 W](https://www.robolinkmarket.com/raspberry-pi-pico-2-w-header-baglantili). Current prices and stock are not asserted here.
