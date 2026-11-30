# Main controls

Howl's main controls are displayed in the top section of the screen.
![Annotated controls](https://raw.githubusercontent.com/Amethyst-Sysadmin/Howl/master/screenshots/controls_annotated.png)

## Channel A/B power controls

The plus and minus buttons adjust the overall power on their corresponding channel up and down. The full range is 0 to 200. The maximum level you can turn the power up to is also governed by the power limit configured on the settings page (70 by default).

The step size for the power controls defaults to 1, but this can be increased on the settings page if you would like larger steps. A long press on the minus control allows power on the corresponding channel to be quickly set to zero.

When a pattern is playing, the background of the power controls section displays pulse meters. This gives a quick visual indication of what is being output on each channel. The height of the coloured bar shows the amplitude (pattern power). The colour of the bar gives a guide to the frequency between red (lowest frequency) and yellow (highest frequency).

## Mute output button

Toggles the mute function. When muted, Howl will not send any output to your device. This is useful if you need a short break, for example to adjust your electrodes.

Player time still advances when mute is on, allowing funscripts to remain in sync.

## Auto increase power button

Toggles a function that automatically increases the power periodically. The time delay between increases is configurable on the "Settings" page, and can optionally be different for each channel.

To help with safety and predictability, the auto increase will only happen when the following conditions are met: -
* The auto increase toggle button is on.
* Something is actively being played.
* Mute is off.
* Power on the channel is higher than zero (you must manually set the power to at least 1 before automatic increases will start).

The power level increases by 1 each time the configured delay elapses - this function does not use the configured power step size. This is by design and allows for the smoothest possible increase over time.

## Chart button

Toggles the display of pulse charts, which give a visual representation of what output Howl generated recently.

The button toggles between 4 chart modes:
* Off.
* Single: Shows one large chart including information from both channels.
* Dual: Separate charts for each channel.
* Quad: Separate charts for each channel, and separate charts for amplitude and frequency.

The X axis always denotes time. Y position signifies amplitude generally, or frequency for the specific frequency charts in quad mode. Colour signifies the channel and gives a rough guide to the frequency (with darker hues being lower frequencies).

In the dual and quad formats, charts related to channel A are displayed on the left, and charts related to channel B on the right.

Two different chart styles (point or line) can be selected using the "Chart style" option in the settings tab.

The charts record the last 7.5 (for the single chart) or 3.75 (for the other modes) seconds of data. The charts and meters always show 40 pulses per second, regardless of the actual pulse rate of the output device being used.

## Swap channels button

Toggles the channel swap feature. When active, the output on channel A and channel B is swapped. This is helpful if you connected your electrodes the wrong way round, or if you are playing a converted audio file that had different electrode placement to Howl's preferred setup.

It does not swap the power controls, only what is output (i.e. channel A power always controls Coyote channel A regardless of this setting). Channel specific options (such as those on the "Tweaks" page for each output) always apply to the channel they are labelled with, and do not swap.