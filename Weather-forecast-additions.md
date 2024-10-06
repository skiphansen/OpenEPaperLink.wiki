## Timestamps

Timestamps can be enable if desired.

![weather_time_stamp](https://github.com/user-attachments/assets/86bb12c0-7d77-422b-9243-57b845bdbb49)

## Timestamp format

By default the month, day, hour and minute when the forecast was updated is displayed with no additional annotation.
This can be changed in the AP's Settings page if desired.  For example a label and be added before the time and
the timestamp might be the day of week instead of the month and day.

![timestamp_format](https://github.com/user-attachments/assets/93a3c836-7e3b-42dc-bcf8-afb5b23bb92d)

Refer to the documentation on the [strftime](https://pubs.opengroup.org/onlinepubs/009695399/functions/strftime.html) function 
documentation for a complete list of available format strings.

Some common ones are:

- %a The abbreviated name of the day of the week.
- %A The full name of the day of the week.
- %b The abbreviated month name.
- %B The full month name.
- %d The day of the month.
- %H The hour using a 24-hour clock.
- %I The hour using a 12-hour clock.
- %m The month.
- %M The minute.
- %p Either "AM" or "PM".


## Additional Content

Additional content can be optionally added to the weather forecast on larger displays.  When additional content is added a condensed version of the weather forecast displayed at the top of the screen and the additional content is displayed below it.

For example:

![kay](https://github.com/user-attachments/assets/915546a7-8417-47a4-b2e8-401c053b47d5)

## Configurating Additional Content

To add additional content simply select the desired additional content from the dropdown box.

Currently the only choice is "Quotes from Adafruit" but other options are planned.

![weather_forecast_additional_content](https://github.com/user-attachments/assets/b85e1dd3-b762-48cd-acb5-94a1352282f8)

