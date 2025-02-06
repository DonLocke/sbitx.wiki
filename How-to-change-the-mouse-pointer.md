This procedure will change the mouse pointer in the sBitx app (not the web version)

### What's required?
* The native keyboard app on the sBitx
* External mouse (required) and keyboard (optional)


### Procedure

1. Open the sBitx app
2. Locate the TEXT field under the CALL/SENT/RCV
3. Press the KBD Off button to open the keyboard
4. Press the CMD button
5. Type **\MP CROSSHAIR**
6. Press Enter

Other options that you can type in step 5.

**\MP LEFT**

**\MP RIGHT**

**\MP BLANK**


The default is **\MP LEFT**




***

The **sBitx 64 bit v3.1 - BTS** image contains an application that automatically hides the mouse pointer on idle. You can restore the default functionality with this script.

Open terminal then copy/paste this command and reboot.
```console
cd Downloads && sudo wget https://github.com/drexjj/sbitx/raw/main/mouse-restore && sudo chmod +x mouse-restore && ./mouse-restore
```

