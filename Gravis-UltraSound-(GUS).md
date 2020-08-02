# Introduction

_The Gravis UltraSound (GUS) was notable at the time of its 1992 launch by providing sample-based music playback (marketed as "wavetable") using real-world sound recordings rather than artificial computer-generated waveforms, or "FM" synthesis, as the basis of a musical instrument. Samples of pianos or trumpets, for example, sound more like their real respective instruments._ -- Wikipedia.

Up to 32 of these independent voice channels could be managed and mixed simultaneously in hardware, unlike the competing Sound Blaster card that provided two (left and right) stereo PCM playback streams which had to be generated in software.

## Benefits

- **Quality**: the handful of games that took advantage of the GUS's hardware mixing capability were rewarded with greater dynamic range due to the GUS's sample interpolation or _"Interwave"_ as they called it.
    
    Star Control 2 and One Must Fall 2097 are two examples where this quality difference is immediately apparent, with the games'  8-bit samples sounding much dirtier (or "fuzzy") when played via Sound Blaster versus the GUS.

- **Noise floor**: The GUS classic [has a -85 dB noise floor](https://www.epanorama.net/documents/soundcardtest/gus_classic.html); significantly lower than the competing Sound Blaster and SBPro cards that produced noticeable hiss at high volumes.

- **Lower CPU usage**: The GUS was capable of mixing in hardware up to 32 independent voice stream at relatively high playback rates (~19 KHz up to 44.1KHz), which was impossible for typical consumer 386 and 486 CPUs at the time. With the GUS offloading all of the playback effort, game (and demo) developers had almost the entire CPU available for other uses.

    The distinction here is that dosbox's GUS "hardware" emulation and mixing is performed in native-compiled code, which also consumes significantly fewer CPU cycles versus having the original DOS emulated software perform that work inside dosbox's emulated x86 code. For example, the MOD player "Impulse Tracker" performs its voice mixing entirely in software and simply outputs a stereo stream (and requires 10-fold the CPU cycles to do so) versus the "CapaMOD" player that offloads all the voice handling to the GUS hardware. 

## Types of Supported Game Audio

Despite its technical superiority, the GUS struggled to gain equivalent wide-spread adoption like the Sound Blaster achieved. To bolster consumer confidence they tried to be compatible with as many game audio engines as possible:

- **Gravis SBOS**: a Sound Blaster software emulator and FM translation layer that worked with roughly 65 SB-only games. dosbox users can entirely ignore this category, because dosbox offers excellent native Sound Blaster emulation.

- **Gravis UltraMID and MegaEM**: a Roland / SC55 / and MIDI translation layer that populated the GUS with wavetable samples that sound similar to those MIDI samples. Roughly 100 games worked with UltraMID and 144 games worked with MegaEM. 

    dosbox users can almost entirely ignore this category because excellent external MIDI software such as Munt (emulating the Roland MT-32), and various MIDI players such as Fluid Synth and Timidity are available that offer true MIDI playback with far higher quality samples.  There are only a tiny number of UltraMID games where the composer seems to specifically target the GUS wavetables and produced excellent sounding music that fared better than real MIDI or MT32- such as Hocus Pocus and Rise of the Triad (if anyone knows of more, please edit this wiki or raise an issue).

- **Native Support**: Roughly 40 games were developed that leveraged the GUS's hardware mixing of sample-based voice streams; also known as "tracker music".  These are of the most interest to dosbox users, as their music offers a very unique and rich experience versus that offered by their Sound Blaster and/or MIDI equivalents. 

References:
- https://www.mobygames.com/attribute/sheet/attributeId,20/
- https://retronn.de/ftp/driver/Gravis/UltraSound/GAMES/GLIST.TXT

# Conf settings for Native GUS support

The following games support the GUS natively, and simply need to be configured to use the GUS.  The UltraMID directory and MIDI directory are not needed for these games.

- Acid Tetris
- Alien Incident
- Archon Ultra
- Axia
- Death Rally
- Epic Pinball
- Extreme Pinball
- Flying Tigers 2
- Future Dimensions
- In Pursuit
- Interpose
- Iron Seed
- Jazz Jackrabbit series
- Line War 2
- One Must Fall 2097
- Pinball Dreams
- Pinball Dreams 2
- Pinball World
- Psycho Pinball
- Quake
- Rayman
- Silverball
- Star Control 2
- Star Gunner
- Super Frog
- Super Stardust
- The Horde
- Turrican
- Vanguard
- Xixit
- Zone 66

Native games should have all other sound devices disables, the mixer rate set to 44.1 KHz, and typically need cycles between 6000 and 20000: 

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

You might wonder why the famously touted Crusader No Regret & No Remorse games are not in the list. These games perform their music and sfx mixing entirely in software, which is output to the GUS as a single 16-bit voice stream panned into equivalent left and right audio channels. That said - it does support the hardware GUS interface, it just doesn't leverage any of its capabilities.

# MIDI / UltraMID Installation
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