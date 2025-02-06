You can change the colors of the textual elements in the local and web interface to your liking. Here is a starting point.

You can use this color picker to help choose your colors. [https://rgbcolorpicker.com/0-1](https://rgbcolorpicker.com/0-1)

### To change the web interface colors:

1. Open **home/pi/sbitx/web/style.css** in a text editor.
2. Search for the word "color" then change the values to better suit your needs.
3. Make the changes you want and save then close the file.
4. Reopen the web link version sBitx

Note: Some of colors are in "float RGB" saturation format where 0 is NO color and 1 is 100% color. The format is {RED,GREEN,BLUE}. For example, pure gray is {0.5,0.5,0.5}, pure yellow is {1,1,0}, and pure white is {1,1,1}.


### To change the local interface colors:

Note: This involves a few more steps including recompiling the sBitx binary after modification.

1. Open **/home/pi/sbitx/sbitx_gtk.c**
2. Search for **float palette** and/or **struct font_style font_table**
3. Here is an example of the default color conditions in the file. They are in RGB saturation format where 0 is NO color and 1 is 100% color. The format is {RED,GREEN,BLUE}. For example, pure gray is {0.5,0.5,0.5}, pure yellow is {1,1,0}, and pure white is {1,1,1}.

```console
float palette[][3] = {
        {1,1,1}, // COLOR_SELECTED_TEXT   WHITE
        {0,1,1}, // COLOR_TEXT   CYAN
        {0.5,0.5,0.5}, //COLOR_TEXT_MUTED   GRAY
        {1,1,0}, // COLOR_SELECTED_BOX   YELLOW
        {0,0,0}, // COLOR_BACKGROUND   BLACK
        {1,1,0}, //COLOR_FREQ   YELLOW
        {1,0,1}, //COLOR_LABEL   MAGENTA
        //spectrum
        {0,0,0}, //SPECTRUM_BACKGROUND   BLACK
        {0.1, 0.1, 0.1}, //SPECTRUM_GRID   DARK GRAY
        {1,1,0}, //SPECTRUM_PLOT   YELLOW
        {0.2,0.2,0.2}, //SPECTRUM_NEEDLE   DARKER GRAY
        {0.5,0.5,0.5}, //COLOR_CONTROL_BOX   GRAY
        {0.2, 0.2, 0.2}, //SPECTRUM_BANDWIDTH   DARKER GRAY
        {0,1,0}, //COLOR_RX__PITCH   GREEN
        {0.1, 0.1, 0.2}, //SELECTED_LINE   DARK BLUE
        {0.1, 0.1, 0.2}, // COLOR_FIELD_SELECTED   DARK BLUE
        {1,0,0}, //COLOR_TX_PITCH   RED

**AND**

struct font_style font_table[] = {
	{FONT_FIELD_LABEL, 0, 1, 1, "Mono", 14, CAIRO_FONT_WEIGHT_NORMAL, CAIRO_FONT_SLANT_NORMAL},
	{FONT_FIELD_VALUE, 1, 1, 1, "Mono", 14, CAIRO_FONT_WEIGHT_NORMAL, CAIRO_FONT_SLANT_NORMAL},
	{FONT_LARGE_FIELD, 0, 1, 1, "Mono", 14, CAIRO_FONT_WEIGHT_NORMAL, CAIRO_FONT_SLANT_NORMAL},
	{FONT_LARGE_VALUE, 1, 1, 1, "Arial", 24, CAIRO_FONT_WEIGHT_NORMAL, CAIRO_FONT_SLANT_NORMAL},
	{FONT_SMALL, 0, 1, 1, "Mono", 10, CAIRO_FONT_WEIGHT_NORMAL, CAIRO_FONT_SLANT_NORMAL},
	{FONT_LOG, 1, 1, 1, "Mono", 11, CAIRO_FONT_WEIGHT_NORMAL, CAIRO_FONT_SLANT_NORMAL},
	{FONT_FT8_RX, 0, 1, 0, "Mono", 11, CAIRO_FONT_WEIGHT_NORMAL, CAIRO_FONT_SLANT_NORMAL},
	{FONT_FT8_TX, 1, 0.6, 0, "Mono", 11, CAIRO_FONT_WEIGHT_NORMAL, CAIRO_FONT_SLANT_NORMAL},
	{FONT_SMALL_FIELD_VALUE, 1, 1, 1, "Mono", 11, CAIRO_FONT_WEIGHT_NORMAL, CAIRO_FONT_SLANT_NORMAL},
	{FONT_CW_RX, 0, 1, 0, "Mono", 11, CAIRO_FONT_WEIGHT_NORMAL, CAIRO_FONT_SLANT_NORMAL},
	{FONT_CW_TX, 1, 0.6, 0, "Mono", 11, CAIRO_FONT_WEIGHT_NORMAL, CAIRO_FONT_SLANT_NORMAL},
	{FONT_FLDIGI_RX, 0, 1, 0, "Mono", 11, CAIRO_FONT_WEIGHT_NORMAL, CAIRO_FONT_SLANT_NORMAL},
	{FONT_FLDIGI_TX, 1, 0.6, 0, "Mono", 11, CAIRO_FONT_WEIGHT_NORMAL, CAIRO_FONT_SLANT_NORMAL},
	{FONT_TELNET, 0, 1, 0, "Mono", 11, CAIRO_FONT_WEIGHT_NORMAL, CAIRO_FONT_SLANT_NORMAL},
	{FONT_FT8_QUEUED, 0.5, 0.5, 0.5, "Mono", 11, CAIRO_FONT_WEIGHT_NORMAL, CAIRO_FONT_SLANT_NORMAL},
	{FONT_FT8_REPLY, 1, 0.6, 0, "Mono", 11, CAIRO_FONT_WEIGHT_NORMAL, CAIRO_FONT_SLANT_NORMAL},
	{FF_MYCALL, 0.2, 1, 0, "Mono", 11, CAIRO_FONT_WEIGHT_NORMAL, CAIRO_FONT_SLANT_NORMAL},
	{FF_CALLER, 1, 0.2, 0, "Mono", 11, CAIRO_FONT_WEIGHT_NORMAL, CAIRO_FONT_SLANT_NORMAL},
	{FF_GRID,   1, 0.8, 0, "Mono", 11, CAIRO_FONT_WEIGHT_NORMAL, CAIRO_FONT_SLANT_NORMAL},
};
```

After you are finished modifying the file, save and close it. Then open terminal and run:

```console
cd sbitx && ./build sbitx
```