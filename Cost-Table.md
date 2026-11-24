# Hardware Cost Table

Motor-driver and GNSS prices and availability are retained from the hardware review's **17 November 2026** checks and were not rechecked for this edit. Microcontroller and antenna entries were added from supplier pages retrieved on **17 November 2026**; retrieved pages may include cached content. These are dated observations, not purchase quotations. Amounts are unit prices in TRY, excluding delivery and bank-transfer discounts. Robotistan explicitly identifies its quoted price as VAT-inclusive; other entries reproduce the displayed final price. An add-to-cart button alone does not confirm stock.

## Microcontrollers

Prices below are for development boards, rather than bare microcontroller chips.

| Board | Supplier | Displayed price | Availability evidence |
| --- | --- | --- | --- |
| [ESP32-C3 SuperMini — USB Type-C](https://www.robolinkmarket.com/esp32-c3-wifi-ve-bluetooth-modulu) | Robolink Market | 267.00 TL | 50+ shown |
| [Classic ESP32-WROOM / ESP32S — 38 pin](https://www.robolinkmarket.com/esp32-wroom-esp32s-wifi-ve-bluetooth-modulu-38-pin) | Robolink Market | 456.00 TL | 8 shown |
| [Raspberry Pi Pico W](https://www.robolinkmarket.com/raspberry-pi-pico-w) | Robolink Market | 514.50 TL | Last 4 shown |
| [Raspberry Pi Pico 2 W — headers fitted](https://www.robolinkmarket.com/raspberry-pi-pico-2-w-header-baglantili) | Robolink Market | 624.00 TL | Price shown; no stock quantity or purchase button in retrieved product section; availability unconfirmed |
| [ESP32-S3-DevKitC-1 N16R8](https://www.robolinkmarket.com/esp32-s3-n16r8-wifi-ve-bluetooth-gelistirme-karti) | Robolink Market | 709.50 TL | 10+ shown |

These boards require a separate LoRa transceiver and suitable antenna for the relay link. The Pico 2 W quotation is specifically for the header-equipped version. Firmware compatibility and available GPIOs must be checked for the selected board.

## LoRa Transceivers

| Module | Supplier | LoRa chip / band | Displayed price | Availability evidence |
| --- | --- | --- | --- | --- |
| [Seeed XIAO ESP32S3 & Wio-SX1262 Kit (SKU 102010611)](https://www.e-komponent.com/esp32-transceiver-evaluation-board-102010611) | e-komponent | SX1262 / 862–930 MHz | 827.78 TL (VAT incl.) | 48 units, overseas stock; estimated shipping 03.12.2026–08.12.2026 |

This kit includes an ESP32-S3 microcontroller, so it does not need a separate board from the Microcontrollers table. Its 862–930 MHz range covers 868 MHz but not 433 MHz. The product page does not list the antenna connector type, so confirm it before ordering an antenna from the Antennas table.

## Antennas

These entries are for the **433 MHz / 868 MHz LoRa link**, separate from the GNSS antennas supplied with some receiver assemblies.

| Antenna | Supplier | Band / connector | Displayed price | Availability evidence |
| --- | --- | --- | --- | --- |
| [433 MHz Mini Antenna — 90-degree SMA](https://www.robolinkmarket.com/433mhz-mini-anten-sma-90-derece) | Robolink Market | 433 MHz / SMA | 84.00 TL | Last 3 shown |
| [868 MHz RF Antenna — 90-degree, 5 cm](https://www.robo90.com/868mhz-rf-anten-90-derece-sma-erkek-50mm) | Robo90 | 868 MHz / SMA male | 90.00 TL | Price shown; stock and purchase controls absent from retrieved product section; availability unconfirmed |
| [LTE-G-410 868 MHz RF Antenna](https://www.robolinkmarket.com/lte-g-410-868-mhz-rf-anten) | Robolink Market | 868 MHz / SMA | 388.50 TL | Last 1 shown |

Select the antenna for the radio's operating band and connector. These are supplier-listed commercial antennas; their physical lengths should not be treated as the proposal's calculated quarter-wave reference lengths. Any required U.FL/IPEX-to-SMA cable, adapter or mounting hardware is an additional cost and is not included above.

## GPS / GNSS Receivers

| Receiver/assembly | Supplier | Displayed price | Availability evidence |
| --- | --- | --- | --- |
| [GY-NEO6MV2 — budget option](https://www.robotistan.com/gy-neo6mv2-gps-modulu-ucus-kontrol-sistem-gpsi) | Robotistan | 248.10 TL | Cart shown; quantity unconfirmed |
| [GY-NEO6MV2](https://www.robo90.com/gy-neo6mv2-gps-modulu-ucus-kontrol-sistemi) | Robo90 | 240.00 TL | Explicitly in stock |
| [NEO-7M with EEPROM, battery and antenna](https://www.robo90.com/ublox-neo-7m-gps-module-with-eeprom-with-battery-with-antenna) | Robo90 | 420.00 TL | Explicitly in stock |
| [GY-GPSV3 NEO-M8N](https://www.robolinkmarket.com/gy-gpsv3-neo-m8n-gps-modulu) | Robolink Market | 765.00 TL | Cart shown; quantity unconfirmed |
| [NEO-M8N with HMC5883 compass](https://www.robolinkmarket.com/ublox-neo-m8n-gps-modulu) | Robolink Market | 1,884.00 TL | Cart shown; quantity unconfirmed |

Robo90's separate [GY-GPS6MV2 NEO-8M/M8N listing](https://www.robo90.com/ublox-gy-gps6mv2-neo-8m-m8n-gps-modulu) has conflicting category/product stock information and is not counted as confirmed available. Its [NEO-M8N Mini Shield](https://www.robo90.com/neo-m8n-arduino-shield-mini-gps-modul) product page offers a restock notification. An antenna-only listing is not a complete GNSS receiver.

The GY-NEO6MV2 / NEO-6M family has the lowest listed price among these receiver families and is listed first. Robo90's 240.00 TL listing is 8.10 TL below Robotistan's 248.10 TL listing before delivery. NEO-7M is a middle-priced alternative; the GY-GPSV3 NEO-M8N and compass-equipped NEO-M8N assemblies have higher listed prices. Price alone does not establish positioning accuracy or suitability.

## Motor Drivers

| Model | Robo90 listing | Robolink Market listing |
| --- | --- | --- |
| L9110 dual board | [42.00 TL — in stock](https://www.robo90.com/l9110-cift-motor-surucu-karti) | [52.50 TL — 10+ shown](https://www.robolinkmarket.com/l9110-cift-motor-surucu-karti) |
| DRV8833 | [90.00 TL — in stock, R000496](https://www.robo90.com/drv8833-2-kanal-dc-motor-surucu) | [55.50 TL — 50+ shown](https://www.robolinkmarket.com/drv8833-2-kanal-motor-surucu) |
| TB6612FNG | [132.00 TL — in stock](https://www.robo90.com/tb6612fng-cift-motor-surucu) | [117.00 TL — cart shown; quantity unconfirmed](https://www.robolinkmarket.com/motor-surucu-1a-cift-dc-tb6612fng) |
| BTS7960B | [Category marks sold out](https://www.robo90.com/dc-motor-suruculer) | [402.00 TL — 10+ shown](https://www.robolinkmarket.com/bts7960b-43a-motor-surucu-karti) |
| L298N | [96.00 TL — category marks sold out](https://www.robo90.com/l298n-cift-motor-surucu-karti-voltaj-regulatorlu) | [100.50 TL — category marks sold out](https://www.robolinkmarket.com/l298n-motor-surucu-karti) |

Robo90 also lists a separate **red-PCB DRV8833** variant as sold out; the in-stock entry above is specifically **R000496**, not that variant. Stepper-only drivers, brushless ESCs and standalone speed-control knobs are different hardware categories from the reversible brushed-DC drivers needed by the chassis options here.

A BTS7960B module controls one motor, so two independently driven wheels require two modules: **804.00 TL** at the listed Robolink unit price, before delivery. The other dual-motor boards in the table provide two motor channels per board.

## Other Hardware

No numeric prices have been recorded here for chassis, motors, encoders, batteries or power electronics.
