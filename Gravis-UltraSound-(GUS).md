## Introduction

_The Gravis UltraSound (GUS) was notable at the time of its 1992 launch by providing sample-based music playback (marketed as "wavetable") using real-world sound recordings rather than artificial computer-generated waveforms, or "FM" synthesis, as the basis of a musical instrument. Samples of pianos or trumpets, for example, sound more like their real respective instruments._ -- Wikipedia.

Up to 32 of these independent voice channels could be managed and mixed simultaneously in hardware, unlike the competing Sound Blaster card that provided two (left and right) stereo PCM playback streams which had to be generated in software.

### Benefits

- **Quality**: the handful of games that took advantage of the GUS's hardware mixing capability were rewarded with greater dynamic range due to the GUS's sample interpolation or _"Interwave"_ as they called it.  this is true for both dosbox emulator users as well as hardware users.
    
    Star Control 2, One Must Fall 2097, and Rise of the Triad are some examples where this quality difference is immediately apparent, with their 8-bit samples sounding much dirtier (or "fuzzy") when played via Sound Blaster versus the GUS.

- **Noise floor**: The GUS has a lower noise floor than the competing Sound Blaster and SBPro card at the time, which could be heard as having less "hiss" on high-end headphones and stereo equipment at equivalent playback volumes. dosbox does not emulate "hiss" (thankfully!), so only hardware users may notice this distinction.

- **Lower CPU usage**: The GUS was capable of mixing in hardware up to 32 independent voice stream at relatively high playback rates (~19 KHz up to 44.1KHz), which was impossible for typical consumer 386 and 486 CPUs at the time. With the GUS offloading all of the playback effort, game (and demo) developers had almost the entire CPU available for other uses.

    The distinction here is that dosbox's GUS "hardware" emulation and mixing is performed in native-compiled code, which also consumes significantly fewer CPU cycles versus having the original DOS emulated software perform that work inside dosbox's dynrec core. For example, the MOD player "Impulse Tracker" performs its voice mixing entirely in software and simply outputs a stereo stream (and requires 10-fold the CPU cycles to do so) versus the "CapaMOD" player that offloads all the voice handling to the GUS hardware. 

# Types of Games Supported

The GUS 


Only a handful of games offload sample-based instrument voices to the GUS for hardware mixing; also called "tracker music".
The totality of these games are:
- Acid_tetris
- Alien_incident
- Archon_ultra
- axia
- crusader_no_regret
- death_rally
- epic_pinball
- extreme_pinball
- flying_tigers_2
- future_dimensions
- in_pursuit
- interpose
- iron_seed
- jazz_jackrabbit_holiday_hare
- line_war_2
- one_must_fall_2097
- pinball_dreams
- pinball_dreams_2
- pinball_world
- psycho_pinball
- quake
- rayman
- silverball
- star_control_2
- star_gunner
- super_frog
- super_stardust
- the_horde
- turrican
- vanguard
- xixit
- zone_66


``` ini
[cpu]
cycles = 20000

[mixer]
rate = 44100

[midi]
mpu401 = none
mididevice = none 

[sblaster]
sbtype = none
oplmode = none

[gus]
gus = true

[speaker]
pcspeaker = false
tandy = off
disney = false
```




# Midi / WaveTable Installation
1. You must first find the GUS driver for dosbox-staging. As it's not 100% sure about the legality of the files no link can be shared from this wiki. 
2. If you get the file archive it should typically be containing a "ULTRASND" folder with various files and folders within.
3. Simply copy that "ULTRASND" folder where you could easily find it (eg. next to your "games" folder).
4. Edit the `.conf` of the game and get to the `[gus]` section. Modify it this way:
```
[gus]
gus      = true
gusrate  = 44100
gusbase  = 240
gusirq   = 5
gusdma   = 3
ultradir = C:\ULTRASND
```
5. All left to do is to **configure the game with GUS as the soundcard for music and/or digital effects**. You can do that usually via `setup.exe` or `install.exe` located in your game's directory.

Note: it's ok to move the "ULTRASND" directory to another location. Just remember to "mount" it whenever you launch the game and to edit the `ultradir` path from `.conf` accordingly.

---


## DOS games with GUS support
Click [here](https://www.mobygames.com/attribute/sheet/attributeId,20/) to get a list from MobyGames.

---

## HMI setup detection issue
Check this [section](https://github.com/dosbox-staging/dosbox-staging/wiki/Sound-issues#hmi-setup-with-gus).