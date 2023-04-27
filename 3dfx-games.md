# Introduction

3dfx Interactive was an American computer hardware company headquartered in San Jose, California, founded in 1994, that specialized in the manufacturing of 3D graphics processing units, and later, video cards. It was a pioneer in the field from the late 1990s until 2000.

The company's original product was the Voodoo Graphics, an add-in card that implemented hardware acceleration of 3D graphics. The hardware accelerated only 3D rendering, relying on the PC's current video card for 2D support. Despite this limitation, the Voodoo Graphics product and its follow-up, Voodoo2, were popular. It became standard for 3D games to offer support for the company's Glide API. -- [[Wikipedia](https://en.wikipedia.org/wiki/3dfx_Interactive)]

**3dfx support is implemented from DOSBox Staging 0.82 onwards.** [[Reference](https://github.com/dosbox-staging/dosbox-staging/pull/2410)]

## Notes

- There are a few games that just need a dedicated executable to run in 3dfx mode. Best example would be **Tomb Raider** as you simply have to drop the 3dfx binary in the game directory and run it.

- Some other games require the 3dfx driver `GLIDE2X.OVL` to be present either in the game's directory or in the `PATH`. You can download a copy that will work with most games ([here](https://github.com/dosbox-staging/dosbox-staging/files/11247639/GLIDE2X.zip)). Simply drop the file in your game's folder after patching your game for 3dfx support.

- Do **NOT** modify any `DOS4GW.EXE` or other executables as it will prevent the 3dfx version from running. 

- 3dfx versions require slightly more RAM to run therefore it's recommended to go with at least 32MB or even 64MB to be safe.

```ini
[dosbox]
memsize = 64
```

---
**Note #1**: Only DOS games are listed below. Windows 9x-only games will not be added.

**Note #2**: The following list is not exhaustive hence feel free to participate in adding more games.

| Game  | DOS   | Win9x   | `GLIDE2X.OVL` <br> required? | Comments |
| :---  | :---: | :---:   |           :---:              |  :---:   |
| [Archimedean Dynasty] | ✔️ | ✔️ | ✔️ | Alt name: Schleichfahrt / Requires **patch 1.120**. |
| [Battle Arena Toshinden] | ✔️ | ❌ | ✔️ |
| [Blood] | ✔️ | ✔️ | ✔️ | Requires 64 MB of RAM. Sprites only. |
| [Carmageddon] | ✔️ | ❌ | ✔️ | 3dfx patch can be found on the Splat Pack CD add-on. |
| [Descent II] | ✔️ | ✔️ | ✔️ | Requires **patch 1.2**. |
| Dreams to Reality | ✔️ | ✔️ | ✔️ | Only HUD is visible, black screen otherwise. |
| Dungeon Keeper | ❌ | ✔️ | ❌ |
| EF2000 (Special Edition) | ✔️ | ✔️ | ✔️ |
| Elder Scrolls, The: Redguard | ✔️ | ✔️ | ✔️ |
| [Extreme Assault] | ✔️ | ❌ | ✔️ | Requires **patch 1.2.3**. |
| Extreme Tennis | ✔️ | ✔️ | ✔️ | Alt name: Tie Break Tenis 98 |
| [Fatal Racing] | ✔️ | ❌ | ❌ | Alt name: Whiplash |
| Fun Tracks | ❌ | ✔️ | ❌ | Alt name: Ignition |
| Furcol | ✔️ | ❌ | ✔️ |
| GTA | ✔️ | ❌ | ✔️ |
| GTA: London 1969 | ✔️ | ❌ | ✔️ |
| JetFighter III Classic | ✔️ | ❌ | ✔️ |
| JetFighter: Full Burn | ✔️ | ❌ | ✔️ |
| Lands of Lore: Guardians of Destiny | ✔️ | ✔️ | ✔️ | Requires **patch 1.30**. |
| MDK | ❌ | ✔️ | ❌ |
| MechWarrior 2 | ❌ | ✔️ | ❌ | Requires the 3dfx edition. |
| MechWarrior 2: Mercenaries | ❌ | ✔️ | ❌ | Requires the 3dfx edition. |
| NASCAR Racing 2 | ✔️ | ✔️ | ✔️ |
| NIRA Intense Import Drag Racing | ✔️ | ✔️ | ✔️ |
| Prost Grand Prix 1998 | ✔️ | ❌ | ✔️ |
| Pyl | ✔️ | ✔️ | ✔️ |
| Quake | ❌ | ✔️ | ❌ |
| Scorched Planet | ❌ | ✔️ | ❌ |
| [Screamer 2] | ✔️ | ❌ | ✔️ | 3dfx patch can be found on Screamer Rally CD. |
| Screamer Rally | ✔️ | ❌ | ✔️ |
| [Shadow Warrior] | ✔️ | ❌ | ✔️ | Requires 64 MB of RAM. Sprites only. |
| Star Fighter | ✔️ | ✔️ | ❌ | Requires **patch 1.15**. |
| SWIV 3D | ❌ | ✔️ | ❌ |
| Time Warriors | ✔️ | ✔️ | ✔️ |
| [Tomb Raider] | ✔️ | ❌ | ❌ |
| UEFA Champions League 1996/97 | ✔️ | ✔️ | ❌ |
| VR Soccer '96 | ✔️ | ❌ | ✔️ |
| XCar: Experimental Racing | ✔️ | ✔️ | ❌ | Crash. |

[[Top]]

---
[Top]: 3dfx-games

[Archimedean Dynasty]: https://soggi.org/files/misc/game-patches/Archimedean-Dynasty_3dfx.7z
[Battle Arena Toshinden]: https://archive.org/download/TSDUPGRD
[Blood]: https://soggi.org/files/misc/game-patches/Blood-Registered_1.0-1.20-3dfx.7z
[Carmageddon]: https://soggi.org/files/misc/game-patches/Carmageddon_3dfx.7z
[Descent II]: https://soggi.org/files/misc/game-patches/Descent-II_3dfxR6.7z
[Extreme Assault]: https://soggi.org/files/misc/game-patches/Extreme_Assault_1.2.3.7z
[Fatal Racing]: http://www.pcuf.fi/~lahdeaho/files/fatfx.zip
[Screamer 2]: https://www.philscomputerlab.com/screamer-2--bleifuss.html
[Shadow Warrior]: https://archive.org/details/SW3DFX11
[Tomb Raider]: https://www.philscomputerlab.com/tomb-raider.html