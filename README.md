# ICAN S3 ESP32-S3 Isolated Communications And Networking

![ICAN S3 — Isolated Communications & Networking](Images/ICAN%20S3%20Logo.png)

**Fast. Concurrent. Connected.**

**ICAN S3** is a powerful, flexible ESP32-S3 platform designed for fast, concurrent communications. Bring galvanically isolated RS485, CAN and selectable TTL/RS232 together with Ethernet, Wi-Fi, sensors and local storage — with PoE support and a wide 5–60 V DC operating range.

*Preliminary project overview — the features below describe the planned board.*

**Target availability: February 2027.** Follow [Project updates](https://github.com/DitroniX/ICAN-S3-ESP32-S3-Isolated-Communications-And-Networking/wiki/Updates) for release news.

## Find a guide

[Wiki home](https://github.com/DitroniX/ICAN-S3-ESP32-S3-Isolated-Communications-And-Networking/wiki) · [Board devices and interfaces](https://github.com/DitroniX/ICAN-S3-ESP32-S3-Isolated-Communications-And-Networking/wiki/Board-Devices-and-Interfaces) · [Board devices and functions](https://github.com/DitroniX/ICAN-S3-ESP32-S3-Isolated-Communications-And-Networking/wiki/Board-Devices-and-Functions) · [Hardware specifications](https://github.com/DitroniX/ICAN-S3-ESP32-S3-Isolated-Communications-And-Networking/wiki/Hardware-Specifications) · [Project updates](https://github.com/DitroniX/ICAN-S3-ESP32-S3-Isolated-Communications-And-Networking/wiki/Updates)

## Board at a glance

| What it offers | Details |
| --- | --- |
| Controller | ESP32-S3 with Wi-Fi and Bluetooth LE. |
| Isolated communications | Independent RS485, CAN and one selectable 3.3 V TTL/RS232 port, with separate isolated signal and power domains. |
| Networking and storage | W5500 Ethernet and microSD share an SPI bus, using separate chip selects. |
| Power options | 5–60 V DC operating range, 75 V maximum input; regulated 5 V and 3.3 V rails, direct 5 V auxiliary output, and optional isolated PoE. |
| Sensing and expansion | ADS1115 four-channel ADC, including battery-bus voltage monitoring, plus eight TCA6408A expansion I/O. |
| Dedicated 1-Wire | Three-wire connection for 3.3 V, data and ground; temperature probes are one example use. |
| Time and board data | DS3231 real-time clock, TMP102 temperature sensing and EEPROM storage. |
| USB programming and debug | USB-C through a USB-to-UART bridge, with native USB available at test points. |

## Board overview

[![ICAN S3 conceptual devices and interfaces overview, revision 1.00](Images/ICAN%20S3%20Devices%20and%20Interfaces%20-%20Revision%201.00.png)](https://github.com/DitroniX/ICAN-S3-ESP32-S3-Isolated-Communications-And-Networking/wiki/Board-Devices-and-Interfaces)

## Main devices and interfaces

| Main device | Interface or function |
| --- | --- |
| ESP32-S3-WROOM-1U-N16R8 | Controller, Wi-Fi and Bluetooth LE. |
| W5500 and microSD | Ethernet and local storage, sharing SPI with separate chip selects. |
| CA-IS2092W | Galvanically isolated RS485; DMX / DMX512 with suitable firmware. |
| CA-IS3062VW | Galvanically isolated CAN with integrated isolated power. |
| SP3232E | Bipolar RS232 for the selectable isolated TTL/RS232 port. |
| ADS1115 | Four-channel ADC, including battery-bus voltage monitoring. |
| TCA6408A | Eight additional digital I/O. |
| DS3231, TMP102 and EEPROM | Timekeeping, board temperature and configuration storage. |
| CH343P | USB-C programming and debug bridge. |
| Dedicated 1-Wire | 3.3 V, data and ground for compatible devices. |

## Draft hardware specifications

| Item | Details |
| --- | --- |
| Processing and memory | ESP32-S3-WROOM-1U-N16R8, 16 MB flash and 8 MB PSRAM. |
| Communication resources | Three UARTs and a separate TWAI Classic CAN controller. |
| DC input | 5–60 V DC operating range; 75 V maximum input. |
| Supply rails | Regulated 5 V, 3.3 V LDO and direct 5 V auxiliary output. |
| Network power option | Optional isolated PoE. |
| Sensing and expansion | Four ADC channels, eight digital expansion I/O and dedicated 1-Wire. |

[Full draft hardware specifications](https://github.com/DitroniX/ICAN-S3-ESP32-S3-Isolated-Communications-And-Networking/wiki/Hardware-Specifications)

## Where can ICAN be used?

- Homes and smart-building monitoring.
- Education, STEM projects and development laboratories.
- Offices and commercial installations.
- Industrial equipment and factory data collection.
- Farms, greenhouses and remote sensor installations.
- Solar, battery-storage and off-grid monitoring projects.
- EV-charging equipment and energy-system integration projects.
- Concurrent communication gateways between RS485, CAN, serial equipment and Ethernet.
- DMX / DMX512 lighting control and gateways over the isolated RS485 port, using suitable application firmware.
- Local data logging and remote telemetry.

Supported protocols and integrations depend on the application firmware and connected equipment.

## Repository folders

- [Code](Code/) — placeholder for future firmware and examples.
- [Documents](Documents/) — component datasheets and S3 module certification references.
- [Images](Images/) — current logo, product illustration, board overview and brochure preview.

## Reference documents

[Component datasheets](Documents/Datasheets/) · [S3 module certificates](Documents/Certification/)

## Licence

[GNU General Public License v3.0](LICENSE).

**Supporting STEM Electronic Internet of Things & Home Automation Technology**

[DitroniX](https://ditronix.net) · [Project wiki](https://github.com/DitroniX/ICAN-S3-ESP32-S3-Isolated-Communications-And-Networking/wiki)
