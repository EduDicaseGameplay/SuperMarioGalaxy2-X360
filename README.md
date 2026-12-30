# Super Mario Galaxy 2 for Xbox 360

**English** | [Português](README.pt-BR.md)

A native, unofficial port of the Wii game to RGH/JTAG Xbox 360 consoles. It is an Xbox 360 program, not an emulator.

![File select](screenshots/01-file-select.png)
![Prologue](screenshots/02-prologue.png)
![Bowser](screenshots/03-bowser.png)
![Peach's Castle](screenshots/04-castle.png)
![Sky Station](screenshots/05-sky-station.png)
![Goombas](screenshots/06-goombas.png)

*Captured on a real Xbox 360, from a development version.*

## Status

In development. The current version is **0.4.2**, tested on a real console for almost 5 minutes: no crash, no sound gaps,
and close to 60 FPS almost all the time. An earlier version ran for 25 minutes without crashing.

### What's new in 0.4.2

- **Sound:** fixed a fault that could leave the whole game silent. The console log of this test shows no gaps
- **Performance:** the giant Bowser scene in the prologue is slow for about 20 seconds instead of a full minute
- **Smoothness:** fixed 0.4 second pauses seen every 10 seconds in version 0.4.1
- **Controls screen:** the opening screen now shows the Xbox 360 controller, in all four languages

### Known issues

- The giant Bowser scene still drops to about 24 FPS at its heaviest moment
- Short pauses when entering some scenes
- Most of the game has not been played on a real console yet

## Features

- Up to 1280×720, in 16:9 or 4:3
- English, Spanish, French and Brazilian Portuguese
- Xbox controller, with Xbox buttons shown in the game
- Right stick as the Wii Remote pointer
- Vibration
- In-game menu for language, resolution, sound, brightness and controls

## Controls

| Xbox 360 | Action |
|---|---|
| Left stick | Move |
| Right stick | Pointer (hold LB: camera) |
| A | Jump, confirm |
| B or RT | Shoot Star Bits, back |
| X or Y | Spin |
| LT | Crouch |
| RB | Center the pointer |
| R3 | Camera behind Mario |
| D-pad | Camera |
| START / BACK | + / − |
| L3 + R3 | Port settings |
| BACK + START for 2 seconds | Quit |

## Important

This repository has no game files, no executable and no source code.
The port is based on the USA version of the game and needs files from your own copy.

## Credits

- **FaceShip**: PC port of the game, the main technical reference (GPL-3.0-or-later)
- **SoftwareAura LLC**: Super Mario Sunshine port for Xbox 360, base of the graphics and part of the sound (MIT)
- **Luigi's Mansion decompilation project**: reference data for the translation tools (CC0)
- **Aileron**: font of the settings menu (CC0)

Super Mario Galaxy 2 belongs to Nintendo. This is a fan project, not affiliated with Nintendo or Microsoft.
