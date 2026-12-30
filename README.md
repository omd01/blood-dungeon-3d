# Blood Dungeon 3D

A first-person dungeon shooter written in [Blood](https://github.com/anomalyco/blood) 0.0.28 for Windows.
The graphics card traces every pixel through solid 3D shapes, with soft shadows, wet reflections and dusty air.
Every level, surface, monster and sound is made by code: there are no asset files and no libraries.

![The portal, lit blue in a torchlit dungeon](pictures/portal.jpg)

| | | |
|---|---|---|
| ![Two armoured brutes](pictures/brutes.jpg) | ![A barrel exploding](pictures/explosion.jpg) | ![Two ghouls attacking](pictures/ghouls.jpg) |

## Play it

1. Download the zip from the [latest release](https://github.com/omd01/blood-dungeon-3d/releases/latest) and unpack it.
2. Run `blood-dungeon-3d.exe`.

You need 64-bit Windows and a graphics card with OpenGL 4.3. It has been tried on Windows 11 with an RTX 3050.

- **"Windows protected your PC"**: the program is not signed, so Windows may warn you. Choose *More info*, then *Run anyway*, or build it yourself.
- **"VCRUNTIME140.dll was not found"**: install Microsoft's [Visual C++ runtime](https://aka.ms/vs/17/release/vc_redist.x64.exe).
- The first start takes about ten seconds while the graphics driver compiles; later ones take two or three.

On levels 1 to 4, find the rune and reach the portal. On level 5, kill the Blood Lord.

| Key | Action |
|---|---|
| WASD | Move |
| Mouse | Look |
| Left button / Space | Fire |
| Right button | Aim down the sights |
| R | Reload |
| V | Strike with the gun: breaks an attack |
| F | Flashlight |
| Shift / Ctrl | Run / crouch |
| 1, 2, 3 or the wheel | Pistol, shotgun, rifle |
| Esc | Pause and settings |
| F11 / F3 | Full screen / frame rate |

- Shots to the head do more than twice the damage.
- Crouch to get much closer before monsters notice you. Gunfire wakes those nearby.
- Barrels explode and set each other off.

If it runs slowly, set Picture to Low in the settings. Automatic adjusts the detail by itself.

## Build it

Install [Blood](https://github.com/anomalyco/blood), then:

```powershell
blood test --engine native
blood build dungeon3d.main -o blood-dungeon-3d.exe
```

| File | What it does |
|---|---|
| `game.blood` | Rules, weapons, monsters. Damage, speed and health are near the top |
| `level.blood` | Random maps, and the maps of distance and light |
| `shader_scene.blood` | The shapes and lighting, in GLSL |
| `shader_base.blood`, `shader_post.blood` | Stone surfaces; smoothing and film look |
| `draw.blood`, `hud.blood`, `gl.blood` | Sends the scene to the graphics card; text and map; OpenGL |
| `sound.blood` | Makes and mixes the sound |
| `main.blood`, `win.blood` | Menus, settings and keys; the window |
| `bot.blood` | The bot that plays behind the title screen and in the tests |
| `shots.blood` | `--shot FILE SEED STEPS play,foe0,gun1` saves pictures without a window |

## Author

Made by **Om Dahale** ([@omd01](https://github.com/omd01)), using Claude Opus 5.6, an AI model by Anthropic, to write the code.

## Licence

[MIT](LICENSE), copyright 2026 Om Dahale. Use it, change it and share it, as long as the licence stays with it.

The built game includes parts of Blood's standard library, whose licences are in [licenses/blood](licenses/blood).
