Backing up your configuration files will save a lot of headaches and time when changing/reloading/upgrading your sBitx operating system.


***

### Files, Purpose, and Location
* **hw_settings.ini**
  * Power output calibration data that is unique to each sBitx mainboard.
  * Located in _/home/pi/sbitx/data_

* **user_settings.ini**
  * Callsign and bandstacking frequency data
  * Located in _/home/pi/sbitx/data_

* **sbitx.db**
  * QSO logs
  * Located in _/home/pi/sbitx/data_

* **"filename".mc**
  * Macros such as those used in FT8 and CW modes
  * Located in _/home/pi/sbitx/web_


***

These files below can be backed up manually until I update the EZData utility.


* **"filename".wav**
  * Voice Recording files used with Voice Recorder
  * Located in _/home/pi/sBITX-toolbox/data_

* **wsjtx_log.adi**
  * WSJTX QSO Log
  * Located in _/home/pi/.local/share/WSJT-X_

* **js8call_log.adi**
  * JS8Call QSO Log
  * Located in _/home/pi/.local/share/JS8Call_

* **logbook.adif**
  * fldigi QSO Log
  * Located in _/home/pi/.fldigi/logs_

* **macros.mdf**
  * fldigi Macros
  * Located in _/home/pi/.fldigi/macros_


* **wsjtx_log.adi**
  * JTDX QSO Log
  * Located in _/home/pi/.local/share/JTDX_



***

### What's required?
* A USB storage drive 1GB or larger
* USB mouse
* sBitx


### Procedure

Some of files can be backed up easily by using the sBitx-Toolbox application called EZ Data.

1. Power on the sBitx
2. Insert your USB storage drive into an open port on the sBitx
3. Open sBitx-Toolbox, then open **EZ Data**
4. Select Refresh and find your USB drive
5. Press the "Backup Files To The Selected USB Drive" button and wait for a dialog stating it completed.


### Alternate Procedure

These files can be backed up by opening file manager and copying them to the USB storage drive. with right click, then copy/paste.

1. Power on the sBitx
2. Insert your USB storage drive into an open port on the sBitx
3. Open file manager and go to the directory (folder) as described above
4. Open file manager again and go to /media/pi/"name of USB storage drive"
5. Copy and paste the files from the sbitx folder(s) to the USB storage drive with right click actions.



Note: You will need to copy, at minimum, the **hw_settings.ini** file when changing operating systems or reflashing the SD card.
