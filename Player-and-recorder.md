# Player

The "Player" tab contains Howl's central functionality, the media player and pulse recorder. Everything in Howl plays via the player, including features in other tabs like the generator and activities. Player settings such as playback speed can therefore be applied to these features.

The open button (folder icon) allows you to play back files that are stored locally on your device. HWL files and funscript files are currently supported. Your files need to be stored somewhere on your device that doesn't require any special permissions to access (I generally just use a subfolder inside "Documents").

## Player settings

### Playback speed
Controls the rate at which the player counts time, allowing most content Howl can play to be sped up or slowed down. The playback speed can be set from 0.25x to 4.0x, in increments of 0.25. For example setting this control to 0.5 will play at half speed. Setting it to 2.0 will play at double speed. 1.0 is the standard setting and plays at normal rate.

### Remote latency (seconds)
Configures the expected latency between Howl and remote clients like the "Howl Sync" Kodi add-on when loading funscripts or HWL files. The player will correct for this latency, so adjusting this control to an appropriate value should allow near perfect sync to be obtained. This setting is for remotely loaded files only, and has no effect on files you load locally from your Android device.

### Show sync fine tune
When enabled, a control will appear below the player allowing slight adjustments to Howl's playback position (up to +/- 0.5 seconds). This can be helpful if you are trying to sync up a local file you played manually with other content (for example a video). The sync adjustment is a temporary control and will reset to zero upon opening a new file. For correcting typical latency when using the Kodi add-on, use the persistent "Remote latency" setting instead.

# Recorder

Howl's pulse recorder is situated at the bottom of the "Player" tab, below the media player control. It is capable of recording output from anything Howl can play, and saving it as an HWL file for later use. This makes it easy to create your own custom patterns by combining any existing content.

## Recorder modes

The recorder has two different modes.

It's best to leave the recorder in passive mode when you are not using it. When in active mode, Howl uses a special playback mode that is pulse accurate rather than time accurate. This allows the recording of content like existing HWL files without quality loss. But this mode is worse for general playback, since funscripts will no longer stay in sync with videos, and all timing effects such as latency compensation are disabled.

### Passive (switched off)

The last 2 minutes of output are continuously recorded to a circular buffer. This means that if you're playing one of Howl's highly random activities and happen to get a pattern you really like, it isn't gone forever once the pattern changes. You can simply head over to the recorder and save the recent output, allowing you to play it again later, or make your favourite part into a loop.

### Active (switched on)

Allows you to create your own custom recording (up to 2 hours). You can record anything that Howl can play, for example generator patterns, or parts of other HWL files. This allows you to combine different content into a custom pattern that's perfect for you.

When in active mode a dedicated toggle button turns recording on and off. This allows you to "punch in" and "punch out" at the right points when playing back a file, in order to capture the part you want. You can also just leave it toggled on if you want to record everything the player plays.