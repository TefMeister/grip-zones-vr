# Grip Zones: move and resize where the hand can grip a gun in VR

<img src="docs/window.png" width="420">

A small desktop window for VR gun handling. **It works with Visceral RE8 (Resident Evil Village VR), and since 2026-11-30 with our VR port of The Darkness (one zone there: where the left hand docks on the gun; tested on the OpenXR Simulator, not worn yet)**;
it is meant to grow to more games as we mod them. Every place the left hand can take hold of a gun is a zone:
grabbing the magazine, the well where a magazine goes back in, and the slide, pump or bolt. Each zone has sliders: forward /
back, up / down, right / left, and its size. Move one and the zone moves on the gun in the game at once, together with its sphere
when "SHOW THE SPHERES ON THE GUN" is ticked. The − and + buttons step half a centimetre, easier than dragging with a VR pointer.

Each zone's title says live how far the hand is from it and how close it needs to be, and turns green when the hand is inside.
**THIS GUN** sets the gun in hand only; **ALL GUNS** sets the default every gun uses unless it has its own. **RESET** gives a
zone back to the mod's own numbers; **FORGET THIS GUN'S ZONES** (click twice) does that for the whole gun.

Made 2026-10-25 for tuning the zones inside the headset: Window View hangs this window in VR, the same way as Hand Poser.
The controller, through Window View (the same as Hand Poser since 2026-11-24): **LT** on a part ticks its section box (the left stick then walks the sliders of every ticked section), **left stick** picks a slider (a yellow frame), **right stick** tunes it, or every ticked slider in the ticked sections (left / right −1 / +1, up / down −5 / +5, held repeats), **A** ticks the picked slider, **B** unticks the section's sliders, **X** undo / **Y** redo on the last slider used only (the window's one ↶ ↷ pair does the same), and while a grip holds a window nothing here moves. Not worn yet. Only the helper window you clicked last answers the buttons (Hand Poser, Grip Zones, Gun Poser, Animation & Timing):
a click anywhere in it is enough, so ticked boxes in the other windows stay still. Until one is clicked, all answer.
The same sliders are in the game's REFramework menu under "Visceral RE8 grab zones".

**Setting a zone from outside the window (2026-11-23).** Write `zones_remote.json` into the game's
`reframework\data\visceral_re8` folder: `{"seq": 7, "zone": "slide", "forward": 4.0, "up": 2.5, "size": 9.0}` (centimetres,
the sliders' own meaning; a new `seq` each time; `"group": "all"` for the default every gun uses). The open window applies
it like a slider move and answers in `zones_remote_done.json`. Made for sessions with robot hands and nobody at the
mouse. `[verified-live 2026-11-23, Village, n=2: the SYG-12's magazine zone moved and sized, seen in the game's own numbers]`

**Another game than Village (2026-11-30).** A game's mod joins by keeping the same two files in a folder it creates beside
the game's program, `reframework\data\grip_zones\`: it reads `zones.json` (per gun over "default", each zone's `x`, `y`,
`z`, `r` in metres) and writes `zones_state.json` a few times a second: `{"game": "...", "gun": 124, "only": ["grip"],
"zones": [{"key": "grip", "on": true, "r_cm": 20.3, "hand_cm": 4.5}]}`. `only` names the zones that game has; the window
shows no other box. The window follows whichever game is running. `[verified-live 2026-11-30, The Darkness on the simulator, n=1]`

## Get it

The newest is **v1.9** (2026-12-14): [GripZones-v1.9.zip](https://github.com/TefMeister/grip-zones-vr/releases/download/v1.9/GripZones-v1.9.zip),
check it against `SHA256SUMS.txt` on the [release page](https://github.com/TefMeister/grip-zones-vr/releases/tag/v1.9).
Unzip it, right-click
`install.ps1` and choose **Run with PowerShell**. A **Grip Zones** icon appears on the desktop; no administrator rights
are needed. The game half (the plugin that tests the hand and the script that draws the spheres) is part of Visceral RE8
itself; without it the window opens but has nothing to move. With the [Lanes](https://github.com/TefMeister/lanes-plugin)
plugin for Claude Code you can get it from `/lanes:setup` instead.

Or build it yourself: `build.bat` (only the C# compiler that ships with Windows), then
`dist\GripZones.exe --selftest build\selftest` (no game needed), then `install.ps1`.

## "Unknown Publisher"

Grip Zones is not signed with a paid certificate, so Windows may call it "Unknown Publisher", and PowerShell may ask before it runs `install.ps1` from a downloaded zip. That is expected for a small free tool and it is safe to go on: choose **Run** (or right-click the zip, **Properties**, tick **Unblock**, then unzip again).

## Taking it off

Close it, then delete the folder `%LOCALAPPDATA%\Programs\GripZones` and the **Grip Zones** icon on the desktop. Its settings are in `%APPDATA%\GripZonesVR`, which Weapon Poser shares: delete that folder only when neither is used any more. The zones you saved sit in each game's own folder (under `reframework\data`) and belong to that game's mod: leave them, unless you are taking the mod off too.

## How it works

- The window writes `reframework\data\visceral_re8\zones.json` in the game folder: per gun ("3042") over "default", each
  zone's offset from its joint in the gun's axes (metres) and its radius (metres), plus `_visual.show` for the spheres.
- Visceral RE8's plugin (`zones.cpp`) re-reads that file within a third of a second of any change and tests the hand against it.
- Its in-game script (`visceral_re8_zones.lua`) draws the spheres and writes `zones_state.json` four times a second:
  the gun in hand and, per zone, its size and how far the hand is from it. The window reads that for its live lines.

`app\Json.cs` is copied from [Hand Poser](https://github.com/TefMeister/hand-poser-vr).

Moved out of the Visceral RE8 repo into its own on 2026-10-27, with its history, and renamed from Grab Zones
to Grip Zones the same day (its old settings come along by themselves). The in-game menu keeps its old name,
"Visceral RE8 grab zones", until the mod is next changed.

## Tested

`dist\GripZones.exe --selftest`: the zone file rules, 18 checks since the second game came in, all pass (2026-11-01; again 2026-11-12 for v1.5, 2026-11-14 for v1.7, 2026-11-25 for v1.8 and 2026-12-14 for v1.9).
`test\nav_test.py` (the controller layout against a pretend game and pretend controllers): all pass (2026-12-14). Used inside the headset through
Window View to tune Visceral RE8's zones since 2026-10-25.

## Virus scanners may flag this download

We asked about 74 virus scanners about this download (version v1.9, asked 2026-12-26). Most find nothing, and neither does Windows' own scanner. These flag it as possibly not safe:

- `GripZones-v1.9.zip`: Kingsoft: malware.kb.c.902; Malwarebytes: MachineLearning/Anomalous.100%

Every label above is a general one, a guess from the file's shape, not the name of one particular known virus. Small, new programs without a paid maker's certificate get such labels, and so do tools that reach into a running game. We do not pay for a certificate, so this will likely stay.

What you can do:

- Read the source in this repository; the download is built from it.
- Ask the scanners yourself: look the file's fingerprint (SHA-256) up at virustotal.com.
- A newer version is a new file and can get other answers than the ones above.
- If your own virus scanner stops it, do not switch the scanner off for us. Open an issue here instead.

Fingerprint of `GripZones-v1.9.zip`: `05b2074c6f525a82b99988ca1d20c175d1ef25c5dc450467ebd2f6b1f988d3f2`

## Credits

- **praydog**, [REFramework](https://github.com/praydog/REFramework), which runs the game half.

If you should be credited here and are not, open an issue on this repository and it will be fixed.

## Licence

MIT for everything in this repository that we wrote.

## Gun Poser

Gun Poser, the window that aims and moves the gun in the right hand, was part of Grip Zones for one day (v1.1 and v1.2). It
has its own page now: [gun-poser-vr](https://github.com/TefMeister/gun-poser-vr). It writes the same numbers
as Grip Zones' "the gun in the right hand" entry, so the two windows always agree.

(Dock Poser, the docked left wrist, was a window here for one night; it is now the **LEFT HAND, DOCKED** box in [Hand Poser](https://github.com/TefMeister/hand-poser-vr).)
