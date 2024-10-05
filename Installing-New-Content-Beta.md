**NB: Always remember to clear your browsers cache after updating OEPL firmware !**

## Updating ESP32-S3 Firmware

If you are already running a beta release from this repo you can simply navigate to the
firmware update page and click "Update Now!", otherwise update the ESP32-C6 first [see below](https://github.com/skiphansen/OpenEPaperLink/wiki/Installing-New-Content-Beta#install-esp32-c6-beta-firmware)
and then update.

![new_content_update_now](https://github.com/user-attachments/assets/5a598315-d279-4a98-a156-1f995e1ee4ce)

and then confirm the update.

![new_content_update_confirm](https://github.com/user-attachments/assets/fb4718f7-1396-4827-b693-48e67cf26af1)

## Install ESP32-C6 Beta firmware

1. Update the Yellow (aka Mini V3) or Mini V4 AP to the latest release.
2. Change the update Repo to "skiphansen/OpenEPaperLink"
4. Download the beta version OpenEPaperLink_esp32_C6.bin from https://github.com/skiphansen/OpenEPaperLink/releases 
and save it to the root of the AP.
5. Deselect the "download latest version" option on the update page.
6. Update the ESP-C6.
6. Update the ESP-S3 and filesystem.

## Update the Yellow (aka Mini V3) or Mini V4 AP to the latest release

![select_update](https://github.com/jjwbruijn/OpenEPaperLink/assets/4642629/a9c8dd5e-22ac-47cc-826c-3b70b9d06047)

Make sure to update the ESP32-C6 with the "download latest version" checked even
if your C6 is current.

This downloads the firmware.json, bootloader.bin and partition-table.bin files which will be needed later.

![update_c6](https://github.com/jjwbruijn/OpenEPaperLink/assets/4642629/0735d75a-8e84-4f48-ae1d-c5fe1a1efeac)

## Download OpenEPaperLink_esp32_C6.bin and save it to the root of the AP.

First delete the standard release OpenEPaperLink_esp32_C6.bin downloaded automagically earlier.

![delete_c6](https://github.com/jjwbruijn/OpenEPaperLink/assets/4642629/001dd79f-14a2-49a1-a872-47745e503032)

Now download the beta and save it somewhere.

![save_c6](https://github.com/jjwbruijn/OpenEPaperLink/assets/4642629/c3420ece-af93-4a95-abd3-c5aabcf9368a)

Now that you have it on your PC upload it to the AP.

![upload_c6](https://github.com/jjwbruijn/OpenEPaperLink/assets/4642629/69717793-8d63-4fba-95c9-cff77ddde5ee)

Deselect the "download latest version" option on the update page and then click
the "Update ESP32-C6" button to update the C6 to the beta version.

![update_c6](https://github.com/jjwbruijn/OpenEPaperLink/assets/4642629/2c73be5b-cce4-4f46-a315-9f9543a2a931)
