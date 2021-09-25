<details>
  <summary>Table of index (click to expand)</summary>

- [CD Audio too loud/can't hear sound effects](#cd-audio-too-loudcant-hear-sound-effects)
- [HMI setup with GUS](#hmi-setup-with-gus)
- [Sound Blaster-specific](#sound-blaster-specific)
- [Sound Drivers](#sound-drivers)

</details>

---
# CD Audio too loud/can't hear sound effects
This is likely caused by the game trying to override DOSBox Staging mixer by setting volume via Sound Blaster. This can be disabled via `sbmixer = false`. 

[Wipeout] (Psygnosis, 1995) is a good example. Best way to configure the game is by adding the following to your `wipeout.conf` file:

``` ini
[sblaster]
sbmixer = false

[autoexec]
imgmount D ~/DOS/D/Wipeout/Wipeout.cue -t cdrom
D:
MIXER SB 80
MIXER CDAUDIO 70
CALL WIPEOUT.BAT
EXIT
```
[[Reference](https://github.com/dosbox-staging/dosbox-staging/issues/474)]

[[Top]]

---

# HMI setup with GUS
[Thread](https://www.vogons.org/viewtopic.php?p=184969#p184969) to **fix** games relying on **Human Machines Interface/HMI setup**. Those will fail detection of [Gravis UltraSound] during setup. Games including Terminator Future Shock, Daggerfall, Ripper, Whitchaven, etc.

```
Open SETUP.INI and under [MIDISETTINGS] modify line with Device011 to Device011 = 3,
0x220, 0x230, 0x240. This will add more ports to Gravis UltraSound when you pick it 
up for MIDI in setup and set default port to 240.

**Don't run ULTRAMID.EXE!**

IMPORTANT! Run LOADPATS.EXE located in game folder always before running setup or game. 
Run setup and pick Gravis UltraSound for MIDI which should now default to port 240. 
Test midi to see if it works.
```

[[Top]]

---
# Sound Blaster-specific

* Initialization using DMA transfer causes audible 'pop'.
* For 16-bit audio games, default volume is lower than 8-bit games.
* Missing the low-pass filter that exists in hardware. ([discussion](https://www.vogons.org/viewtopic.php?f=32&t=49802))

### Note
Over **99.5% of DOS games** use 8-bit PCM audio making `sbtype = sbpro2` perfectly suitable without loss in quality or risking this startup 'pop' side-effect. You only need to set `sbtype = sb16` or `gus` for [games that play 16-bit audio].

[[Reference](https://github.com/dosbox-staging/dosbox-staging/issues/407)]

[[Top]]

---
# Sound Drivers

Thanks to @Akuma-Git @LowLevelMahn and @rderooy.

Some games do require specific sound drivers to properly run. Therefore if you're facing an odd behaviour with a particular game or should a game from [that list](https://www.vogons.org/viewtopic.php?p=895132#p895132) refuses to launch it's likely you'll need to rely on a specific driver. You can either provide the required driver from your `PATH` environment or by copying it over the game directory. Luckily a **Sound Driver pack** is also kindly provided from the [link above](https://www.vogons.org/viewtopic.php?p=895132#p895132).

[[Reference](https://github.com/dosbox-staging/dosbox-staging/issues/613)]

[[Top]]

---

[games that play 16-bit audio]: Games-that-play-16-bit-audio
[Gravis UltraSound]: Gravis-Ultrasound-(GUS)
[Top]: Sound-issues
[Wipeout]: https://en.wikipedia.org/wiki/Wipeout_(video_game_series)#Wipeout