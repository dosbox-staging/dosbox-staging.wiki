<details>
  <summary>Table of index (click to expand)</summary>

- [Introduction](#introduction)
  - [General MIDI](#general-midi)
  - [Roland MT-32](#roland-mt-32)
  - [Synthesizers](#synthesizers)
    - [FluidSynth (GM)](#fluidSynth-gm)
    - [mt32emu (LA)](#mt32emu-la)
- Configuration
  - [FluidSynth](#fluidsynth)
    - [SoundFonts](#soundfonts)
      - [Creative](#creative)
    - [Output Levels](#fluidsynth-output-levels)
  - [mt32emu](#mt32emu)
    - [MT-32 ROMs](#mt-32-roms)
    - [Change the MT-32 model on-the-fly](#change-the-mt-32-model-on-the-fly)
- [References](#references)

</details>

---
# Introduction

The digital equivalent of sheet music, MIDI (acronym for **M**usical **I**nstrument **D**igital **I**nterface) was commonly utilized by the video games of yesterday. MIDI doesn't have any sound information in it per se, therefore the quality of the samples utilized by your MIDI synthesizer determines the quality of your MIDI sound as much as the composition itself.

_A file format that stores and exchanges the data is also defined. Advantages of MIDI include small file size, ease of modification and manipulation and a wide choice of electronic instruments and synthesizer or digitally-sampled sounds. A MIDI recording of a performance on a keyboard could sound like a piano or other keyboard instrument; however, since MIDI records the messages and information about their notes and not the specific sounds, this recording could be changed to many other sounds, ranging from synthesized or sampled guitar or flute to full orchestra. A MIDI recording is not an audio signal, as with a sound recording made with a microphone._ -- [[Wikipedia](https://en.wikipedia.org/wiki/MIDI)]

Comparison of software emulation to real hardware is hardly accurate and in some cases impossible to achieve.  Some software emulation can sound perfectly accurate for one MIDI track where other tracks it is completely wrong.  SoundFonts are not fully an accurate representation of the hardware it tries to replicate due to hardware having different features than the typical software emulation can currently interpret.  At best, we can appreciate the efforts by many communities to make good quality sounding comparisons.  Some software is better tuned than others in different capability, there is much research and comparison to gloss over here when talking about software MIDI emulation.

[[Top]]

## General MIDI

_General MIDI (also known as GM or GM 1) is a standardized specification for electronic musical instruments that respond to MIDI messages. GM was developed by the American MIDI Manufacturers Association (MMA) and the Japan MIDI Standards Committee (JMSC) and first published in 1991. The GM 1 specification was superseded by General MIDI 2 in 1999; however, GM 1 is still commonly used._

_General MIDI is defined by a standard layout of defined instrument sounds called 'patches', defined by a 'patch' number (program number – PC#) and triggered by pressing a key on a MIDI keyboard. This layout ensures MIDI sound modules and other MIDI devices faithfully reproduce the designated sounds expected by the user and maintains reliable and consistent sound palettes across different manufacturers MIDI devices._ -- [[Wikipedia](https://en.wikipedia.org/wiki/General_MIDI)]

Have a look at the list of [GM-compatible games] or the one from [Wikipedia](https://web.archive.org/web/20220909222824/https://en.wikipedia.org/wiki/List_of_MT-32-compatible_computer_games#Table_of_compatible_games) (now deleted, there's also a backup on [Vogons](https://www.vogonswiki.com/index.php/List_of_MT-32-compatible_computer_games)).

[[Top]]

## Roland MT-32

_The Roland MT-32 Multi-Timbre Sound Module is a [Linear Arithmetic synthesizer] first released in 1987 by Roland Corporation. It became more famous along with its compatible modules as an early de facto standard in computer music. Since it used proprietary MIDI specification developed by Roland prior to the release of the General MIDI standard, it is therefore not compatible with General MIDI sequences._

_Despite its original purpose as a companion to other professional MIDI equipment, the MT-32 became one of several de facto standards for PC computer game publishers. [Sierra On-Line], a leading PC game publisher of the time, took an interest in the sound-design of its PC games. Sierra secured a distribution deal to sell the MT-32 in the US, and invested heavily in giving its game titles (at the time) state-of-the-art sound by hiring professional composers to write in-game music. King's Quest IV, released in 1988, was the first Sierra title with a complete musical soundtrack scored on the MT-32._

_The proliferation of the General MIDI standard, along with competition from less expensive "wavetable" sample-based soundcards, led to the decline of musical soundtracks using the MT-32's proprietary features. Games that played General MIDI tracks on the MT-32 initialized the MT-32's sound bank to approximate the General MIDI Level 1 (GM1) specification, but avoided any of the MT-32's hallmark music-synthesis features, adhering to GM1's rather limited set of controllers._ -- [[Wikipedia](https://en.wikipedia.org/wiki/Roland_MT-32)]

[Differences](https://en.wikipedia.org/wiki/Roland_MT-32#MT-32_compatible_models) between the Roland MT-32, CM-32L, CM-32P, CM-64, LAPC-I and MT-100.

Keep an eye to the list of [MT-32-compatible games] or check the one on [Wikipedia](https://web.archive.org/web/20220909222824/https://en.wikipedia.org/wiki/List_of_MT-32-compatible_computer_games#Table_of_compatible_games) (now deleted, there's also a backup on [Vogons](https://www.vogonswiki.com/index.php/List_of_MT-32-compatible_computer_games)).

[[Top]]

## Synthesizers

### FluidSynth (GM)

[FluidSynth] is a real-time, high-quality, cross-platform software MIDI synthesiser based on the SoundFont 2 specification. DOSBox Staging comes with FluidSynth 2.x built-in. 

Compared to other DOSBox forks, DOSBox Staging's FluidSynth audio is mixed internally allowing its sound level to be controlled via DOSBox's `mixer`. This also makes any external recording software (eg. [OBS]) easier to configure.

Compared to other FluidSynth patches, DOSBox Staging:

* Improves SoundFont loading.
* Manages FluidSynth settings in it's own `.conf` section with better documentation and entries more in-line with rest of `.conf` file.
* Uses a stack-allocated buffer for transferring samples to mixer (other DOSBox channels using signed 16-bit samples do the same). This should prevent some cache trashing and prevents alignment issues.
* Brought back the copyright statement on top of the file + SPDX identifier, because it's important.

[[Top]]

### mt32emu (LA)

Part of the Munt project, [mt32emu] is a multi-platform software synthesizer emulating Roland's MT-32, CM-32L, CM-64 and LAPC-I modules. It is _not endorsed_ by or affiliated with the [Roland Corporation].

DOSBox Staging now comes with [mt32emu] built-in by default. Yet to use that synthesizer, you will have to provide a set of **valid ROM files** dumped from the hardware. The [mt32emu configuration section] below will help you with the details.

[[Top]]

---
# Configuration

## FluidSynth

FluidSynth support is enabled in DOSBox Staging by default, however you will need to edit your config file to tune the following sections with your preferred [soundfont]. 

**Tip**: thanks to the layering approach of DOSBox [configuration files], you can pick one specific SoundFont per game.

<details>
  <summary>Click to expand!</summary>

``` ini
[midi]
mididevice = fluidsynth

[fluidsynth]
soundfont = /path to/soundfont.sf2
```
</details>

The path can be absolute or relative, if you prefer a custom location of your SoundFont collection. You may also place your SoundFont files within the `soundfonts` directory within your DOSBox [configuration directory], in which case you can omit the path entirely and simply use `soundfont = filename.sf2`. 

Configure your game to use General MIDI (GM) output on **port 330** to start using it.

### In case of issue(s)

This might be due to some conflict with an already installed FluidSynth package. If possible, it would be good to delete any FluidSynth files and directories you can find in `/usr` or `/usr/local`. Then rebuild DOSBox Staging as usual. It should be then safe to reinstall FluidSynth packages from your distribution.

To find FluidSynth files installed on your system, try this command and delete any files listed: 

```
$ find /usr -name '*fluidsynth*'
```

### SoundFonts

Required for General MIDI playback. To put it simply, a SoundFont is a library of instrumental sound samples, instructions and parameters which, when loaded by a compatible synthesizer (either implemented in hardware or in software), will dramatically change the sound of MIDI output. It follows that your choice of SoundFont can have a noticeable impact on your classic video game experience.

_All listed SoundFonts are "ok" for personal use. SoundFonts marked "Non-free" have various usage limitations - check licensing info for the font to learn more; sometimes licensing info is embedded in the font file itself._

_Recommended SoundFonts are with gaming in mind._

| Name                | Size (MiB) | License                                    | Free | Recommended | Packages
|--                   | :---:     |--                                          | :---: |    :---:    |--
| [GeneralUser]  | 31  | custom license    | ✔️ | ✔️ | [![generaluser status]](https://repology.org/project/generaluser-soundfont/versions)
| FluidR3        | 148 | custom (MIT-like) | ✔️ | ✔️ | [![fluidr3 status]](https://repology.org/project/fluid-soundfont/versions)
| [FatBoy] ([FatBoy mirror]) | 316 | "free" for non-commercial use, share-alike | ❌ | ✔️ | [![fatboy status]](https://repology.org/project/soundfont-fatboy/versions)
| [Arachno] | 155 | "free" for non-commercial use | ❌ | ✔️ | [![arachno status]](https://repology.org/project/soundfont-arachno/versions)
| [Timbres of Heaven] | 436 | several contradicting license statements | ❌ |  | [![toh status]](https://repology.org/project/soundfont-toh/versions)
| [Titanic] | 288 | missing license; "not for commercial use" | ❌ |  | [![titanic status]](https://repology.org/project/soundfont-titanic/versions)
| [Musyng Kite]                | 990  | [CC BY-SA 3.0]         | ✔️ |  | ?
| 4GMGSMT | 4 | Commercial, distributed by Creative | ❌ | ✔️ | -
| [VCGS4MV4] | 4 | Commercial, sold by Voice Crystal | ❌ | ✔️ | -
| [Crisis GM]                  | 1570 | "free" for home use, paid otherwise | ❌ |  | -
| [OmegaGMGS2]                 | 278  | "free" to download     | ❌ |  | -
| [HEDSound MT32/CM64L as SF2] | 494  | free for personal use  | ✔️ |  | -
| [Patch93's SC-55]            | 45   | *legally grey area*    | ❌ |  | -
| [Trevor0402's SC-55]         | 10   | *legally grey area*    | ❌ |  | -
| [Cwadge's UHD3]              | 64   | missing license        | ✔️ |  | -
| [SGM-NicePianosGuitarsBass]  | 310  | missing license        | ❌ |  | -
| [SGM-Sal-Guit-Bass]          | 520  | missing license        | ❌ |  | -
| [SGM-YamahaGrand-Guit-Bass]  | 538  | missing license        | ❌ | ✔️ | -

[arachno status]: https://repology.org/badge/tiny-repos/soundfont-arachno.svg
[fatboy status]: https://repology.org/badge/tiny-repos/soundfont-fatboy.svg
[fluidr3 status]: https://repology.org/badge/tiny-repos/fluid-soundfont.svg
[generaluser status]: https://repology.org/badge/tiny-repos/generaluser-soundfont.svg
[titanic status]: https://repology.org/badge/tiny-repos/soundfont-titanic.svg
[toh status]: https://repology.org/badge/tiny-repos/soundfont-toh.svg

[Arachno]: http://www.arachnosoft.com/main/download.php?id=soundfont-sf2
[VCGS4MV4]: https://www.voicecrystal.com/sfengine.mv
[CC BY-SA 3.0]: https://creativecommons.org/licenses/by-sa/3.0/
[Crisis GM]: http://www.bismutnetwork.com/04CrisisGeneralMidi/Soundfont3.0.php
[Cwadge's UHD3]: https://forums.scummvm.org/viewtopic.php?t=14541
[FatBoy]: https://fatboy.site/
[FatBoy mirror]: https://web.archive.org/web/20220124174028/https://dl.fatboy.site/FatBoy-latest.7z
[GeneralUser]: http://schristiancollins.com/generaluser.php
[HEDSound MT32/CM64L as SF2]: https://www.hedsound.com/2019/06/mt32-cm64l-sf2-for-everyone.html
[Musyng Kite]: https://www.kvraudio.com/forum/viewtopic.php?t=351893
[OmegaGMGS2]: https://musescore.org/en/node/109371
[Patch93's SC-55]: https://musical-artifacts.com/artifacts/1228
[repology: fluid]: https://repology.org/project/fluid-soundfont/versions
[repology: generaluser]: https://repology.org/project/generaluser-soundfont/versions
[SGM-NicePianosGuitarsBass]: https://sites.google.com/site/soundfonts4u/#h.p_biJ8J359lC5W
[SGM-Sal-Guit-Bass]: https://sites.google.com/site/soundfonts4u/#h.p_biJ8J359lC5W
[SGM-YamahaGrand-Guit-Bass]: https://sites.google.com/site/soundfonts4u/
[Timbres of Heaven]: http://midkar.com/soundfonts/
[Titanic]: https://www.dropbox.com/s/5yzhvlrkf7s3tb2/titanic.sf2=
[Trevor0402's SC-55]: https://www.doomworld.com/forum/topic/118828-the-most-accurate-sc-55-soundfont-out-now/

You can also download most of the above SoundFonts from this [Internet Archive collection](https://archive.org/download/free-soundfonts-sf2-2019-04).

For more SoundFonts, the [SynthFont website] maintains a meta-list of download pages.

### Comparison recordings

Below are comparison recordings of the **Star Wars: Dark Forces** intro music on Roland SC-55 hardware versus various SoundFonts (the FLAC originals are [here](https://archive.org/details/FluidSynth-MIDI-Comparison)). Note how Creative 4GMGSMT, GeneralUser GS, and FluidR3 GM are the closest to the SC-55 in overall balance and character, while others can be wildly off (including Patch93's SC-55 recreating attempt). Orchestral pieces are the best for this type of shootout as these compositions rely on well-balanced instruments a lot more than any other genre of music, making deviations from the SC-55 gold-standard very apparent.

| Name                          | Recording
|-------------------------------|------------
| Roland SC-55 v1.21 (hardware) | :speaker: [Play](https://archive.org/download/FluidSynth-MIDI-Comparison/dark-forces-intro-sc-55-v1.21.mp3)
| Creative 4GMGSMT              | :speaker: [Play](https://archive.org/download/FluidSynth-MIDI-Comparison/dark-forces-intro-creative-
| [GeneralUser]                 | :speaker: [Play](https://archive.org/download/FluidSynth-MIDI-Comparison/dark-forces-intro-generaluser-gs.mp3)
| FluidR3                       | :speaker: [Play](https://archive.org/download/FluidSynth-MIDI-Comparison/dark-forces-intro-fluidr3-gm.mp3)
| UHD3                          | :speaker: [Play](https://archive.org/download/FluidSynth-MIDI-Comparison/dark-forces-intro-uhd3.mp3)
| [FatBoy]                      | :speaker: [Play](https://archive.org/download/FluidSynth-MIDI-Comparison/dark-forces-intro-fatboy.mp3)
| [Timbres of Heaven]           | :speaker: [Play](https://archive.org/download/FluidSynth-MIDI-Comparison/dark-forces-intro-timbres-of-heaven.mp3)
4gmgsmt.mp3)
| [Patch93's SC-55]             | :speaker: [Play](https://archive.org/download/FluidSynth-MIDI-Comparison/dark-forces-intro-patch93-sc-55-20.mp3)
| [Arachno]                     | :speaker: [Play](https://archive.org/download/FluidSynth-MIDI-Comparison/dark-forces-intro-arachno.mp3)


### Creative

These Creative SoundFonts are considered to be the official ones distributed together with Creative soundcards thus providing the authentic sound of a Creative AWE32 - AWE64 - X-Fi. For older Creative models like SoundBlaster 16 or SoundBlaster Pro we recommend to configure the appropriate midi device in your configuration file ([`dosbox-staging.conf`]).

The sample recordings are numbered and here is the description:

* Sample 1: Battle Isle 2 Jogrwai Map - For alot of guitar overdrive effects.
* Sample 2: Theme Hospital Steady - For a modern sound and some piano instruments.
* Sample 3: Tie Fighter Title Screen - For a comparison about a very well known music.
* Sample 4: Warcraft 2 Human 3 - For an orchestral experience.

| Name                | Size  | Description and Source                         | Sample1 | Sample2 | Sample3 | Sample 4 |
| ---                 | :---: | ---                                            |  :---:  |  :---:  |  :---:  |  :---:   |
| 1MGM                | 1 MB  | Creative AWE32 Official ROM Dump               | :speaker: [Play](https://user-images.githubusercontent.com/85445102/122560331-c82feb00-d040-11eb-80c4-cf67981d756d.mp4) | :speaker: [Play](https://user-images.githubusercontent.com/85445102/122560396-da118e00-d040-11eb-803e-ac5b65b4c42b.mp4) | :speaker: [Play](https://user-images.githubusercontent.com/85445102/122560464-edbcf480-d040-11eb-8fd4-0778b6dbc9cf.mp4) | :speaker: [Play](https://user-images.githubusercontent.com/85445102/122560495-f57c9900-d040-11eb-91f1-284f2e9f1e27.mp4) |
| 2GMGSMT             | 2 MB  | Creative AWE64 Install Disc                    | :speaker: [Play](https://user-images.githubusercontent.com/85445102/122560344-cb2adb80-d040-11eb-8ebe-f61b902801ec.mp4) | :speaker: [Play](https://user-images.githubusercontent.com/85445102/122560407-dc73e800-d040-11eb-9a4b-4c8014df457b.mp4) | :speaker: [Play](https://user-images.githubusercontent.com/85445102/122560467-eeee2180-d040-11eb-82dd-a8ba72054112.mp4) | :speaker: [Play](https://user-images.githubusercontent.com/85445102/122560504-f7465c80-d040-11eb-9f08-1641d1b7f621.mp4)
| 2MBGMGS             | 2 MB  | E-mu General MIDI Collection Disc              | :speaker: [Play](https://user-images.githubusercontent.com/85445102/122560351-ccf49f00-d040-11eb-9bf5-168118242472.mp4) | :speaker: [Play](https://user-images.githubusercontent.com/85445102/122560416-ded64200-d040-11eb-8a18-3a42501eec06.mp4) | :speaker: [Play](https://user-images.githubusercontent.com/85445102/122560472-ef86b800-d040-11eb-92e5-370db0aa122d.mp4) | :speaker: [Play](https://user-images.githubusercontent.com/85445102/122560513-f9a8b680-d040-11eb-93e6-b2d30d55cfab.mp4)
| GM35REVC            | 3 MB  | Creative AWE64 Install Disc                    | :speaker: [Play](https://user-images.githubusercontent.com/85445102/122560392-d7af3400-d040-11eb-8560-20f6dbcebf0c.mp4) | :speaker: [Play](https://user-images.githubusercontent.com/85445102/122560458-eb5a9a80-d040-11eb-992c-f18e006981b2.mp4) | :speaker: [Play](https://user-images.githubusercontent.com/85445102/122560492-f44b6c00-d040-11eb-81b0-f251ea1a077c.mp4) | :speaker: [Play](https://user-images.githubusercontent.com/85445102/122560545-03321e80-d041-11eb-8799-d99e41a77763.mp4)
| 4GMGSMT             | 4 MB  | Creative AWE64 Install Disc                    | :speaker: [Play](https://user-images.githubusercontent.com/85445102/122560357-cf56f900-d040-11eb-8619-3bd1fb185c89.mp4) | :speaker: [Play](https://user-images.githubusercontent.com/85445102/122560426-e1389c00-d040-11eb-8eeb-13bb9523b1a2.mp4) | :speaker: [Play](https://user-images.githubusercontent.com/85445102/122560475-f0b7e500-d040-11eb-9a94-7f682217d476.mp4) | :speaker: [Play](https://user-images.githubusercontent.com/85445102/122560521-fc0b1080-d040-11eb-9933-c800004939df.mp4)
| 4MBGM               | 4 MB  | E-mu General MIDI Collection Disc              | :speaker: [Play](https://user-images.githubusercontent.com/85445102/122560366-d120bc80-d040-11eb-8c0b-099140fcebb7.mp4) | :speaker: [Play](https://user-images.githubusercontent.com/85445102/122560436-e39af600-d040-11eb-9889-5c5762c83f04.mp4) | :speaker: [Play](https://user-images.githubusercontent.com/85445102/122560479-f1e91200-d040-11eb-8910-67084cf61df3.mp4) | :speaker: [Play](https://user-images.githubusercontent.com/85445102/122560524-fdd4d400-d040-11eb-8fab-0473807408f3.mp4)
| 8MBGM               | 8 MB  | E-mu General MIDI Collection Disc              | :speaker: [Play](https://user-images.githubusercontent.com/85445102/122560374-d3831680-d040-11eb-88b2-1db0c8a619b8.mp4) | :speaker: [Play](https://user-images.githubusercontent.com/85445102/122560443-e5fd5000-d040-11eb-86fc-b4dc82116231.mp4) | :speaker: [Play](https://user-images.githubusercontent.com/85445102/122560484-f281a880-d040-11eb-95e4-c30c50f9e120.mp4) | :speaker: [Play](https://user-images.githubusercontent.com/85445102/122560532-ff9e9780-d040-11eb-9773-fd6f4d223dca.mp4)
| 28MBGM              | 28 MB | Creative X-Fi Vista Installation Disc          | :speaker: [Play](https://user-images.githubusercontent.com/85445102/122560381-d5e57080-d040-11eb-87df-71159cedbdf0.mp4) | :speaker: [Play](https://user-images.githubusercontent.com/85445102/122560448-e8f84080-d040-11eb-92b1-2dba6a0d884a.mp4) | :speaker: [Play](https://user-images.githubusercontent.com/85445102/122560487-f3b2d580-d040-11eb-94ec-af5b566ddddf.mp4) | :speaker: [Play](https://user-images.githubusercontent.com/85445102/122560539-01685b00-d041-11eb-9374-5c274caafefb.mp4)

Also available:
- 4MBGMSFX.sf2 clone of 4MBGM.sf2 but with SFX set.
- 8MBGMSFX.sf2 clone of 8MBGM.sf2 but with SFX set.
- CT2MGM.sf2 clone of 2GMGSMT.sf2 but coming from the Creative Installation Disc.
- CT4MGM.sf2 clone of 4GMGSMT.sf2 but coming from the Creative Installation Disc.
- CT8MGM.sf2 clone of 8MBGM.sf2 but with SFX set and coming from the Creative Installation Disc.
- EMUAPS_2meg_version.sf2 clone of 2GMGSMT.sf2 but coming from E-mu Disc.
- EMUAPS_8MB.sf2 clone of 8MBGM.sf2 but coming from E-mu Disc.

### FluidSynth Output Levels

Some games provide a volume adjustment while others use a fixed _background listening_ volume.  If the game's music level isn't to your liking, then adjust the `fsynth` mixer channel before launching the game by adding `mixer fsynth 200` (to double the volume), or `mixer fsynth 50` (to halve the volume), or any other percentage, to your DOSBox Staging's conf `[autoexec]` section, or as a command in your game's startup batch file.

When you exit a MIDI game, the console output will indicate the maximum MIDI level and recommend any attenuation or amplification percentages (if the volume was excessively low or high). You can ignore this information if you're happy with the level, or it might help you further tune your SoundFont levels (especially if you're trying many different SoundFonts). 

[[Top]]

## mt32emu

[mt32emu] support for DOSBox Staging is now built-in by default and can be configured by editing your [`dosbox-staging.conf`] file (or any local `.conf` you may have) as follows:

<details>
  <summary>Click to expand!</summary>

``` ini
[midi]
mididevice = mt32

[mt32]
model  = auto
romdir = /path/to/mt32-roms
```
</details>

**Tip**: using the layering approach of DOSBox [configuration files], you can pick one specific MT-32 model per game.

### MT-32 ROMs

MT-32 and CM-32L ROMs are copyrighted by Roland Corporation and _**thus are not distributable.**_ The ROMs contain PCM samples and are required to get any sound out of the MT-32 device selected.

These ROMs can be stored anywhere as long as the `romdir =` parameter is pointing to the correct location. The directory can be absolute or relative, or you may leave it blank to use the `mt32-roms` directory in your DOSBox Staging [configuration directory]. 

DOSBox Staging supports the loading of both _versioned_ and _unversioned_ ROMs (more details below) for the CM-32L, LAPC-I, MT-32 "new", and MT-32 "old" models. Depending on which ROMs are available, DOSBox Staging's default setting (`model = auto`) will attempt to load ROMs for **CM-32L** first, then **MT-32 "old"**, and finally **MT-32 "new"**. 

Although the vast majority of games are best served by the CM-32L model, there are many games that rely on the older MT-32 models (eg. Dune 2). Feel free to refer to the table listing the [MT-32-compatible games] as well as the list on [Wikipedia](https://en.wikipedia.org/wiki/List_of_MT-32-compatible_computer_games) to know which model works best.

_Unversioned_ ROMs must be named as follows:

```
CM32L_CONTROL.ROM
CM32L_PCM.ROM
MT32_CONTROL.ROM
MT32_PCM.ROM
```

_Versioned_ ROMs are part of the [MAME] [video game preservation project]. Learn more by searching for _"mt32 mame roms"_ and _"cm32l mame roms"_.  These ROMs support the following models:

<details>
  <summary>Click to expand!</summary>

|        Model        |       `model = ...`      |       Control ROMs      |
|         ---         |          ---             |           ---           |
| CM-32L/LAPC-I v1.02 | `cm32l_102`              | `cm32l_control.rom`     |
| CM-32L/LAPC-I  1.00 | `cm32l_100`              | `lapc-i.v1.0.0.ic3.bin` |
| MT-32 v2.04 ("new") | `mt32_204` or `mt32_new` | `mt32_2.0.4.ic28.bin`   |
| MT-32 v1.07 ("old") | `mt32_107` or `mt32_old` | `mt32_1.0.7.ic26.bin`,` mt32_1.0.7.ic27.bin` |
| MT-32 v1.06         | `mt32_106`               | `mt32_1.0.6.ic26.bin`, `mt32_1.0.6.ic27.bin` |
| MT-32 v1.05         | `mt32_105`               | `mt32_1.0.5.ic26.bin`, `mt32_1.0.5.ic27.bin` |
| MT-32 v1.04         | `mt32_104`               | `mt32_1.0.4.ic26.bin`, `mt32_1.0.4.ic27.bin` |
| MT-32 BlueRidge     | `mt32_bluer`             | `blue_ridge__mt32a.bin`, `blue_ridge__mt32b.bin` |

| Model | PCM ROMs |
|  ---  |    ---   |
| MT-32 (all versions)  | `r15449121.ic37.bin`, `r15179844.ic21.bin`, `r15179845.ic22.bin` |
| CM-32L (all versions) | `r15179945.ic8.bin` |

[Lord Nightmare] on Wikipedia has assembled a thorough document of different types of hardware used by various models of MT-32, which is beyond the scope of this wiki.

</details>

In DOSBox Staging you'll be able to run the command `mixer /listmidi` to check which ROMs are being detected and currently used. This should translate into:

<p align="center">
  <img src="https://user-images.githubusercontent.com/1557255/113753268-c0f47480-96c2-11eb-892e-b3107e475bb4.png">
</p>

In the screen above, `mt32_107` is the user's selected model. The green highlighted **'y'** additionally indicates which directory will be used during the actual loading.

Note that *both* the control and PCM ROMs need to be present for a given model. If some model could not be detected, or you're getting `Failed to find ROMs for model <model_name>` error at startup, make sure that both ROM sets have been copied to your ROM directory for that model.

### Change the MT-32 model on-the-fly

To load a different ROM the following set of commands comes in handy (at the DOS prompt):
```
config -set "mt32 model=mt32_old"
config -set "midi mididevice=mt32"
```
```
MT32: Initialized MT-32 Control v1.07 from ~/.config/dosbox/mt32-roms/
MIXER: MT32 channel operating at 48000 Hz without resampling
```
```
config -set "mt32 model=cm32l"
config -set "midi mididevice=mt32"
```
```
MT32: Initialized CM-32L/LAPC-I Control v1.02 from /usr/share//mt32-rom-data/
MIXER: MT32 channel operating at 48000 Hz without resampling
```

[[Top]]

---
# References
* https://github.com/dosbox-staging/dosbox-staging/issues/572
* https://github.com/dosbox-staging/dosbox-staging/pull/539
* https://github.com/dosbox-staging/dosbox-staging/commit/9357eebacea94bcfd1cbb668a384545409da3f03
* https://github.com/dosbox-staging/dosbox-staging/issues/646
* https://github.com/dosbox-staging/dosbox-staging/issues/257
* https://github.com/dosbox-staging/dosbox-staging/issues/964

[[Top]]

---

[CDDA GUS & MIDI compatible games]: Games-with-CD-DA,-GUS-and-MIDI-audio
[configuration files]: Config-file-examples
[configuration directory]: Frequently-Asked-Questions#where-is-the-config-file
[`dosbox-staging.conf`]: Config-file-examples#global-config-file
[FluidSynth]: http://www.fluidsynth.org/
[GM-compatible games]: Games-with-CD-DA,-GUS-and-MIDI-audio
[Linear Arithmetic synthesizer]: https://en.wikipedia.org/wiki/Linear_arithmetic_synthesis
[Lord Nightmare]: https://en.wikipedia.org/wiki/User:Lord_Nightmare
[MAME]: https://en.wikipedia.org/wiki/MAME
[MT-32-compatible games]: Games-with-CD-DA,-GUS-and-MIDI-audio
[mt32emu]: https://github.com/munt/munt/tree/master/mt32emu
[mt32emu configuration section]: #mt32emu
[OBS]: https://obsproject.com/
[Roland Corporation]: https://www.roland.com/
[Sierra On-Line]: https://en.wikipedia.org/wiki/Sierra_Entertainment
[soundfont]: #soundfonts
[SynthFont website]: http://www.synthfont.com/links_to_soundfonts.html
[Top]: MIDI
[video game preservation project]: https://en.wikipedia.org/wiki/Video_game_preservation
