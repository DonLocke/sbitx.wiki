## This page has been deprecated due to the availability of a new Pi image.


The sBitx 64 bit project consists of a Raspberry Pi SD card image called the production or "Field Day" version.

This version will be supplemented by periodic updates rather than requiring a new SD card flash and disassembly of your radio.

All Available patches are located below.





## Patch 1 _sb64prodpatch0624_ for the sBitx 64 bit release, code name, "Field Day"



### What's required?
* USB mouse
* Valid internet connection
* sBitx



### To install on your system:

Open the web browser on your sBitx to this wiki page.

Open terminal and copy/paste this line below, then press enter.

```console
cd ~/Downloads && wget https://github.com/drexjj/sbitx-ham-apps/raw/main/sb64prodpatch0624/patch1.sh -O patch1.sh && chmod +x patch1.sh && ./patch1.sh

```

Reboot your system after the install is complete.


### Change List:

- Reorganizes the menu items for sBitx, sBitx Toolbox, and Freedv to the Ham Radio menu
- Adds a shortcut to the Ham Radio menu on the desktop
- Removes the sBitx, sBitx Toolbox, and Freedv shortcuts from the desktop
- Adds sBitx and sBitx Toolbox shortcuts to the menu bar
- Installs Audacity for voice keyer