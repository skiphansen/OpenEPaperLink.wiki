## J9 Pin Wireless module connector
| Pin | ESP-C6 | ESP32-S2 | Signal | Notes |
| - | - | - | - | - |
| 1 | U1RXD | GPIO1/TXD2 || C6_RXD | C6 <- S3 <br>primary UART |
| 2 | GPIO0 | GPIO10/ || when ESP-S3's IO45 is low |
| 3 | GPIO1  | GPIO9 || when ESP-S3's IO45 is low |
| 4 | GPIO2  | GPIO3 || when ESP-S3's IO45 is low |
| 5 | 3v3 | 3v3 ||
| 6 | GND | GND ||
| 7 | n/c | 5V||

## J8 Pin Wireless module connector

| Pin | ESP-C6 | ESP32-S2 | Signal | Notes |
| - | - | - | - | - |
| 1 | U1TXD | GPIO2/RXD2 |C6_TXD| C6 -> S3 <br>primary UART |
| 2 | GPIO23 | GPIO16/SCL ||
| 3 | GPIO22 | GPIO15/SDA ||
| 4 | GPIO21 | n/c ||
| 5 | GPIO20 | GPIO46/CS || when ESP-S3's IO45 is low |
| 6 | GPIO19 | GPIO0/BOOT ||
| 7 | GPIO18 | n/c | |

## GPIO accessible via Pads on bottom of PCB

GPIO3

GPIO4

GPIO16/U0TXD

GPIO17/U0RXD
