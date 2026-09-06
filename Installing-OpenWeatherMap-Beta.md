# Open Weather Map Forecast BETA

The Beta adds a dropdown box to the weather forecast content type's 
configuration dialog that selects the weather forecast provider to use.

The choices are the original open-metro and OpenWeatherMap.

<img alt="image" src="https://github.com/user-attachments/assets/bd406402-9c0c-481d-baf9-b7e4193aedb3" />


The open weather map (OWM) option displays additional information not displayed by the open-metro option:

1. Sunrise and sunset times for the day.
2. Current humidity, UV Index, pressure, air quality, dew point and visibility.
12. Calculated "feels like" temperature
7. Inside temperature (data from tag's sensor if there is one).
9. Up to two Weather alerts (flooding, air quality, heat advisories, etc).
10. AP signal strength as reported by tag.
11. The tag's current battery voltage.

Additionally the predicated temperature for the next 24 hours is graphed
along with the chance of rain.

The preferred language and units can be selected in the same way as open-metro.

<img alt="image" src="https://github.com/user-attachments/assets/a369f6de-06bc-40f8-95a8-dbbfd61dfe6b" />


## Credits

The OWM code is derived from Lmarzen's excellent [esp32-weather-epd](https://github.com/lmarzen/esp32-weather-epd/tree/main) project.

## Requirements

>[!IMPORTANT]
>The OpenWeatherMap (OWM) weather forecast content uses the "One Call" which is 
>only included in the "One Call by Call" subscription. <br>
> If you have an older API key it **WON'T WORK**<br>
> See [[Installing-OpenWeatherMap-Beta#openweathermap-api-key]]

1. An AP based on an ESP32-S3 with a minimum of 16MB flash and 8MB RAM.
2. One ore more tags with a screen resolution of 400 x 300 or higher typically used on 4.2" and larger tags.
3. An API key for the [openweathermap](https://openweathermap.org/api) API.

## Beta OWM firmware installation summary

> [!IMPORTANT] 
> Although it is not absolutely necessary it is always a good idea to backup your AP's configuration before updating the AP's firmware!

1. On the AP's Firmware Updates page change the update Repo name to "skiphansen/OpenEPaperLink" and click change.
2. Click confirm repo change.
3. Click update now.
4. Confirm the update.
5. Wait for the update to complete and then click Reboot.
6. After the AP reboots navigate to the configuration page and enter your [OpenWeatherMap API key](#openweathermap-api-key), then click save.

### Step 1: Change the update Repo to "skiphansen/OpenEPaperLink" and click change.

<img alt="image" src="https://github.com/user-attachments/assets/dd386e20-5fbe-4e7b-9bf6-6854c1fe9648" />

### Step 2: Click confirm.

<img width="1074" height="868" alt="image" src="https://github.com/user-attachments/assets/14ff1f7b-a417-4e29-b3ca-0ad2ea52d45f" />

### Step 3: Click update now

<img alt="image" src="https://github.com/user-attachments/assets/4d4148e9-abfd-409f-949f-cdb82a1875f5" />

### Step 4: Confirm the update.

<img alt="image" src="https://github.com/user-attachments/assets/abfeb169-2b31-4993-880e-b3561d61fa59" />

### Step 5: Wait for the update to complete and then click Reboot

<img alt="image" src="https://github.com/user-attachments/assets/3712ac87-085f-4de6-b5f9-30a0ee2a9d84" />

### Step 6: After the AP reboots navigate to the configuration page and enter your OpenWeatherMap API key, the clock save.

<img alt="image" src="https://github.com/user-attachments/assets/97f1eb86-10c9-473d-a783-3a145c6bb6ce" />

If the setup page doesn't have an entry for the API key, clear your browser's cache and try again.

## Uninstalling Beta

To revert back to the standard OEPL release simply follow the same steps as [installing](#beta-owm-firmware-installation-summary) the Beta except change the Repo name back to "OpenEPaperLink/OpenEPaperLink".

## OpenWeatherMap API Key

Sign up [here](https://openweathermap.org/api) to get an API key; it's free.


This separate subscription includes 1,000 calls/day for free and allows you to 
pay only for the number of API calls made to this product.

Here's how to subscribe and avoid any credit card changes:
   - Go to <https://home.openweathermap.org/subscriptions/billing_info/onecall_30/base?key=base&service=onecall_30>
   - Follow the instructions to complete the subscription.
   - Go to <https://home.openweathermap.org/subscriptions> and set the "Calls per day (no more than)" to 1,000. This ensures you will never overrun the free calls.
