![Image](https://github.com/drexjj/sbitx/blob/main/docs/Wiki-Resources/sBitx-Main_Screen_Guide-v4.301.png)

## 1: Header Info
This will display the current version of the sBitx software, your callsign & gridsquare, and the current date & time in UTC.

To update your callsign and/or gridsquare you can use the `SET` button in `MENU 1` (see [Menu Guide](sBitx-Menu)) or the `/MYCALLSIGN` and `/MYGRID` commands in the [Text field](#76-Text).

## 2: Mode
Displays and sets the current operating mode.

Available modes are: 
* LSB - Lower Side Band
* USB - Upper Side Band
* 2TONE - Test feature for measuring the transmitter distortion
* DIGI - Enables communication to external apps like fldigi & js8call
* FT8 - FT8 Digital mode
* CWR - CW Reverse
* CW - Continuos Wave (Morse Code)

## 3: Band Selectors
This is used to select the band to Recieve/Transmit on. Selecting the same band multiple times cycles through four different frequences within the band (Denoted by the `=---`, the `=` being the currently selected position).

For bands and transmit power for each band see [[sBitx Specifications|sBitx-V3-Specifications]].

## 4: Misc Controls
![Image](https://github.com/drexjj/sbitx/blob/main/docs/Wiki-Resources/sBitx-Misc_Controls_Guide-v4.301.png)

### 4.1: Record
Toggles the recording function (`ON`/`OFF`), recordings are available in `~/sbitx/audio` in WAV format.

### 4.2: Tune
Toggles the tuning function (`ON`/`OFF`), this transmits a CW tone for a duration (`TNDUR`) at a certain power level (`TNPWR`). This can be especially handy for setting up antenna tuners or tuning an amplifier driven by ePTT.
For more information see the [[Menu Guide|sBitx-Menu]].

### 4.3: RIT
Toggles receiver incremental tuning (`ON`/`OFF`), which allows the receive frequency to be offset by up to 25KHz from the transmit frequency. Used to compensate for stations that are off-frequency.

### 4.4: Step
Adjusts the frequency tuning step size from 10Hz to 100KHz.

## 5: Frequency Display
Shows the currently selected frequency and the alternate frequency, for more detaials see [VFO](#9.2-vfo).

## 6: Audio
Adjusts the output audio volume, 0-100. This only effects the speaker/headset volume, not the output to 3rd part applications.

## 7: Logging Controls
![Image](https://github.com/drexjj/sbitx/blob/main/docs/Wiki-Resources/sBitx-Logging_Controls_Guide-v4.301.png)

### 7.1: Callsign
Callsign of the station in your QSO.

### 7.2: Sent
The RST report sent to the station (i.e. `59`).

### 7.3: Recieve
The RST report received from the station (i.e. `59`).

### 7.4: Exchange
Information partaining to location or contest (i.e. on FT8 this will contain a 4 character grid square).

*This field is optional*

### 7.5: Number
Used for notes, such as contest number or other details.

*This field is optional*

### 7.6: Text
Used for CW/CWR or to enter commands. Commands can be triggerd by using the `CMD` button on the internal [keyboard](#12-keyboard), or by typing in `\` preceding the command.

For a complete list of comands see [sBitx Commands](sBitx-Commands).

### 7.7: Save
Saves log entry in the sBitx log.

### 7.8: Wipe
Clears log entry from the screen only.

### 7.9: QRZ
Queries call in the CALL field on QRZ via a web browser.

### 7.10: Log
Opens the sBitx logbook, for more detaials see [[sBitx Logbook|sBitx-Logbook]].

## 8: Menu
Cycles the settings menu (`1`/`2`/`OFF`), for more details see [[Menu Guide|sBitx-Menu]].

## 9: Advanced Tuning
![Image](https://github.com/drexjj/sbitx/blob/main/docs/Wiki-Resources/sBitx-Advanced_Tuning_Controls_Guide-v4.301.png)

### 9.1: Split
Toggles split frequency operation (`ON`/`OFF`). When turned `ON` the [VFO](#92-vfo) `A` is set to a receive and `B` is set to transmit.

### 9.2: VFO
Toggles between `A` and `B` Frequencies.

### 9.3: Span
This changes the size of the spectrum and the waterfall in the [Display](#10-main-display) between 25KHz and 2.5 KHz. Lower span value is reccomended for [[CW|sBitx-Controls-CW]] and [[Digital|sBitx-Controls-DIGI]] Modes.

### 9.4 Automatic Gain Control
Cycles the Automatic Gain Control between four modes: Slow, Medium, Fast, and Off. Fast is reccomended for [[CW|sBitx-Controls-CW]] operation.

### 9.5: Bandwidth
Sets the Bandwidth of the receiver. In [[SSB|sBitx-Controls-SSB]] Modes the bandwidth is set from 300Hz (i.e If `BW` is set to 2000 then audio passband will be from 300Hz - 2300Hz). In all other modes the bandwidth is centered on the selected frequency of the `PITCH` control.

### 9.6: Drive
Adjusts the percentage of maximum transmit power (1-100). For details on maximum transmit power per band, see [[sBitx Specifications|sBitx-V3-Specifications]].

### 9.7: Intermediate Frequency Gain
Adjusts the gain, you want to adjust this so that band noise is just above the baseline of the spectrum. Setting this too high will overload the reciever, and too low will reduce sensitivity.

## 10: Main Display
![Image](https://github.com/drexjj/sbitx/blob/main/docs/Wiki-Resources/sBitx-Display_Guide-v4.301.png)

*<p align="center">For display controls see [[sBitx Menu 2|sBitx-Menu#Menu-2]]</p>*

### 10.1: Console
The main text display, can be shown or hidden with the [[Spectrum Display|sBitx-Menu#18-spectrum-display]] setting on certain modes.
On startup, it will display your current version of the sBitx software, your callsign, gridsquare, and whether RTC (Real-time Clock) is detected.
During operation it will show different information based on your selected [Mode](#2-mode), alerts when recording is started or stopped, and when a log entry is saved.

### 10.2: Spectrum
Shows a portion of the surrounding frequency you have selected based on the [Span](#93-span) size. The green line denotes the [selected frequency](#5-frequency-display), and the shaded area represents the [bandwidth](#95-bandwidth). The green line will not move as you change frequencies, instead the entire span will shift.

### 10.3: Reception Strength
Displays the current recieved signal strength in decibels. 

### 10.4: Settings Display
This shows whether you have certain settings enabled or disabled. Enabled settings will be yellow, while disabled settings will show a translucent gray. For more information on settings, see [[Menu Controls|sBitx-Menu]].

| Icon   | Setting                   |
| ------ | ------------------------- |
| `COMP` | Audio Compression         |
| `NOTCH`| Notch Filter              |
| `TXEQ` | Transmit Equalizer        |
| `RXEQ` | Receive Equalizer         |
| `DSP`  | Digital Signal Processing |
| `ANR`  | Automatic Noise Reduction |

### 10.5: Waterfall
Shows the audio waveforms in time at the same scale as the [Spectrum](#102-spectrum) display. 

## 11: Macros & Band Specific Controls
The macros change based on the [Mode](#2-Mode) you have selected, for more detail about the controls & macros available in each mode see:
* [[SSB Controls|sBitx-Controls-SSB]]
* [[2TONE Controls|sBitx-Controls-2TONE]]
* [[DIGI Controls|sBitx-Controls-DIGI]]
* [[FT8 Controls|sBitx-Controls-FT8]] 
* [[CW Controls|sBitx-Controls-CW]]

## 12: Keyboard
Toggles the in-app keyboard (`ON`/`OFF`).
