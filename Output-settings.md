Explains the general output settings that Howl makes available for all types of device.

# Calibration tab

## Frequency range

Sets the minimum and maximum frequency that Howl can use during playback. The full range of frequencies between these values may be used for output, depending on the pattern that is playing.

Everything Howl plays is mapped in real-time to the frequency range you've set. So any content that is playing can be made to use higher or lower frequencies simply by adjusting the range.

For most types of device this frequency represents the number of pulses per second.

## Power balance

Allows you to adjust the power balance between channels A and B in order to make them feel equally strong at the same numbered power setting. It works very similarly to the balance control on an old stereo. Moving the slider left shifts the balance towards A (with B getting weaker). Moving the slider right shifts the balance towards B.

This setting is particularly useful when one channel feels much stronger than the other (e.g. if you are using a very conductive metal electrode on one channel). It can be used to balance them out.

The "Calibrate power" activity has a pattern to help you adjust this setting.

## Frequency balance

The two sliders allow you to adjust the balance between high and low frequencies on each channel. If you are finding that either high or low frequencies feel too strong, you can use this setting to create a different balance that is more to your liking.

Moving the slider left of the centre shifts the balance towards low frequencies (high frequencies get weaker). Moving the slider right of the centre instead shifts the balance towards high frequencies (low frequencies get weaker).

The "Calibrate frequency" activity offers several different test patterns to help you adjust this setting. I suggest trying the "Swap" pattern, which flips between the highest and lowest frequencies, and adjusting the frequency balance slider until they feel equally powerful.

## Amplitude scaling

Allows all output from the device to be scaled down. This is useful for users with multiple output devices. For example a user with two Coyotes could use this setting to turn one of them down.

Users with a single estim device should generally leave this control at the default 1.0 and adjust intensity with the main app power controls instead.

## Positional effect curve

Howl uses positional panning effects whenever you play funscript files (and in certain activities) to give the illusion of stimulation occurring in a certain position. For example, for a position at the very bottom, only channel A plays. For a position in the centre, both channels play equally.

This slider adjusts how Howl calculates the positional effect, so that whether one or both channels are playing, you still feel the correct intended strength. This makes the positional effect more convincing.

The "Calibrate position" activity has a pattern to help you adjust this setting. While playing the test pattern, adjust the slider until the slow strokes feel even throughout, with the middle having the same intensity as the top and bottom.

# Tweaks tab

The tweaks tab contains various advanced settings that will not often be needed by typical users.

## Amplitude feel

Changes the amplitude curve. Values above 1.0 will make more use of higher amplitudes, values below 1.0 will make more use of lower amplitudes.
The formula used is amplitude^(1.0/feel), where the original pattern amplitude is a value between 0.0 and 1.0.

## Frequency feel

Changes the frequency curve. Values above 1.0 will make more use of higher frequencies, values below 1.0 will make more use of lower frequencies.
The formula used is frequency^(1.0/feel), where the original frequency is a value between 0.0 and 1.0 (representing the lowest to highest output frequencies).

## Flat frequency adjust

Provides a flat frequency adjustment up or down. For example if we would have played the lowest frequency (0.0) and the frequency adjustment is set to 0.1, we will instead use frequency 0.1, which is 10% of the way up the available frequency range. Large flat adjustments will often cause significant clipping to the top or bottom of the range.

This adjustment is mainly useful to developers and pattern creators, for answering questions like "Would this pattern feel better if I made the channel A frequency a bit lower?"

## Invert frequencies

This inverts all the frequencies on the relevant channel. So if we would have played the lowest frequency, we will instead play the highest frequency (and vice versa).

This can be a fun setting for users with multiple devices, since you can use it to make them have opposite frequency behaviour, so one outputs low frequencies while the other one goes high.

# Device tab

If present, the device tab contains settings that are specific to the output device you're using. These are typically explain on the wiki page for that device.
