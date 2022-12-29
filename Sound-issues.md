<details>
  <summary>Table of index (click to expand)</summary>

- [CD Audio too loud/can't hear sound effects](#cd-audio-too-loud--cant-hear-sound-effects)
- [HMI setup with GUS](#hmi-setup-with-gus)
- [Reverse stereo](#reverse-stereo)
- [Sound Blaster-specific](#sound-blaster-specific)
- [Sound drivers](#sound-drivers)

</details>

---
# CD audio too loud / can't hear sound effects
This is likely caused by the game overriding the Sound Blaster mixer's volume settings. This can be disabled via `sbmixer = false`. [[Reference](https://github.com/dosbox-staging/dosbox-staging/issues/474)]

[Wipeout] (Psygnosis, 1995) is a good example. The best way to configure the game is as follows:

``` ini
[sblaster]
sbmixer = false

[autoexec]
imgmount D ~/DOS/D/Wipeout/Wipeout.cue -t cdrom
D:
mixer sb 80 cdaudio 70
call WIPEOUT.BAT
exit
```

[[Top]]

---

# HMI setup with GUS
Some games relying on **HMI (Human-Machine Interface)** will fail  [Gravis UltraSound] detection during setup (e.g. The Terminator: Future Shock, Daggerfall, Ripper, Witchaven, etc.) There is a fix provided for the issue in this [Vogons thread](https://www.vogons.org/viewtopic.php?p=184969#p184969):

Open `SETUP.INI` and under `[MIDISETTINGS]` change the line that contains `Device011` to `Device011 = 3,
0x220, 0x230, 0x240`. This adds more ports to Gravis UltraSound and sets the default port to `240`.

**Don't run ULTRAMID.EXE!** Always run `LOADPATS.EXE` located in game folder first before running the setup utility or the game. 
After this the setup utility should automatically detect GUS at port 240.

[[Top]]

---
# Reverse stereo

In some games, the stereo channels are reversed probably due to a coding error in the game's audio driver. The easiest way to fix this is to change the lineout mode of the affected audio channels to `reverse` with a `MIXER` command. The following line can be added to the `[autoexec]` section of an affected game.

```ini
mixer sb reverse
```

An alternative solution is to use a little utility called [swapfix] to patch the game's audio driver.

List of games that reverse the stereo channels due to bugs in their sound driver implementations:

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
| Star Wars Tie Fighter | ❌ |   | No patching required. Got a persistent setting to swap channels (run `imuse.exe`). |
| System Shock | ✔️ |  `<gamedir>/SOUND/` | Game does include an option to swap stereo channels yet it will not be saved for next launch. |
| Terra Nova | ✔️ |  `<gamedir>/SOUND/` |
| X-COM Apocalypse | ❌ |   | No patching required. Got a persistent setting to swap channels. |
| X-Men: Children of the Atom | ✔️ |  `<gamedir>/` |

[[Top]]

---
# Sound Blaster-specific

* Initialization using DMA transfer causes audible 'pop'.
* For 16-bit audio games, default volume is lower than for 8-bit games.

### Note
Over **99.5% of DOS games** use 8-bit PCM audio making `sbtype = sbpro2` perfectly suitable without loss in quality or risking this startup 'pop' side-effect. You only need to set `sbtype = sb16` or `gus` for [games that play 16-bit audio]. [[Reference](https://github.com/dosbox-staging/dosbox-staging/issues/407)]

[[Top]]

---
# Sound drivers

Some games do require specific sound drivers to run properly. Therefore, if you're facing an odd behaviour with a particular game or should a game from [this list](https://www.vogons.org/viewtopic.php?p=895132#p895132) refuse to launch, it's likely you'll need to rely on a specific driver. You can either put the required driver somewhere in your `PATH`, or you can copy it to the game folder, overwriting the existing driver. Luckily, a **Sound Driver pack** is also kindly provided [here](https://www.vogons.org/viewtopic.php?p=895132#p895132). [[Reference](https://github.com/dosbox-staging/dosbox-staging/issues/613)]

[[Top]]

---

[games that play 16-bit audio]: 16-bit-Audio-Games
[Gravis UltraSound]: Sound-Cards#gravis-ultrasound
[list of games]: Reverse-Stereo
[swapfix]: https://www.vogons.org/viewtopic.php?p=204889#p204889
[Top]: Sound-issues
[Wipeout]: https://en.wikipedia.org/wiki/Wipeout_(video_game)