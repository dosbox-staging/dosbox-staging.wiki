- [Introduction](#introduction)
  - [Benefits](#benefits)
  - [Types of Supported Game Audio](#types-of-supported-game-audio)
- [Configuration](#configuration)
  - [GUS-Native Games](#gus-native-games)
  - [UltraMID Games](#ultramid-games)
    - [Procedure](#procedure)
- [HMI setup detection issue](#hmi-setup-detection-issue)

---
# Introduction

_The Gravis UltraSound (GUS) was notable at the time of its 1992 launch by providing sample-based music playback (marketed as "wavetable") using real-world sound recordings rather than artificial computer-generated waveforms, or "FM" synthesis, as the basis of a musical instrument. Samples of pianos or trumpets, for example, sound more like their real respective instruments._ -- [Wikipedia](https://en.wikipedia.org/wiki/Gravis_Ultrasound).

Up to 32 of these independent voices could be managed and mixed simultaneously in hardware, unlike the competing Sound Blaster cards that provided two (left and right) PCM playback streams, which had to be generated in software.

## Benefits

- **Quality**: the handful of games that took advantage of the GUS's hardware mixing capability were rewarded with greater dynamic range due to the GUS's sample interpolation or _"Interwave"_ as they called it.
    
    **One Must Fall 2097** and **Star Control 2** are two great examples where this quality difference is immediately apparent, with the games' 8-bit samples sounding much dirtier (or "fuzzy") when played via Sound Blaster versus Gravis UltraSound.

- **Noise floor**: The GUS classic [has a -85 dB noise floor](https://www.epanorama.net/documents/soundcardtest/gus_classic.html); significantly lower than the competing Sound Blaster and SBPro cards that produced noticeable hiss at high volumes.

- **Lower CPU usage**: The GUS was capable of mixing in hardware up to 32 independent voice streams at relatively high playback rates (~19 KHz at 32 voices and up to 44.1KHz at 14 voices), which was impossible for typical consumer 386 and 486 CPUs at the time. With the GUS offloading all of the playback effort, game (and demo) developers had almost the entire CPU available for other uses.

    The distinction here is that dosbox's GUS "hardware" emulation and mixing is performed in native-compiled code, which also consumes significantly fewer CPU cycles versus having the original DOS emulated software perform that work inside dosbox's emulated x86 code. For example, the MOD player "Impulse Tracker" performs its voice mixing entirely in software and simply outputs a stereo stream (and requires 10-fold the CPU cycles to do so) versus the "CapaMOD" player that offloads all the voice handling to the GUS hardware. 

## Types of Supported Game Audio

Despite its technical superiority, the GUS struggled to gain equivalent wide-spread adoption like the Sound Blaster achieved. To bolster consumer confidence they tried to be compatible with as many game audio engines as possible:

- **Gravis SBOS**: a Sound Blaster software emulator and FM translation layer; roughly 65 Sound Blaster-only games worked with it. dosbox users can entirely ignore this category, because dosbox offers excellent native Sound Blaster emulation.

- **Gravis UltraMID and MegaEM**: a Roland / SC55 / and MIDI translation layer that populated the GUS with wavetable samples that sounded similar to either Roland's or the General MIDI set, respectively. Roughly 100 games worked with UltraMID and 144 games worked with MegaEM. 

    DOSBox Staging users can also safely ignore this category because superior and flawless [Roland MT-32](MIDI#roland-mt-32) emulation is available via [Munt](MIDI#munt-mt-32). Also General MIDI players such as [FluidSynth](MIDI#fluidsynth-gm) or Timidity are available that offer true MIDI playback with far higher quality samples.
    
    There exists only a small number of games where the GUS MIDI banks offer comparable quality; see [below](#ultramid-games).

- **Native Support**: Roughly 40 games were developed that leveraged the GUS's multi-voice hardware mixing capabilities; also known as "tracker music".  These are of the most interest to DOSBox users, as their music is typically unique in sound composition (being sample-based) and superior in quality versus that offered by their Sound Blaster and/or MIDI equivalents. Check the [list](CDDA-GUS-&-MIDI-compatible-games).

### References:
- https://www.mobygames.com/attribute/sheet/attributeId,20/
- https://retronn.de/ftp/driver/Gravis/UltraSound/GAMES/GLIST.TXT

---
# Configuration

The following two sections describe how to configure DOSBox Staging for GUS-Native games and for those games that use the UltraMID `midi` files and/or `UltraMID.exe` Terminate and Stay Resident ([TSR](https://en.wikipedia.org/wiki/Terminate_and_stay_resident_program)) program.

Setting up MEGAEM and SBOS configuration is not covered; please use DOSBox Staging's Sound Blaster and MIDI output for these games.

## GUS-Native Games

Those games support the Gravis UltraSound natively and simply need to be configured to use it. Such games do not use the `ultradir = /some/path` environment variable nor do they need the `ultramid.exe` Terminate and Stay Resident ([TSR](https://en.wikipedia.org/wiki/Terminate_and_stay_resident_program)) program or any `midi` sound bank directory.

A list of GUS-Native games is available [here](CDDA-GUS-&-MIDI-compatible-games) on the Wiki.

**Note**: you might wonder why the famously touted **Crusader No Remorse** & **Crusader No Regret** games are not in the list. Similar to **Quake**, these games perform their music and effects mixing _entirely in software_, which is output to the Gravis UltraSound as a single 16-bit voice stream. Despite technically supporting the Gravis's hardware interface, they simply don't leverage any of its multi-voice capabilities - and because of that, they're not part of the [list](CDDA-GUS-&-MIDI-compatible-games) nor do they provide _any appreciable difference versus using the Sound Blaster 16_.

GUS-Native games should have all other sound devices **disabled**, DOSBox Staging's master mixer rate set to 44.1 KHz, and a fixed cycle count (typically) between 6000 and 20000: 

<details>
  <summary>Click to expand!</summary>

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
</details>

## UltraMID Games

The vast majority of games supporting `UltraMID` had their musical scores composed against a real MIDI player. So when these games' drivers map their MIDI instruments down to the GUS set, the resulting music sounds like a poor imitation of the real thing (ie: MIDI with a high-quality SoundFont).

We've only listed the following games where their music tracks sounds equivalent or acceptable in their own right vesus real General MIDI or MT-32 output. If you are aware of more, please raise an [issue](https://github.com/dosbox-staging/dosbox-staging/issues) or edit this wiki page.

- Hocus Pocus
- Rise of the Triad
- Turrican 2

UltraMID games are similar to native games in their configuration, however additionally rely on:
- the `ultradir` environment variable pointing to the `ultrasnd` directory,
- the  `midi` sound bank directory being present within the  `ultrasnd` directory, and
- the (optional) presence of the `ultramid.exe` TSR, which should be loaded prior to starting games that rely on it.

### Procedure

1. Start with the Native GUS configuration setup described [above](#gus-native-games).
2. Download and extract [ultrasnd.zip](https://drive.google.com/file/d/1eKzcpKvIR4_V4jTLHu5-6IHIMMCX0o2H/view) along-side your games or even inside a specific game's directory.
   
    **The resulting 'ULTRASND' directory needs be available inside of a dosbox-mounted drive.**

3. Add the `ultradir` setting pointing to the mounted path of the `ULTRASND` directory, in your conf's `[gus]` section:

    ```ini
    [gus]
    gus      = true
    ultradir = c:\ultrasnd
    ```
4. Confirm your `ultradir` is setup properly, start DOSBox Staging and:
    * Type `c:`
    * Type `cd ultrasnd`
    * Type `dir`, and confirm this directory contains the `ultramid.exe` TSR and `midi` the sound bank directory. 

    **Note:** it's ok to move the "ULTRASND" directory to another location. Just remember to "mount" it whenever you launch the game and update the `ultradir` path accordingly.
5. All left to do is to **configure the game with GUS as the soundcard for music and/or digital effects**. You can do that usually via `setup.exe`, `setsound.exe`, or `install.exe` located in your game's directory.

Check the [config files section](https://github.com/dosbox-staging/dosbox-staging/wiki/Config-file-examples) of that wiki for few examples.



---
# HMI setup detection issue
Refer to this [section](https://github.com/dosbox-staging/dosbox-staging/wiki/Sound-issues#hmi-setup-with-gus).