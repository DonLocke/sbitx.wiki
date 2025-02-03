Here is the start of sBitx controls and their functions. It is a work in progress,


# Main Screen
### **Microphone & Frequency Settings**
- **MIC**: Adjusts  the microphone gain level [0-off to 50-max].
- **LOW**: Sets the low-frequency cutoff for audio processing in hz [50-5000].
- **HIGH**: Sets the high-frequency cutoff for audio processing in hz [5000-50].

### **Band Selection & Mode Controls**
- **MODE**: Displays and sets the current operating mode (e.g., USB, LSB, CW).
- **Band Buttons (10M-80M)**: Allows quick selection of frequency bands.
- **REC**: Toggles recording function (ON/OFF).
- **TUNE**: Toggles tuning function (ON/OFF).
- **RIT**: Toggles receiver incremental tuning (ON/OFF).
- **STEP**: Adjusts the frequency tuning step size.

### **Advanced Tuning & Display Controls**
- **MENU**: Toggles settings menu (ON/OFF).
- **SPLIT**: Toggles split frequency operation (ON/OFF).
- **VFO**: Selects active VFO (A/B).
- **SPAN**: Adjusts waterfall/spectrum span width.
- **AGC**: Adjusts automatic gain control settings.
- **BW**: Sets the RX filter bandwidth.
- **DRIVE**: Adjusts TX drive power.
- **IF**: Adjusts the intermediate frequency (RF) gain settings.
- **AUDIO**: Adjusts the audio level and settings.

### **QSO Logging Controls**
- **CALL**: Callsign of station in your QSO.
- **SENT/RECV/EXCH/NR**: Displays signal report and exchange details.
- **SAVE**: Saves log entry in the sBitx log.
- **WIPE**: Clears log entry from the screen only.
- **QRZ**: Queries call in the CALL field on QRZ via a web browser.
- **LOG**: Opens the sBitx logbook.

### **Transmit & Receive Controls**
- **TX**: Activates transmit mode.
- **RX**: Activates receive mode.

# Menu 1
### **Equalization & Audio Processing**
- **TXEQ**: Toggles the transmit equalizer (ON/OFF).
- **RXEQ**: Toggles the receive equalizer (ON/OFF).
- **EQSET**: Opens the equalizer settings menu.
- **COMP**: Adjusts the compression level for transmit audio [0-off to 9-max].
- **TXMON**: Adjusts the transmit monitor level playback through the speaker [0-off to 10-max].

### **Audio Filters & Noise Reduction**
- **NOTCH**: Toggles the notch filter to suppress interference (ON/OFF).
- **NFREQ**: Adjusts the notch filter frequency setting [60-3000].
- **BNDWTH**: Adjusts the notch width in Hz [60-1000].
- **DSP**: Toggles digital signal processing (ON/OFF).
- **ANR**: Toggles automatic noise reduction (ON/OFF).
- **BFO**: Adjusts the beat frequency oscillator to move internally generated birdies out of the receive passband [0-off, -3000 to 3000].

### **Antenna Tune Settings (external tuner use)**
- **TNDUR**: Adjusts the tune mode duration setting in seconds [2-30].
- **TNPWR**: Adjusts the tune mode drive level [1-100].

### **System Settings & Other Controls**
- **SET**: Opens the callsign settings menu for your call and grid.
- **WEB**: Opens the web interface in the local browser.
- **SPECT**: Adjusts the spectrum display mode (FULL/NORMAL).
- **VFOLK**: Toggles variable frequency offset lock (ON/OFF).
- **KBD**: Toggles the in-app keyboard input (ON/OFF).
- **ePTT**: Enables or disables the external PTT trigger [ON/OFF]. Requires QRO module from DuceRF.

# Menu 2
### **Waterfall & Scope Settings**
- **WFMIN**: Sets the minimum intensity level for the waterfall display [0-200, 100 default].
- **WFMAX**: Sets the maximum intensity level for the waterfall display [0-200, 100 default].
- **WFSPD**: Adjusts the waterfall speed [20-150].
- **SCOPEGAIN**: Adjusts the intensity level for the bandscope display [1-25].
- **SCOPESIZE**: Adjusts the size of the bandscope display [50-150].
- **SCOPEAVG**: Sets the averaging level for the bandscope display [1-15].
- **INTENSITY**: Adjusts the intensity of the bandscope display [1-10].

# Options
These options are available with a command string entered in the textbox console. You may need additional hardware for full functionality.
- **\epttopt on**: Enables or disables the external PTT trigger control in Menu 1.
- **\bstackposopt on**: Enables Indicators for the 4 last used frequencies in each band.
- **\smeteropt on**: Enables the experimental S-Meter based off IF audio gain level. Is calibrated to IF setting 52.
