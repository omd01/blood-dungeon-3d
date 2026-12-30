# Blood Dungeon 3D

A first-person dungeon shooter written in [Blood](https://github.com/anomalyco/blood) 0.0.28 for Windows.
The graphics card traces every pixel through solid 3D shapes, with soft shadows, wet reflections and dusty air.
Every level, surface, monster and sound is made by code: there are no asset files and no libraries.

Install Blood, then build and run it:

```powershell
blood build dungeon3d.main -o blood-dungeon-3d.exe
.\blood-dungeon-3d.exe
```

The first start takes about ten seconds while the graphics driver compiles;
later ones take two or three. It needs a graphics card with OpenGL 4.3.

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
- Monsters notice you from much closer when you crouch. Gunfire wakes those nearby.
- Barrels explode and set each other off.

If it runs slowly, set Picture to Low in the settings. Automatic adjusts the detail by itself.

## Change it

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
