## Controls
![Image](https://github.com/drexjj/sbitx/blob/main/docs/Wiki-Resources/sBitx-CW_Controls_Guide-v4.301.png)

### 1: Escape
Interrupt the transmission and clear it any queued text.

### 2: Words per Minute
Sets the speed of the CW encoder and decoder [`1`-`50`].

### 3: Pitch
Sets the transmit and recieved tone [`100`-`3000`], adjusting this will move the pitch line on the [[Spectrum Display|sBitx-Main-Screen#102-Spectrum]]. The decoder will pickup anything within 100Hz and display it in the [[Console|sBitx-Main-Screen#101-Console]].

### 4: CW Delay
Sets the time in milliseconds that it takes to switch to recieve from transmit.

### 5: CW Input
Sets the type of key being used for input (`STRAIGHT`, `LAMBIC A`, `LAMBIC B`).

### 6: Sidetone
Sets the sidetone volume [`0`-`100`] in `5` step increments.

### 7: Macros
CW Macros can be activated by clicking the button or pressing the corresponding function key. This will initait the encoder to transmit CW at the selected [Words per Minute](#2-Words-per-Minute). CW Macros can be adjusted in `~/sbitx/web/CW1.mc`, for more information see [[Macro Customization|sBitx-Macro-Customization-Guide]].

## Tips

### Keys
If you don't have a key, the PTT button on your microphone can be used as a `STRAIGHT` key.

### CW Reverse Mode
CW Reverse (`CWR`) mode is the same as CW except the signal is transmitted on LSB. This is useful for cross mode contacts, such as to other stations operating on LSB.

### Hunting
1. Adjust the [[Step|sBitx-Main-Screen#44-step]] to 1KHz
2. Adjust the [[Bandwidth|sBitx-Main-Screen#95-bandwidth]] to 1KHz

The key is to have a wide bandwidth, if you use a small bandwidth like 200Hz while your step size is 1Khz, this will result in 800Hz of skipped frequency when you step!

### Decoding
1. Adjust the [[Span|sBitx-Main-Screen#93-span]] to 6kHz or less.
2. Adjust the [[Bandwidth|sBitx-Main-Screen#95-bandwidth]] to 400Hz or lower.
3. Tune the signal so it aligns with the [Pitch](#3-pitch) line at the center of the passband.
4. Adjust the [Words per Minute](#2-words-per-minute) to roughly match the signal's speed. While the speed doesn't need to be exact, it must be adjusted for decoding to work.

## Troubleshooting

### Decoder
If you notice that you can hear the signal well but the decoder isn't working well it could be that your [Pitch](#3-pitch) or [Words per Minute](#2-words-per-minute) is not correctly set.

The CW decoder is not effected by the [[Bandwidth|sBitx-Main-Screen#95-bandwidth]] setting, that is purley for audio. The decoder has a static 200Hz bandwidth centerd on the [Pitch](#3-pitch) line.
