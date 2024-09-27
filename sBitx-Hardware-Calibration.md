There are three sBitx models, available in two hardware configurations. The DE and V2 models feature a 40-watt amplifier using IRFZ24N MOSFETs, while the V3 model features a 25-watt amplifier using IRF510 MOSFETs. At one point, conversion kits were offered to upgrade older models with IRF510 MOSFETs.

In earlier revisions like the DE and V2, power calibration was done using a built-in software function called TXCAL. However, this procedure is not compatible with the V3 model or converted units using IRF510 MOSFETs because of the MOSFET and power handling changes.

All three models read and store the calibration data in a file named **hw_settings.ini** located in the _**home/pi/sbitx/data**_ folder which is read by the sBitx at every startup of the app. Each band in the file contains values for the frequency range and a scale factor, which compensates for non-linearities in the RF amplifier chain. Essentially, the scale value determines the amount of power the amplifier will output.

Here is an example of the 80M band configuration in the file.
```console
[tx_band]
f_start=3500000
f_stop=4000000
scale=0.0042
```


***

### This procedure outlines the calibration process of the V3 model and converted models. While not a precise method, it will provide a good starting point. Achieving exact alignment requires additional diagnostic equipment and measurements at specific test points on the mainboard.


### What's Required?
* sBitx transceiver
* Internet connection to the transceiver
* 50 Ohm Dummy Load capable of handling at least 50 watts
* External wattmeter (preferred)
* External keyboard/mouse (optional)
* V3 Powercal Editor app
```console
cd ~/Downloads && wget https://github.com/drexjj/sbitx-ham-apps/raw/main/v3powercal -O v3powercal && chmod +x v3powercal && ./v3powercal

```



## Procedure
1. Connect the wattmeter and dummy load to the sBitx via the BNC jack in the following order: sBitx → wattmeter → dummy load.
2. Power on the sBitx transceiver.
3. Download and open the V3 Powercal Editor and the sBitx app.
4. Start the sBitx app and set the frequency to 3750, Mode to CW, PITCH to 700, Drive to 100, WPM to 1, AGC OFF, then type "t" in the text box.
5. Observe the power output on the wattmeter. If you missed the reading, press "t" again.
6. In the V3 Powercal Editor, adjust the Scale field incrementally, either increasing or decreasing the value. After each adjustment, press Save.
7. Close and restart the sBitx app, then test the new values.
8. Repeat steps 4 through 7 for each frequency listed in the chart below, and remember to press **SAVE** in the V3 Powercal Editor after each adjustment.

Note: Make small changes in the V3 Powercal app,  and repeat the steps 4 and 6 until the desired output is achieved. Generally, a higher scale increases output power unless oversaturation occurs.


| FREQUENCY | MAX WATTS |
|----------|----------|
| 3750    | 25   |
| 5330.5    | 25   |
| 7150    | 25   |
| 10125    | 25   |
| 14175    | 20   |
| 18118    | 18   |
| 21225    | 15   |
| 24940    | 12   |
| 28850    | 10   |



***

### If you are using an unmodified DE or V2, then please follow this procedure. **DO NOT DO THIS ON MODIFIED HARDWARE OR V3 MODELS!**


## Procedure
1. Connect the wattmeter and dummy load to the sBitx via the BNC jack in the following order: sBitx → wattmeter → dummy load.
2. Power on the sBitx transceiver.
3. Open the sBitx app.
4. Enter `\txcal` in the text box and do not touch the radio while this is in progress.
5. Wait until the CW tone stops (there should be one long tone per band).
7. Close and restart the sBitx app, then test the readings on your wattmeter.
