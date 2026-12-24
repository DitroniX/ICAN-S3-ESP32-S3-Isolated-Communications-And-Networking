# ICAN S3 ESP32-S3 Isolated Communications And Networking

**ICAN S3** connects serial equipment, sensors and networks through an ESP32-S3 platform, combining galvanically isolated RS485, CAN and selectable TTL/RS232 with Ethernet, Wi-Fi and local storage. It provides a flexible foundation for monitoring, data logging and communication gateways.

*Preliminary project overview — the features below describe the planned board.*

**Target availability: February 2027.** Follow [Project updates](https://github.com/DitroniX/ICAN-S3-ESP32-S3-Isolated-Communications-And-Networking/wiki/Updates) for release news.

## Find a guide

[Wiki home](https://github.com/DitroniX/ICAN-S3-ESP32-S3-Isolated-Communications-And-Networking/wiki) · [Board devices and interfaces](https://github.com/DitroniX/ICAN-S3-ESP32-S3-Isolated-Communications-And-Networking/wiki/Board-Devices-and-Interfaces) · [Board devices and functions](https://github.com/DitroniX/ICAN-S3-ESP32-S3-Isolated-Communications-And-Networking/wiki/Board-Devices-and-Functions) · [Project updates](https://github.com/DitroniX/ICAN-S3-ESP32-S3-Isolated-Communications-And-Networking/wiki/Updates)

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

[![ICAN S3 conceptual devices and interfaces overview, draft 07](Images/ICAN%20S3%20Devices%20and%20Interfaces%20-%20Draft%2007.png)](https://github.com/DitroniX/ICAN-S3-ESP32-S3-Isolated-Communications-And-Networking/wiki/Board-Devices-and-Interfaces)

## Example applications

- Concurrent communication gateways between RS485, CAN, serial equipment and Ethernet.
- Battery-system monitoring and protocol integration using suitable firmware.
- Sensor monitoring, local data logging and remote telemetry.

## Repository folders

- [Code](Code/) — placeholder for future firmware and examples.
- [Documents](Documents/) — component datasheets and S3 module certification references.
- [Images](Images/) — current board overview and archived earlier versions.

## Reference documents

[Component datasheets](Documents/Datasheets/) · [S3 module certificates](Documents/Certification/)

## Licence

[GNU General Public License v3.0](LICENSE), matching the IPEM S3 project.

**Supporting STEM Electronic Internet of Things & Home Automation Technology**

[DitroniX](https://ditronix.net) · [Project wiki](https://github.com/DitroniX/ICAN-S3-ESP32-S3-Isolated-Communications-And-Networking/wiki)
