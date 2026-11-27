Only the v4 design of the FOC Stim is supported, since Howl connects to it over WiFi. Your phone running Howl and your FOC Stim device both need to be connected to the same WiFi network.

## Set up steps

1. If you did not already do so, complete the initial FOC Stim WiFi setup process in Restim (you can't do that in Howl). Your FOC Stim needs to be connected to your WiFi network and showing an IP address on its screen before continuing.
2. Add a "Foc Stim" output to the main "Outputs" section in Howl by pressing the plus icon and choosing it from the list.
3. Go into the settings for the FOC Stim output you just added (using the cog icon). Navigate to the "Device" tab. Change the IP address in the "FOC IP address" box so that it exactly matches the one shown on the screen of your FOC Stim. Close the settings page.
4. Connect Howl to the FOC Stim by tapping the red WiFi icon next to the FOC Stim output. When successfully connected, the icon should turn green, and the screen on the FOC should say "Playing".
5. Use Howl as normal and play whatever content you want.

**IMPORTANT** The FOC Stim does not use Howl's power level controls, and is turned up or down using the physical knob on the device instead. When you are playing a pattern, output will be sent to the FOC even if the power level in Howl is set to zero.

Howl will keep the FOC in "Playing" mode the whole time it is connected, even when nothing is playing. I chose this design to avoid issues when swapping between patterns in Howl quickly, since the FOC takes a while to change state.

## Electrode configuration and calibration

Only four phase mode (using all 4 connections on the FOC) is supported. You cannot use a triphase (3 electrode) configuration with Howl.

The expected electrode configuration is in ascending order from lowest (leftmost socket on the FOC) to highest (rightmost socket on the FOC).

I tested with the following setup (using Joanne's "Stairway to Heaven")
* Low (1st socket) -> perineum pad
* Mid-low (2nd socket) -> lowest loop on the stairway (around C + B)
* Mid-high (3rd socket) -> 2nd loop on the stairway (base of C)
* High (4th socket) -> top loop on the stairway ("sweet spot" just under tip of C)

Of course you can use any electrode configuration you like. But maintaining a similar "low to high" ordering is recommended, since any funscripts you play will be mapped accordingly.

Calibrate your electrodes as desired using the sliders in the "Device" tab (in the FOC Stim output's settings). They all start at maximum (0.0dB), and you should reduce any individual electrodes that feel too strong. You will typically not need to move the sliders very much, a reduction to -1 or -2 dB will often be enough.

I found it helpful to use the "Positional" conversion algorithm and play the pattern from the "Calibrate position" activity while adjusting the FOC's calibration sliders, since that produces smooth up and down strokes through all the electrodes. Don't actually do the positional calibration as it is not helpful on the FOC (leave it set to 0.5). It's just a useful test pattern.

## Settings

Most useful settings for the FOC Stim can be found in the "Device" tab. The other tabs have general settings that Howl offers for all output devices. Some general settings don't function very intuitively on the FOC because of the way we're translating patterns for it.

All of the FOC Stim specific settings are explained below.

### Electrode channel pairing

Sets which two electrodes are used to represent channel A in Howl's patterns (the other two that are not mentioned will form channel B). The effect is similar to moving cables around on a stereo device. But we can do this "rewiring" in software on the FOC Stim. Ignored when using the "Positional" algorithm, which is not channel based.

I like "Low pairs with Mid-high" when using the electrode setup mentioned above, but this setting is personal preference.

### Pattern conversion algorithm

This is a key setting and controls how Howl converts its stereo patterns into four phase output for the FOC Stim.

#### Dynamic (default)

Uses the electrodes you picked in "Electrode channel pairing" (1 & 2 by default) to represent channel A, and the others (3 & 4 by default) to represent channel B. Power is balanced between them according to the pattern that is being played.

We then apply an additional spatial effect on top where the balance within each electrode pair dynamically shifts around based on the difference between the two frequencies in our original stereo pattern. So sensations can converge (towards 2 & 3) or spread out (towards 1 & 4) as the pattern frequencies change.

This approach takes advantage of the fact that Howl's patterns often use different pulse frequencies on each channel. That works on stereo devices like the Coyote, but the FOC only outputs a single pulse frequency at a time and cannot fully reproduce that effect. However the FOC is capable of distributing current in many more ways than a stereo device, due to its per electrode control. So this strategy of turning some frequency effects into spatial effects allows all our pattern parameters to be represented, and produces more interesting true four phase output.

A **panning strength** parameter is available to adjust when the dynamic algorithm is selected. This controls how strong our extra spatial panning effect will be. Setting it to 0.0 disables the effect, resulting in output more like a stereo device, where both electrodes in a pair always have the same amplitude.

#### Positional (funscript specific)

The positional algorithm is designed specifically to be used with funscripts, and typically won't work well with other patterns. It's my attempt at implementing a more advanced positional effect specifically designed for the FOC that takes advantage of its individual electrode control.

A **sensation width** parameter is available when the positional algorithm is selected. This controls how wide the sensation feels. Low values create a sensation that's more intense and focused at a single position. Higher values spread the sensation out more, so that it also touches electrodes further away from the scripted position.

The positional algorithm is not necessarily always superior to dynamic for funscript use (either can be fun). Howl's funscript processing in general works best with "action based" funscripts. You might prefer Restim for "beat based" content.

### Maximum output current (amps)

Adjust the intensity of the output. The maximum setting of 0.12 is roughly equivalent to 100% volume in Restim (if playing a pattern at maximum power). Lower settings cap the output at a lower level.

### Target duty cycle

Sets what proportion of the time the FOC is active. At the default setting of 0.25, the FOC is firing wavelets 25% of the time, and is idle 75% of the time. Howl uses shorter pulses at high frequencies and longer pulses at low frequencies to try to maintain this proportion. This is partly for sensation reasons and partly to help with intensity balance across the frequency range.

Lower values transfer less energy to the user (potentially causing less densensitisation), but might not feel as good. So this setting represents a trade off.

Because the FOC hardware can only make pulses so short or long, the actual ratio can exceed this target (especially if using very high pulse frequencies over 100Hz).

### Maximum pulse width

Caps how wide pulses can be to a specific length in carrier cycles. Howl uses longer pulses at low frequencies due to the duty cycle logic explained above. If you find low frequency pulses feel a bit too punchy,  this value can be lowered to reduce their intensity.

## Known issues

Android OS power saving can cause the FOC to get disconnected when Howl is running in the background, or when browsing the player's "open file" dialog for more than a few seconds. This can typically be solved by disabling Android battery optimisations for Howl. On Samsung phones this option can be found under "Settings / Apps / Howl / Battery" -> set to "Unrestricted". Most Android devices will offer an equivalent setting, but it may be named or located differently.

Some things in the settings UI don't make a ton of sense because it was designed for simpler stereo devices with few built-in settings. For example all the FOC controls being crammed into the "Device" page, and electrode calibration being a device specific setting and not appearing under "Calibration".

## Firmware note

I have tested with FOC Stim firmware 2.0.3. The FOC firmware is still under active development, and newer major versions (e.g. 3.x.x) are expected to contain breaking changes. When a major firmware update is released, Howl will refuse to connect to it until I have done appropriate testing and updated the app accordingly.