<html><head></head><body><h2>Hardware Order List</h2>
<p>Prices include VAT. Rows 2–6 checked 24.11.2026. Rows 7–11 are listing prices seen on 25.11.2026. Row 1 checked 29.11.2026. Confirm each at the cart. Quantities are for 3 vehicles (one ESP32 and one E22 LoRa module per vehicle). Chassis and mechanical parts already purchased.</p>

# | Item | Qty | Supplier | Unit Price (TL) | Total (TL) | Status
-- | -- | -- | -- | -- | -- | --
1 | EBYTE E22-900M22S LoRa module (SX1262, SPI, 868 MHz, 22 dBm, IPEX) | 3 | RF Market | 730.02 | 2,190.06 | Changed – replaces the out-of-stock Seeed XIAO ESP32S3 & Wio-SX1262 kit. 32 in stock (29.11.2026); 730.02 TL is the 0–5 unit tier. SMD part with 1.27 mm pads – see note 2. Optional 4th as a spare: +730.02 TL (same tier)
2 | ESP32-WROOM CP2102 38-Pin Type-C | 3 | Robotronik | 346.12 | 1,038.36 | OK – verify seller or buy elsewhere. Now the only microcontroller on each vehicle (runs LoRa, GPS, motors, Wi-Fi chat page, telemetry)
3 | 868 MHz RF Antenna, 180°, SMA Male, 5 cm | 3 | Robo90 | 90.00 | 270.00 | OK
4 | GY-NEO6MV2 GPS Module | 3 | Robotistan | 249.00 | 747.00 | OK
5 | DRV8833 2-Channel DC Motor Driver | 3 | Robo90 | 90.00 | 270.00 | OK – max motor supply 10.8 V, see row 9b
6 | 12V 12mm 100RPM Geared Micro DC Motor | 6 | Robolink Market | 228.00 | 1,368.00 | Changed – 2 per vehicle for differential drive (was 3). Runs at about 80 RPM from the 10 V boost (row 9b)
7 | İpex SMA Dişi Kablo 15cm (U.FL to SMA female) | 3 | Direnc.net | 46.64 | 139.92 | Listed – confirm stock. Connects the E22's IPEX socket to the SMA antenna (row 3)
8a | Tenpower INR18650-32HE 3.7V 3200 mAh Li-ion cell, 10A, flat top | 12 | Robolink Market | 196.50 | 2,358.00 | 6 bought 24.11.2026, 6 more to buy – 4 per car, see note 1
8* | Tenpower INR21700-50ME 3.7V 5000 mAh Li-ion cell, 14.7A – optional, more space efficient than 8a | 12 | Robolink Market | 249.00 | 2,988.00 | Alternative to 8a, not in subtotal – sold out when checked; 21 x 70 mm, needs a 21700 holder
8b | 2S 5A BMS Koruma Kartı (7.4V, for 2× 18650) | 3 | Robiz | 34.45 | 103.35 | Listed in stock – confirm it has balancing
9a | 3A Mini Adjustable Voltage Step Down Regulator Board (MP1584EN, 5 V buck) | 3 | Motorobit | 50.40 | 151.20 | OK – 100+ in stock; set output to 5.0 V before connecting. Feeds the ESP32 board's 5V/VIN pin – see note 3
9b | XL6009 Ayarlanabilir DC-DC Voltaj Regülatörü Modülü (boost, 3–32 V in, 5–35 V out, 4A) | 3 | Direnc.net | 68.97 | 206.91 | OK – in stock. Changed: set output to 10.0 V, not 12 V, before connecting; the DRV8833 (row 5) is rated ≤ 10.8 V and would be damaged at 12 V
10a | 140 Parça Jumper Kablo Seti (140-piece jumper wire set, shared by all 3) | 1 | Direnc.net | 62.63 | 62.63 | Listed in stock
10b | 5x10 Delikli Plaket (perfboard) | 3 | Direnc.net | 11.11 | 33.33 | Listed in stock
11 | 2S Li-ion/LiPo Charging Module 8.4V 2A, USB Type-C input | 3 | Robolink Market | 79.50 | 238.50 | OK – 50+ in stock; one per car
  | Subtotal (8 not included)* |   |   |   | 9,177.26 | Shipping not included. Previous subtotal 8,786.54 TL: −2,483.34 (XIAO kit) +2,190.06 (E22) +684.00 (3 more motors)


<h3>Notes</h3>
<ol>
<li><strong>Cells (8a).</strong> 6 bought 24.11.2026. The product page currently shows sold out with a "notify me" button; stock at Robolink Market comes and goes, so it may be listed again later. Specs from the page: 3200 mAh, 10 A continuous discharge, flat top, 18 x 65 mm. 21700 5000 mAh cells (8*) can be considered instead, because they are more space and cost efficient.</li>
<li><strong>Mounting the E22 (row 1).</strong> The module is an SMD part with 1.27 mm pad spacing, so it does not fit the 2.54 mm perfboard (row 10b) directly. Either solder thin wires to its pads or buy 1.27 → 2.54 mm SMD adapter boards (not yet sourced, not in subtotal).</li>
<li><strong>Power for the E22 (row 1).</strong> The E22 runs on 1.8–3.7 V. Power it from the ESP32 board's <strong>3.3 V</strong> pin, never from the 5 V rail. Put a 100 µF + 100 nF capacitor across its VCC and GND.</li>
<li><strong>Small parts not yet priced:</strong> the 100 µF and 100 nF capacitors (note 3); a 100 kΩ / 47 kΩ resistor pair per vehicle as a battery voltage divider (gives about 2.7 V at 8.4 V, read on an ADC1 pin of the ESP32); and adapter boards if chosen (note 2).</li>
<li><strong>Removed:</strong> the Seeed XIAO ESP32S3 &amp; Wio-SX1262 kit (out of stock before purchase). With the team's own firmware on one ESP32 per vehicle, a second microcontroller is no longer needed.</li>
</ol></body></html>## Hardware Order List

Prices include VAT. Rows 2–6 checked 24.11.2026. Rows 7–11 are listing prices seen on 25.11.2026. Row 1 checked 29.11.2026. Confirm each at the cart. Quantities are for 3 vehicles (one ESP32 and one E22 LoRa module per vehicle). Chassis and mechanical parts already purchased.

| # | Item | Qty | Supplier | Unit Price (TL) | Total (TL) | Status |
| :--- | :--- | :---: | :--- | ---: | ---: | :--- |
| 1 | [[EBYTE E22-900M22S LoRa module (SX1262, SPI, 868 MHz, 22 dBm, IPEX)](https://www.rfmarket.com.tr/urun/e22-900m22s)](https://www.rfmarket.com.tr/urun/e22-900m22s) | 3 | RF Market | 730.02 | 2,190.06 | **Changed** – replaces the out-of-stock Seeed XIAO ESP32S3 & Wio-SX1262 kit. 32 in stock (29.11.2026); 730.02 TL is the 0–5 unit tier. SMD part with 1.27 mm pads – see note 2. Optional 4th as a spare: +730.02 TL (same tier) |
| 2 | [[ESP32-WROOM CP2102 38-Pin Type-C](https://www.robotronik.com.tr/esp32-wroom-cp2102-wifi-ve-bluetooth-modulu---38-pin-type-c-a0819)](https://www.robotronik.com.tr/esp32-wroom-cp2102-wifi-ve-bluetooth-modulu---38-pin-type-c-a0819) | 3 | Robotronik | 346.12 | 1,038.36 | OK – verify seller or buy elsewhere. **Now the only microcontroller on each vehicle** (runs LoRa, GPS, motors, Wi-Fi chat page, telemetry) |
| 3 | [[868 MHz RF Antenna, 180°, SMA Male, 5 cm](https://www.robo90.com/868mhz-rf-anten-180-derece-sma-erkek-5cm)](https://www.robo90.com/868mhz-rf-anten-180-derece-sma-erkek-5cm) | 3 | Robo90 | 90.00 | 270.00 | OK |
| 4 | [[GY-NEO6MV2 GPS Module](https://www.robotistan.com/gy-neo6mv2-gps-modulu-ucus-kontrol-sistem-gpsi)](https://www.robotistan.com/gy-neo6mv2-gps-modulu-ucus-kontrol-sistem-gpsi) | 3 | Robotistan | 249.00 | 747.00 | OK |
| 5 | [[DRV8833 2-Channel DC Motor Driver](https://www.robo90.com/drv8833-2-kanal-dc-motor-surucu)](https://www.robo90.com/drv8833-2-kanal-dc-motor-surucu) | 3 | Robo90 | 90.00 | 270.00 | OK – max motor supply 10.8 V, see row 9b |
| 6 | [[12V 12mm 100RPM Geared Micro DC Motor](https://www.robolinkmarket.com/12v-12mm-100rpm-reduktorlu-mikro-dc-motor)](https://www.robolinkmarket.com/12v-12mm-100rpm-reduktorlu-mikro-dc-motor) | **6** | Robolink Market | 228.00 | **1,368.00** | **Changed** – 2 per vehicle for differential drive (was 3). Runs at about 80 RPM from the 10 V boost (row 9b) |
| 7 | [[İpex SMA Dişi Kablo 15cm (U.FL to SMA female)](https://www.direnc.net/ipex-sma-disi-kablo-15cm)](https://www.direnc.net/ipex-sma-disi-kablo-15cm) | 3 | Direnc.net | 46.64 | 139.92 | Listed – confirm stock. Connects the E22's IPEX socket to the SMA antenna (row 3) |
| 8a | [[Tenpower INR18650-32HE 3.7V 3200 mAh Li-ion cell, 10A, flat top](https://www.robolinkmarket.com/tenpower-inr18650-32he-37v-3200-mah-li-ion-sarjli-pil-10a)](https://www.robolinkmarket.com/tenpower-inr18650-32he-37v-3200-mah-li-ion-sarjli-pil-10a) | 12 | Robolink Market | 196.50 | 2,358.00 | 6 bought 24.11.2026, 6 more to buy – 4 per car, see note 1 |
| 8* | [[Tenpower INR21700-50ME 3.7V 5000 mAh Li-ion cell, 14.7A](https://www.robolinkmarket.com/tenpower-inr21700-50me-37v-5000-mah-li-ion-sarjli-pil-147a)](https://www.robolinkmarket.com/tenpower-inr21700-50me-37v-5000-mah-li-ion-sarjli-pil-147a) – optional, more space efficient than 8a | 12 | Robolink Market | 249.00 | 2,988.00 | Alternative to 8a, not in subtotal – sold out when checked; 21 x 70 mm, needs a 21700 holder |
| 8b | [[2S 5A BMS Koruma Kartı (7.4V, for 2× 18650)](https://robiz.net/2s5abms)](https://robiz.net/2s5abms) | 3 | Robiz | 34.45 | 103.35 | Listed in stock – confirm it has balancing |
| 9a | [[3A Mini Adjustable Voltage Step Down Regulator Board (MP1584EN, 5 V buck)](https://www.motorobit.com/3a-mini-ayarlanabilir-voltaj-dusurucu-regulator-ka)](https://www.motorobit.com/3a-mini-ayarlanabilir-voltaj-dusurucu-regulator-ka) | 3 | Motorobit | 50.40 | 151.20 | OK – 100+ in stock; set output to 5.0 V before connecting. Feeds the ESP32 board's 5V/VIN pin – see note 3 |
| 9b | [[XL6009 Ayarlanabilir DC-DC Voltaj Regülatörü Modülü (boost, 3–32 V in, 5–35 V out, 4A)](https://www.direnc.net/xl6009-ayarlanabilir-dc-dc-voltaj-regulatoru-modulu)](https://www.direnc.net/xl6009-ayarlanabilir-dc-dc-voltaj-regulatoru-modulu) | 3 | Direnc.net | 68.97 | 206.91 | OK – in stock. **Changed: set output to 10.0 V, not 12 V**, before connecting; the DRV8833 (row 5) is rated ≤ 10.8 V and would be damaged at 12 V |
| 10a | [[140 Parça Jumper Kablo Seti (140-piece jumper wire set, shared by all 3)](https://www.direnc.net/fm105-jumper-kablo-set-20cm)](https://www.direnc.net/fm105-jumper-kablo-set-20cm) | 1 | Direnc.net | 62.63 | 62.63 | Listed in stock |
| 10b | [[5x10 Delikli Plaket (perfboard)](https://www.direnc.net/5x10-delikli-plaket)](https://www.direnc.net/5x10-delikli-plaket) | 3 | Direnc.net | 11.11 | 33.33 | Listed in stock |
| 11 | [[2S Li-ion/LiPo Charging Module 8.4V 2A, USB Type-C input](https://www.robolinkmarket.com/2s-li-ion-lipo-pil-sarj-modulu-84v-2a-type-c-girisli)](https://www.robolinkmarket.com/2s-li-ion-lipo-pil-sarj-modulu-84v-2a-type-c-girisli) | 3 | Robolink Market | 79.50 | 238.50 | OK – 50+ in stock; one per car |
| | **Subtotal (8* not included)** | | | | **9,177.26** | Shipping not included. Previous subtotal 8,786.54 TL: −2,483.34 (XIAO kit) +2,190.06 (E22) +684.00 (3 more motors) |

### Notes

1. **Cells (8a).** 6 bought 24.11.2026. The product page currently shows sold out with a "notify me" button; stock at Robolink Market comes and goes, so it may be listed again later. Specs from the page: 3200 mAh, 10 A continuous discharge, flat top, 18 x 65 mm. 21700 5000 mAh cells (8*) can be considered instead, because they are more space and cost efficient.
2. **Mounting the E22 (row 1).** The module is an SMD part with 1.27 mm pad spacing, so it does not fit the 2.54 mm perfboard (row 10b) directly. Either solder thin wires to its pads or buy 1.27 → 2.54 mm SMD adapter boards (not yet sourced, not in subtotal).
3. **Power for the E22 (row 1).** The E22 runs on 1.8–3.7 V. Power it from the ESP32 board's **3.3 V** pin, never from the 5 V rail. Put a 100 µF + 100 nF capacitor across its VCC and GND.
4. **Small parts not yet priced:** the 100 µF and 100 nF capacitors (note 3); a 100 kΩ / 47 kΩ resistor pair per vehicle as a battery voltage divider (gives about 2.7 V at 8.4 V, read on an ADC1 pin of the ESP32); and adapter boards if chosen (note 2).
5. **Removed:** the Seeed XIAO ESP32S3 & Wio-SX1262 kit (out of stock before purchase). With the team's own firmware on one ESP32 per vehicle, a second microcontroller is no longer needed.