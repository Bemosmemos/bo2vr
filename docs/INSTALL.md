# Install and fixes

[← Back to the main page](../README.md)

*There is no public download yet. These steps are for the first public build.*

## Install

1. Download the newest zip from [Releases](../../../releases). Extract it to its own folder, not into the game folder.
2. Connect your headset to the PC. With a Quest, use Virtual Desktop.
3. Run `BO2VR.exe` and press **START VR**.
4. Put the headset on. Leave the launcher open while you play.

The game's window on your monitor gets very large. That's normal: it's the sharper picture for the headset. The launcher puts your own graphics settings back when the game closes.

**First time in:** press both sticks for a second to recenter. Hold the left menu button for half a second to open the settings.

**To remove it:** close the game and the launcher, then delete the BO2VR folder. BO2VR doesn't change the game's files.

## Tested on

| | |
| --- | --- |
| Headset | Meta Quest 3 |
| Connection | Virtual Desktop (VDXR) |
| Graphics card | AMD Radeon RX 7800 XT |

Touch, Index, Vive, Windows Mixed Reality, Reverb G2, Pico and Vive Cosmos/Focus 3 controllers have their buttons set, but only the Quest 3 has been used with the real game.

## Fixes

| Problem | Try this |
| --- | --- |
| It stutters | Run **Find my best picture**, pick a lower quality, or turn FSR on. All are under **Graphics** |
| Blurry picture | Pick **Quality** or **Ultra** in the launcher |
| The world looks wrong | Turn off the finer detail under **Graphics** |
| Wrong place or too low | Press both sticks for a second, then set your height in the settings |
| Near and far feel swapped | Press F11 to swap the eyes |
| The gun won't fire after a reload | Let the trigger go once |
| The game looks odd without VR | Open the launcher once more. It puts your own graphics settings back |

## HD textures (optional)

Press **PREPARE HD TEXTURES** in the launcher. The first press shows the time and disk space needed, the second starts. They are made on your PC from your own game files, which are only read. Expect several GB. Please don't share the `textures` folder: it's made from the game's artwork.

## Known limits

- You can't see your legs yet.
- Films in the middle of a mission play on a big screen in front of you.

## Reporting a bug

1. Close the game and **don't start it again yet**. The log starts over each time.
2. Take `bo2vr.log` from the BO2VR folder, and `bo2vr_crash.log` if it crashed. Check them for anything private.
3. [Open an issue](../../../issues) with the logs, your headset, graphics card and mission.

> [!CAUTION]
> Never post `bo2vr_parts.bin`. It holds code from the game.
