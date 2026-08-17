# Open Weather Map Forecast BETA

The Beta adds a Style dropdown box to the weather forecast content type's 
configuration dialog that can be used to select between 
open-metro and open weather map's APIs.

<img width="1255" height="868" alt="image" src="https://github.com/user-attachments/assets/bd406402-9c0c-481d-baf9-b7e4193aedb3" />

The open weather map (OWM) option provides additional information:

1. Sunrise and sunset times for the day.
2. Humidity.
3. UV Index.
4. Pressure.
5. Air Quality
6. Visibility
7. Inside temperature (data from tag's sensor if there is one)
8. Dew point.
9. Weather alerts (flooding, air quality, heat advisories, etc)
10. AP signal strength as reported by tag.
11. Tag's battery voltage.
12. Calculated "Feels like" temperature

Additionally the predicated temperature for the next 24 hours is graphed
along with the chance of rain.

## Example 800 x 480 (7.4") screen layout

<img width="1265" height="845" alt="image" src="https://github.com/user-attachments/assets/a369f6de-06bc-40f8-95a8-dbbfd61dfe6b" />

## Requirements

1. An AP based on an ESP32-S3 with a minimum of 16MB flash and 8MB RAM.
2. One ore more tags with a screen resolution of 400 x 300 or higher usually
found on 4.2" and larger tags.
3. An API key for the [openweathermap](https://openweathermap.org/api) API.


## Beta OWM firmware installation summary
1. On the AP's Firmware Updates page change the update Repo to "skiphansen/OpenEPaperLink" and click change.
2. Click confirm repo change.
3. Click update now.
4. Confirm the update.
5. Wait for the update to complete and then click Reboot.
6. After the AP reboots navigate to the configuration page and enter your OpenWeatherMap API key, the clock save.

### Step 1: Change the update Repo to "skiphansen/OpenEPaperLink" and click change.

<img width="1074" height="868" alt="image" src="https://github.com/user-attachments/assets/dd386e20-5fbe-4e7b-9bf6-6854c1fe9648" />

### Step 2: Click confirm.

<img width="1074" height="868" alt="image" src="https://github.com/user-attachments/assets/14ff1f7b-a417-4e29-b3ca-0ad2ea52d45f" />

### Step 3: Click update now

<img width="1255" height="868" alt="image" src="https://github.com/user-attachments/assets/4d4148e9-abfd-409f-949f-cdb82a1875f5" />

### Step 4: Confirm the update.

<img width="1255" height="868" alt="image" src="https://github.com/user-attachments/assets/abfeb169-2b31-4993-880e-b3561d61fa59" />

### Step 5: Wait for the update to complete and then click Reboot

<img width="1255" height="868" alt="image" src="https://github.com/user-attachments/assets/3712ac87-085f-4de6-b5f9-30a0ee2a9d84" />

### Step 6: After the AP reboots navigate to the configuration page and enter your OpenWeatherMap API key, the clock save.

<img width="1255" height="868" alt="image" src="https://github.com/user-attachments/assets/97f1eb86-10c9-473d-a783-3a145c6bb6ce" />

If the setup page doesn't have an entry for the API key, clear your browser's cache and try again.

## OpenWeatherMap API Key

Sign up [here](https://openweathermap.org/api) to get an API key; it's free.

The OpenWeatherMap (OWM) weather forcast content uses the "One Call" which is 
only included in the "One Call by Call" subscription. 
This separate subscription includes 1,000 calls/day for free and allows you to 
pay only for the number of API calls made to this product.

Here's how to subscribe and avoid any credit card changes:
   - Go to <https://home.openweathermap.org/subscriptions/billing_info/onecall_30/base?key=base&service=onecall_30>
   - Follow the instructions to complete the subscription.
   - Go to <https://home.openweathermap.org/subscriptions> and set the "Calls per day (no more than)" to 1,000. This ensures you will never overrun the free calls.
