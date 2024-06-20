Installing a Raspberry Pi image to your sBitx is required when you want to restore the original copy or upgrade to a new version.



### What's required?
* A Windows, Mac, or Linux computer
* A 32GB or larger SD card (such as the one you removed from the sBitx - Make a backup first!)
* A SD card reader
* The file that you want to install such as the one that can be downloaded here [https://github.com/drexjj/sbitx/releases/tag/sBitx-3025-64b-Prod](https://github.com/drexjj/sbitx/releases/tag/sBitx-3025-64b-Prod)
* A utility to write the image to the SD card (e.g., Raspberry Pi Imager, Balena Etcher, or Win32 Disk Imager)




## Procedure

### **Download and Install the Imaging Tool**
Choose one of the following tools and install it on your computer:

Raspberry Pi Imager: Download here [https://www.raspberrypi.com/software/](https://www.raspberrypi.com/software/)
Balena Etcher: Download here [https://etcher.balena.io/#download-etcher](https://etcher.balena.io/#download-etcher)
Win32 Disk Imager: Download here [https://win32diskimager.org/](https://win32diskimager.org/)


**### Prepare the SD Card**
Insert the SD card into your card reader and connect it to your computer. Make sure the SD card is detected and properly recognized by the system.

### Write the .img File to the SD Card

_**Using Raspberry Pi Imager:**_
Open Raspberry Pi Imager.
Click on "Choose OS" and select "Use custom" at the bottom.
Browse to and select the .img file you downloaded.
Click on "Choose SD Card" and select your SD card from the list.
Click "Write" to start the process.
Wait for the process to complete, then safely eject the SD card.

_**Using Balena Etcher:**_
Open Balena Etcher.
Click "Flash from file" and select the .img file.
Click "Select target" and choose your SD card.
Click "Flash" to start the writing process.
Wait for the process to complete, then safely eject the SD card.

_**Using Win32 Disk Imager:**_
Open Win32 Disk Imager.
Click the folder icon to browse and select the .img file.
In the "Device" dropdown, select your SD card.
Click "Write" to start the process.
Confirm any prompts and wait for the process to complete.
Safely eject the SD card when done.

_**Tips:**_
Ensure the SD card has enough capacity for the image.
Backup any important data on the SD card before writing the image, as this process will erase all existing data.
Make sure to safely eject the SD card after the writing process to prevent data corruption.

_**Troubleshooting:**_
If the SD card is not recognized, try using a different card reader or USB port.
Ensure that the .img file is not corrupted by verifying its checksum (if provided by the source).
Once the SD card is prepared with the image, insert it into your Raspberry Pi, power it on, and it should boot from the newly written image.