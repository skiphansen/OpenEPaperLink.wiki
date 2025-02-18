## Summary

ESP32: ESP32-S3-WROOM-1-N16R8 

Display: 320x240 IPS, ST7789 controller

Cap touch controller: FT5663U

See the Elecrow [Wiki](https://www.elecrow.com/wiki/CrowPanel_Advance_2.8-HMI_ESP32_AI_Display.html) for more information.

## Pinout
| GPIO | Signal | Usage |
| - | - | -|
| IO0 | IO0_BOOT_BUSY | |
| IO1 | ESP_TXD2 | |
| IO2 | ESP_RXD2 | |
| IO3 | IO3  | Switched by IO45 to either IO3_MIC_WS <br>or<br>IO3_W_MOSI|
| IO4 | IO4_SD_MISO | |
| IO5 | IO5_SD_SCK | |
| IO6 | IO6_SD_MOSI | |
| IO7 | IO7_SD_CS | |
| IO8 | IO8_BEEP | |
| IO9 | IO9 | Switched by IO45 to either IO9_MIC_CLK <br>or<br>IO9_W_MISO|
| IO10 | IO10 | Switched by IO45 to either IO10_MIC_SD <br>or<br>IO10_W_CLK |
| IO11 | IO11_I2S_LRCLK | |
| IO12 | IO12_I2S_SDIN | |
| IO13 | IO13_I2S_BCLK | |
| IO14 | IO14_MUTE | mute input on ns4268 speaker amplifier |
| IO15 | IO15_SDA | I2C to touch controller and radio module |
| IO16 | IO16_SCL | I2C to touch controller and radio module |
| IO17 | ESP_TXD1 | UART1 J6.2|
| IO18 | ESP_RXD1 | UART1 J6.1|
| IO19 | ESP_D- | USB OTG D-|
| IO20 | ESP_D+ | USB OTG D+|
| IO21 | IO21_SHUT | Shut input on ns4268 speaker amplifier |
| IO35 | n/c | |
| IO36 | n/c | |
| IO37 | n/c | |
| IO38 | IO38_LED_BK | LCD backlight, active high |
| IO39 | IO39_TFT_SDA | aka SPI MOSI |
| IO40 | IO40_TFT_CS | |
| IO41 | IO41_TFT_RS | |
| IO42 | IO42_TFT_SCK | |
| IO43 | TXD0 | USB serial port via CH340K|
| IO44 | RXD0 |USB serial port via CH340K|
| IO45 | IO45_SPISW_ITCHNG | IO6 function select |
| IO46 | IO46_W_CS |  Radio adapter J8.5 |
| IO47 | IO47_TP_INT | touch controller interrupt |
| IO48 | IO48_TP_RST | touch controller reset |


