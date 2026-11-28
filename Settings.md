Documents all of the settings available in Howl's main "Settings" tab.

# Power

## Power limit

Limits the main power level to the selected value. The maximum output power level in Howl is 200.

## Power step size

Sets how much the power level changes by when you use the large plus/minus buttons to change the channel A or B power. The default is 1. This is a convenience setting for users who like to use high power levels, allowing them to be reached without having to press the adjustment buttons as many times.

## Power auto increase delay

Sets how long the auto power increase feature will wait between power level increases.

# Funscript

The funscript settings are explained on the dedicated [[Funscripts]] wiki page.

# Remote access

## Allow remote access

This setting enables Howl's remote access API, allowing it to be controlled by other software, such as the Howl Sync Kodi add-on. Remote access is disabled by default.

## Remote access key

Sets the access key that other software uses to authenticate with Howl's remote access API. This acts as a basic security measure. The key is set to a random 12 character string by default.

Use of the API on unsecured networks is not recommended, since the access key is sent in plain text, so an attacker could easily obtain it.

# Charts & meters

## Chart style

Sets whether the optional charts on Howl's main control panel are displayed using points (showing each individual pulse) or continuous lines.

## Show power meters

Whether to show animated pulse meters for each channel on Howl's main control panel. Disabling the meters may be helpful to users who find animations distracting, and also reduces Howl's battery usage (as display refreshes by the meters or charts are a large factor in that).

## Show funscript meters

Whether to show meters for each axis on the player when a funscript file is loaded.

# Misc

## Show debug log tab

When this setting is enabled, a "Debug" tab becomes visible, located to the right of "Settings" on the main tab bar (on narrower devices you may need to scroll the bar to see it). The debug tab shows various information from Howl's internal log, which can sometimes be useful for troubleshooting issues.

## Reset everything

The "Reset everything" button acts as a global settings reset and clears all saved settings in all sections of the app (including deleting all output devices). The only exception is the remote access options, which are preserved to help users avoid the nuisance of having to type their API key into other apps again.
