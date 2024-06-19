Installing a new Raspberry Pi image on your sBitx is used when upgrading to the 64 bit version as provided here, restoring from a backup, or resetting your radio back to the factory settings. The sBitx is unique as it is both a transceiver and a computer that contains an underlying operating system (like Windows). Copying an image file to the internal SD card is the equivalent of reformatting your hard drive in a traditional computer.

More information on SD card images is available at [https://www.raspberrypi.com/documentation/computers/getting-started.html](https://www.raspberrypi.com/documentation/computers/getting-started.html)

### What is a Raspberry Pi image?
A Raspberry Pi image is a complete snapshot of an operating system and its configured state designed to run on a Raspberry Pi computer such as the one inside your sBitx.

### Purpose
Raspberry Pi images are preconfigured, SD card backups used to set up the Raspberry Pi quickly. They provide all necessary software and configurations needed to run specific applications and tasks. Think of it as a full hard drive backup such as those used in a traditional computer.

### Format
The images are typically provided as **.img** files, which can be written to a SD card or other storage medium that the Raspberry Pi uses to boot.

A typical Raspberry Pi image includes:
* The base operating system (Raspberry Pi OS)
* Pre-installed software packages
* System configurations specific to the sBitx hardware
* Any additional applications used or required by the sBitx


### Using Images

Images can be downloaded from various sources, including the official Raspberry Pi website, third-party providers (such as developers for the sBitx), or custom-built by users.

Tools like Raspberry Pi Imager or Balena Etcher are used to write the **.img** file to an SD card.

Once the image is written to the SD card, it can be inserted into the Raspberry Pi. Upon powering on, the Pi will boot from this image.



