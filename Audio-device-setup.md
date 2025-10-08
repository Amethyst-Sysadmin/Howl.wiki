### Audio device setup notes

Howl's default settings are mostly aimed towards the Coyote 3. When using with an audio based device I suggest changing (in "Settings"): -
* Channel A/B power limit: 200 (to remove the arbitrary limit)
* Power control step size A/B: 10 (sets bigger steps so you don't need to press plus 200 times to get max volume)

The audio output volume is scaled by the power levels in the app, so it's expected that you will just get silence when the channel power is set to 0. I went with that approach because some users wanted more fine grained volume control, and it makes it possible to use the auto increase feature with audio devices.

Howl supports two different methods of audio output that you can choose between: -
* Wavelet - the output is comprised of wavelets, which are short bursts of a faster fixed frequency carrier wave. This is similar to the technique used by Restim, but with a different implementation that targets stereo output rather than triphase interactions. This is a more modern and theoretically safer method that may require less energy transfer to achieve a particular level of sensation. It tends to work best with devices that directly pass through audio and do not add extra processing (e.g. most DIY stereostim devices).
* Continuous - we output a continuous sound wave with a varying frequency. This is more similar to the traditional approach used by estim audio files, and might be better suited to devices that add their own processing (for example the 312 and 2B).

A good range of additional options are provided for both methods, allowing aspects like the frequencies used and the shape of the underlying waves to be set to your liking. I don't personally have an audio-based device, so the defaults are likely to not be very well tuned (and what works best is probably different between devices anyway). You'll probably want to experiment with the different output methods and parameters to see what's best for you.

Keep in mind that some wave shapes transmit more energy than others (e.g. a square wave will be much stronger than a sine wave), and it's easy to just have a preference towards the more powerful output. You'd need to account for that and also adjust power levels to feel more equal in order to fairly compare between shapes.