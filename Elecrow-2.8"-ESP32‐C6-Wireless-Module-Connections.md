## J9 Pin Wireless module connector
| Pin | ESP-C6 | ESP32-S2 | OEPL Define | Signal | Usage | Notes |
| - | - | - | - | - | - | - |
| 1 | U0RXD | GPIO1/RXD2 | FLASHER_DEBUG_RXD| C6_RXD0 | Flashing and logging<br>C6 <- S3 |5|
| 2 | GPIO0/RXD1 | GPIO10/TXD1 | FLASHER_AP_RXD |C6_RXD1 | AP serial protocol<br>C6 <- S3 | 1 |
| 3 | GPIO1/TXD1  | GPIO9/RXD1 | FLASHER_AP_TXD | C6_TXD1 | AP serial protocol<br>C6 -> S3 | 1 |
| 4 | GPIO2/BOOT  | GPIO3 | FLASHER_DEBUG_PROG |C6_Boot  | Used to enter C6 OTA mode |3 |
| 5 | 3v3 | 3v3 | |3v3 |
| 6 | GND | GND | |GND |
| 7 | n/c | 5V| |5V|

## J8 Pin Wireless module connector

| Pin | ESP-C6 | ESP32-S2 | OEPL Define | Signal | Usage | Notes |
| - | - | - | - | - | - | - |
| 1 | U0TXD | GPIO2/RXD2 |FLASHER_DEBUG_TXD|C6_TXD0| Flashing and logging<br>C6 -> S3|6|
| 2 | GPIO23 | GPIO16/SCL | | | 2|
| 3 | GPIO22 | GPIO15/SDA | | | 2|
| 4 | GPIO21 | n/c ||
| 5 | GPIO20/Reset | GPIO46 | FLASHER_AP_RESET|  C6_RESET | Used to enter C6 OTA mode | 1,4 |
| 6 | GPIO19 | GPIO0/BOOT | |  ESP32-S3 boot button |
| 7 | GPIO18 | n/c | |


**Notes:**
1. Only when GPIO45 is low, otherwise connected to the I2C microphone.
2. The I2C bus is shared with touch controller so it must remain I2C when the touch screen is being used.
3. A jumper needs to be added between C6_GPIO2 and the Boot switch to make this connection.
4. A jumper needs to be added between C6_GPIO20 and the Reset switch to make this connection.
5. Top left pad looking component side with the buttons at the bottom.
6. Top right pad looking component side with the buttons at the bottom.

## Other GPIOs accessible via Pads on bottom of PCB

GPIO3, GPIO4, GPIO16, GPIO17

## C6 Debug Serial port Connection

Connecting a serial port to the Chroma is very handy for development 
but it is not needed if you just want to flash custom firmware.

The serial port's baudrate is 115200, 8 data bits and no parity.
 
A serial interface compatible with 3v logic levels is required, a 5V
cable **MAY** cause problems, RS232 levels **WILL** probably **destroy** the C6 module.

An a FTDI [TTL-232R-3V3](https://www.digikey.com/product-detail/en/ftdi-future-technology-devices-international-ltd/TTL-232R-3V3/768-1015-ND/1836393) is
one example, while somewhat expensive it works flawlessly on many operating
systems and supports a wide range of baudrates.

|Pin | Signal | FTDI |
|-|-|-|
|J9.6 | GND | Black |
|J8.1 | Flashing and logging S6 -> S3 (& PC) | Yellow |
|J9.1 | Flashing and logging S3 -> C6 | |



