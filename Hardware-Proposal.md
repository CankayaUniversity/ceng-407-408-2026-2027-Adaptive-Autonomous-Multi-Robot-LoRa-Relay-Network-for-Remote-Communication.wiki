# Possible Hardware for the LoRa Relay Robots

The following hardware options cover processing, LoRa communication, mobility, positioning and power. They extend the components discussed in the *Literature and Technology Review*. Specifications describe individual devices; board revisions, firmware support and operating conditions affect how those capabilities can be used.

Supplier prices and availability comparisons are collected in [cost table.md](<cost table.md>).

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

The following boards are listed by Robo90 or Robolink Market for brushed DC motors.

| Driver | Independently controlled DC motors | Relevant electrical specification | Possible use |
| --- | --- | --- | --- |
| L9110 dual board | 2 | Seller specifies 2.5–12 V and up to 0.8 A; operating current needs thermal margin | Low-current motors on a small chassis |
| DRV8833 | 2 | Listed boards: 3–10 V; TI chip range: 2.7–10.8 V; current capability depends on package and cooling | Compact, low-voltage 2WD drive |
| TB6612FNG | 2 | Separate logic/motor supplies; 1.2 A average and 3.2 A peak absolute maximum output ratings | Alternative dual-channel driver for small geared motors |
| BTS7960B module | 1 | Seller specifies 5.5–27 V; marketed as “43 A,” which is not a verified continuous board rating | Larger motors requiring more current |
| L298N module | 2 | Dual H-bridge; significant output voltage drop and heat at load | Existing hardware or a fallback if restocked |

The L9110 values describe the seller's board specification. DRV8833 and TB6612FNG figures distinguish chip capabilities from the thermal limits of a particular module. Motor **stall/startup current**, rather than unloaded running current, determines whether a driver is suitable. [9,15–18]

### L9110 Dual Motor Driver

**Advantages:** Two motor outputs and a small board make it an option for a lightweight robot with low-current motors.

**Limitations:** Its listed 0.8 A capability leaves limited headroom for motor starts or a blocked wheel. It should not be assumed suitable for two motors connected in parallel on each channel. [16]

### DRV8833

**Advantages:** Two MOSFET H-bridges, PWM control and protection against overcurrent, undervoltage and overheating. The local listings specify 3–10 V operation, which covers a conventional 2S pack's 8.4 V full-charge voltage; the motors must also tolerate the applied voltage. [17,18]

**Limitations:** TI specifies 1.5 A RMS/2 A peak per bridge for the thermally enhanced PWP/RTY packages at the stated conditions, but only 0.5 A RMS for the PW package. Generic “1.5 A” module descriptions do not establish continuous current for the delivered board. [18]

### TB6612FNG

**Advantages:** Two independently controlled motors, PWM speed control, braking and standby. Both shops have relevant product listings, so it remains a practical option from the literature review. [9,19]

**Limitations:** Toshiba's 1.2 A average and 3.2 A peak figures are absolute maximum ratings, rather than guaranteed continuous breakout-board currents. Board cooling, motor demand and the separate logic supply need consideration. [9]

### BTS7960B

**Advantages:** An option for motors whose load exceeds the smaller dual-driver boards. The Robolink listing provides direction control and a heatsink. [20]

**Limitations:** One module controls **one** DC motor, so independent left/right drive requires two modules. The “43 A” title should not be used as a continuous operating-current guarantee. It also occupies more space than the low-current options. [20]

### L298N

L298N remains a possible dual-motor fallback, but the retrieved category listings mark it **sold out at both shops**. Its bridge voltage drop reduces the voltage available to the motors and increases heat, making it less attractive for battery-powered low-voltage drive. [15,21]

## Positioning and Motion Sensors

### GY-NEO6MV2 / NEO-6M — GPS Option

The **[GY-NEO6MV2 from Robotistan](https://www.robotistan.com/gy-neo6mv2-gps-modulu-ucus-kontrol-sistem-gpsi)** is a GPS receiver board with a **25 × 25 mm ceramic antenna**, RX/TX connections and an approximate **5 m accuracy** claim in the supplier listing. [22]

**Advantages:** A serial connection makes it useful for basic outdoor position logging and associating link quality with approximate location.

**Limitations:** It is an older, GPS-focused receiver rather than a concurrent multi-constellation alternative to NEO-M8N. u-blox lists the NEO-6 generation as an older/EOL family. Metre-scale position information does not resolve short wheel movements, so wheel encoders remain useful. [23]

The GY-NEO6MV2 board family is also listed by Robo90. [24]

### NEO-7M with EEPROM, Backup Battery and Antenna

Robo90 lists a **NEO-7M board** with UART communication, a 56-channel receiver, an antenna and a backup battery in the assembly. [25]

**Advantages:** Configuration storage and backup power on the listed board.

**Limitations:** It is also an older receiver generation; u-blox marks NEO-7M as EOL. A higher channel count alone does not establish better field accuracy than the NEO-6M option. Exact receiver configuration and antenna installation matter. [26]

### NEO-M8N / GY-GPSV3 — Multi-GNSS Option

Robolink lists the **GY-GPSV3 NEO-M8N board**, with a ceramic active antenna, **3–5 V board supply**, UART and NMEA/UBX protocols. Its multi-constellation capability offers a broader positioning option than the basic GPS receiver. [27]

**Advantages:** Position, speed and time data; the NEO-M8 receiver family can use multiple constellations concurrently. The u-blox datasheet specifies **2.5 m autonomous horizontal accuracy under its stated CEP conditions**. [10]

**Limitations:** Metre-scale accuracy remains insufficient for centimetre-scale repositioning. Supported constellation combinations and update rates depend on firmware and configuration. A 5 V board supply rating does not establish 5 V tolerance on UART pins.

Robolink also lists an **NEO-M8N assembly with an HMC5883 compass**. It combines GNSS and magnetic heading interfaces and requires compass calibration away from motor interference. Its advertised sub-metre accuracy is not used as a guaranteed specification here; the manufacturer's stated accuracy conditions remain the reference. [10,28]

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

[16] L9110 module listings: [Robo90](https://www.robo90.com/l9110-cift-motor-surucu-karti) and [Robolink Market](https://www.robolinkmarket.com/l9110-cift-motor-surucu-karti).

[17] DRV8833 module listings: [Robo90 R000496](https://www.robo90.com/drv8833-2-kanal-dc-motor-surucu) and [Robolink Market](https://www.robolinkmarket.com/drv8833-2-kanal-motor-surucu).

[18] Texas Instruments, [DRV8833 specifications and datasheet](https://www.ti.com/product/DRV8833).

[19] TB6612FNG module listings: [Robo90](https://www.robo90.com/tb6612fng-cift-motor-surucu) and [Robolink Market](https://www.robolinkmarket.com/motor-surucu-1a-cift-dc-tb6612fng).

[20] Robolink Market, [BTS7960B module](https://www.robolinkmarket.com/bts7960b-43a-motor-surucu-karti).

[21] Supplier motor-driver categories: [Robo90](https://www.robo90.com/dc-motor-suruculer) and [Robolink Market](https://www.robolinkmarket.com/motor-suruculeri).

[22] Robotistan, [GY-NEO6MV2 GPS module](https://www.robotistan.com/gy-neo6mv2-gps-modulu-ucus-kontrol-sistem-gpsi).

[23] u-blox, [NEO-6 series product information and lifecycle](https://www.u-blox.com/en/product/neo-6-series?page=1).

[24] Robo90, [GY-NEO6MV2 GPS module](https://www.robo90.com/gy-neo6mv2-gps-modulu-ucus-kontrol-sistemi).

[25] Robo90, [NEO-7M board with EEPROM, battery and antenna](https://www.robo90.com/ublox-neo-7m-gps-module-with-eeprom-with-battery-with-antenna).

[26] u-blox, [NEO-7 series product information and lifecycle](https://www.u-blox.com/en/product/neo-7-series?page=1).

[27] Robolink Market, [GY-GPSV3 NEO-M8N board](https://www.robolinkmarket.com/gy-gpsv3-neo-m8n-gps-modulu).

[28] Robolink Market, [NEO-M8N with HMC5883 compass](https://www.robolinkmarket.com/ublox-neo-m8n-gps-modulu).

