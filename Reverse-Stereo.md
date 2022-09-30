Herafter a list of games that reverse the stereo channels due to bugs in their sound driver implementations. These can be easily fixed by setting the lineout mode of the affected channels to `reverse` via `MIXER` commands as described [here].

|     Game    |  Status | `SB16.DIG` location | Comments |
|    :---:    | :---:   |     :---:     |  :---:     |
| ACiD Tetris | :question: |
| Albion | ✔️ |  `<gamedir>/DRIVERS/` |
| Archimedean Dynasty | ✔️ | `<gamedir>/SFX/DRV/` | Alt Name: Schleichfahrt |
| Dungeon Keeper | ✔️ |  `<gamedir>/SOUND/` |
| Elder Scrolls Legend: Battlespire | :question: |
| Fade to Black | ✔️ |  `<gamedir>/DATA/DRIVERS/` |
| Genewars | ✔️ |  `<gamedir>/SOUND/` |
| GTA | ✔️ |  `<gamedir>/GTADOS/` |
| Magic Carpet 1 | :question: |
| Magic Carpet 2 | ✔️ |  `<gamedir>/GTADOS/` |
| MechWarrior 2 | ✔️ |  `<gamedir>/SND/` |
| Mortal Kombat 3 | ✔️ |  `<gamedir>/DRIVERS/` |
| Mortal Kombat Trilogy | ✔️ |  `<gamedir>/` |
| Settlers 2 | ✔️ |  `<gamedir>/DRIVERS/` |
| Star Wars Tie Fighter | ❌ |   | No patching required. Has a persistent setting to swap the channels (run `imuse.exe`). |
| System Shock | ✔️ |  `<gamedir>/SOUND/` | Game does include an option to swap stereo channels yet it will not be saved on next launch. |
| Terra Nova | ✔️ |  `<gamedir>/SOUND/` |
| X-COM Apocalypse | ❌ |   | No patching required. Has a persistent setting to swap the channels. |
| X-Men: Children of the Atom | ✔️ |  `<gamedir>/` |

---

[here]: Sound-issues#reverse-stereo