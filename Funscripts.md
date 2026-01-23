Funscript files are normally used with single axis "stroker" type toys. They contain a series of timestamps and positions that tells the stroker how to move. They are typically enjoyed alongside a video, with the motions reflecting what's happening in the video.

Howl plays funscripts by converting that series of motions into output suitable for a stereo estim device in real-time. Key features of our algorithm include: -
* A positional panning effect between both channels so that actions feel like they're taking place in the right positions.
* Amplitude scaling based on continuously calculated velocity and acceleration values. Slower movements will feel more gentle, and common script embellishments like rapid small movements have a natural feel.
* Can compensate for latency in order to get correct sync between the video and your estim device output (when using our Kodi add-on).
* Various tweakable parameters to tune the output to your liking.

## Funscript type

Howl's algorithm is designed for the most common type of funscript, where the actions it contains represent up/down movements (the same funscripts that a stroker toy would use).

Funscripts designed for Restim will not work well, as it uses them in a different way (they represent the various parameters that its algorithm uses rather than vertical movements).

## Funscript playback tips

Use Howl's suggested electrode setup (where channel A feels lower down than channel B), otherwise the positions of actions won't feel right.

The most convenient way to use funscripts is through the [[Howl Sync add-on for Kodi|Kodi-add‐on]]. That allows Howl to automatically play funscripts that accompany videos, and to automatically sync its playback position with Kodi's video player. If you aren't using the Kodi add-on, you'll just need to have the .funscript files on your device, and manually press the play button at the same time as you start the video on whatever device you're using to view that.

Howl always tracks time exactly in real-time from when you pressed the play button, so as long as your player is also correct in this regard, it should not go out of sync during file playback. Use the "Mute pulse output" function if you need to make adjustments to your electrodes - this stops sending pulses, but the file keeps playing so it will remain in sync.

Avoid having Howl's recorder in active (switched on) mode when playing back funscripts. Recording mode is not time accurate, so they will not stay in sync, and remote latency adjustment will not work.

I found "action based" funscripts (where the motion corresponds to the physical actions in a video) gave a more immersive and enjoyable experience compared to other types (that might follow the beat of the music for example). But this is by no means a requirement, any funscript should play.

Keep in mind that funscripts are originally for physical "stroker" devices, which cannot just jump instantly from the bottom to the top like an estim device can, and will have a maximum movement speed. So even a very well written script cannot always mirror a video perfectly, because the author will have been working within these limitations. That being said, there are also some really bad funscripts around that just aren't synced very well. So do try a few!

## Advanced funscript settings

This section explains the function of all the advanced funscript settings Howl offers (found in the player settings). Tweaking these is not required and the default settings are expected to work well in most cases.

**Scaling (boosts slower movements)**
Our algorithm generally gives faster movements in funscripts a higher output power than slower ones. This control adjusts what power level we assign to slow or medium speed movements. At 0 the power is directly proportional to movement speed, so a movement at 0.5 strokes per second gets 1/10th of the power of a movement at 5 strokes per second (this is generally bad since slow strokes get very low power and will be hard to notice). At 1 there will be no difference between fast and slow movements - everything is full power and all dynamic range is lost.

The default value of 0.75 has been carefully considered and should give good results with most funscripts. This setting controls an exponent rather than a linear value, so small adjustments will have a big impact. For example try 0.7 if you would like a bit more dynamic range, or try 0.8 if you want more powerful slow movements than the default.

**Positional effect strength**
This adjusts the strength of the positional effect that Howl uses to "pan" between the channels when playing funscripts. At 0 there is no positional effect, and both channels always have the same power level. At 1 there is the maximum possible positional effect, with only channel B used for funscript positions at the very top, and only channel A used for positions at the very bottom.

The default value is 1. If you are only using a single channel setup, 0 will give you the best result, as the positional effect cannot work in a single channel configuration.

**Remote funscript latency (seconds)**
This setting configures the expected network latency between the Kodi Sync add-on and Howl when funscripts are loaded remotely. The player will correct for this latency, so adjusting this control to an appropriate value should allow near perfect sync to be obtained.

This setting only affects remotely loaded funscripts and will be ignored if you load a funscript file manually from your Android device.

**Amplitude algorithm**
Selects the algorithm that Howl will use to calculate the output power levels when playing a funscript.
* Default: A good choice for most content, has the most convincing positional effect.
* Penetrative: Blends in additional noise on channel B for lower positions that would normally be almost entirely on A with the default algorithm. The concept is that it might possibly better match activities like penetrative sex or a blowjob, where the higher point (B) is inside something, so should probably still have stimulation even when the overall position is lower down towards A.

**Frequency algorithm**
Selects the algorithm that Howl will use to calculate the output frequency when play a funscript.
* Position: The frequency is the same as the position the "stroker" device would have when playing the funscript. So low positions will always have a low frequency, and high positions will always have a high frequency.
* Varied: The frequency is based on simplex noise generated by Howl, and will vary smoothly over time. It's essentially random, so may give more interesting output, but it's completely unrelated to what's happening in the funscript.
* Blend: Blends together output from the "Position" and "Varied" algorithms in the configured ratio. It's an attempt to find the "sweet spot" where the output frequency has enough randomness to be interesting, but is also influenced by what's happening in the funscript.

**A/B frequency time offset (position algorithm only)**
Take channel A's position (and resulting frequency) from the configured amount of time in the past. Channel B still uses the current time. This often results in us playing slightly different frequencies on both channels, which may give a more pleasing effect.

The default value is 0.1. Values in the range of 0.0 to 0.2 seem to give the best results, too large a time difference often just results in things feeling weird and out of sync.

**Frequency vary speed (varied/blend algorithm only)**
Controls how quickly the frequency noise Howl generates moves around. Frequencies will shift around the range slowly at low values, or quickly at high values.

**Blend ratio (blend algorithm only)**
Controls what proportion of the "Position" algorithm and the "Varied" algorithm to blend into the final result. 0.0 is the same as just using "Position". 1.0 as the same as just using "Varied". 0.5 is a 50/50 split between the two algorithms.