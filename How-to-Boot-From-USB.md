Do you want to try the new 64 Bit version without opening the case on your sBitx and removing/replacing the SD card? Here is how to do it as provided by VK3PYE.


***


### On your computer..

First up, you will need a 32Gb or 64Gb USB Flash Drive and then install the Operating System (OS) on it.

Go here to find the latest 64Bit version of the OS by JJ and team : https://github.com/drexjj/sbitx

To install the OS image, I prefer to use the Official "Raspberry Pi Imager" found here : https://www.raspberrypi.com/software/ 

With the "Raspberry Pi Imager", you can go into the advanced menu and set up your wifi and other things before the install of the OS image. Don't forget to turn SSH on!

When it's finished with the OS install, put the USB Flash Drive to one side for now ...



### Now it's over to your sBitx for some work.

You will need to use an external keyboard with your sBitx - USB or wireless - to do the following after opening a terminal window. The Terminal icon can be found on the "Task Bar" of the OS. Use your finger on the sBitx screen if you don't have a mouse (did the cat get it?) ...

1) In the terminal, type "sudo raspi-config" (without the quotes) and this will open up the configuration program.

2) Use the keyboard cursor keys and select "Advanced Options"

3) Use the keyboard cursor keys and select "Boot Order"

4) Use the keyboard cursor keys and select "USB Boot" (newer versions have "NVMe/USB Boot")

* NOTE: If this step fails with an error, you will need to update your bootloader and select the latest version. 
    * Connect your sBitx to a working network
    * Press 8 from raspi-config main screen to update, then reboot.
    * Launch raspi-config again and Use the keyboard cursor keys and select "Advanced Options"
    * Select Bootloader Version
    * Select "Use Latest Version of boot ROM software", then reboot

5) If step (4) succeeded, then reboot your Raspberry Pi with the USB Flash Drive inserted.  Don't be impatient at this point as a new OS can take a couple of minutes to complete the first time you boot it.

Once your system has booted, copy and past the IMPORTANT files for your sBitx over to the new sbitx folder in your HOME directory.

Huh? "Important Files"? ... yes, and you will find them on the original microSD card when you open it up in the file explorer. They are in the **sbitx/data** folder and the **sbitx/web** folder.



LAST NOTE:  You can take the USB Flash Drive out and boot from the internal microSD card again if you wish to. Be aware that it will take about 30 seconds for the boot routine to complete when there is no USB Drive inserted.


