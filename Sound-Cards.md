<details>
  <summary>Table of index (click to expand)</summary>

- [Introduction](#introduction)
- [Ad Lib](#ad-lib)
  - [AdLib Music Synthesizer Card](#adlib-music-synthesizer-card)
  - [AdLib Gold 1000](#adlib-gold-1000)
  - [Configuration](#adlib-configuration)
- [Creative Labs](#creative-labs)
  - [Game Blaster](#game-blaster)
  - [Sound Blaster 1.x](#sound-blaster-1x)
  - [Sound Blaster 2.0](#sound-blaster-20)
  - [Sound Blaster Pro](#sound-blaster-Pro)
  - [Sound Blaster Pro 2](#sound-blaster-Pro-2)
  - [Sound Blaster 16](#sound-blaster-16)
  - [Configuration](#sound-blaster-configuration)
- [Gravis UltraSound](#gravis-ultrasound)
  - [Benefits](#benefits)
  - [Types of Supported Game Audio](#types-of-supported-game-audio)
  - [Configuration](#configuration)
    - [GUS-Native Games](#gus-native-games)
    - [UltraMID Games](#ultramid-games)
      - [Procedure](#procedure)
  - [HMI setup detection issue](#hmi-setup-detection-issue)
- [IBM PCjr](#ibm-pcjr)
  - [Configuration](#pcjr-configuration)
- [IBM PS/1](#ibm-ps1)
  - [Configuration](#ps1-configuration)
- [Innovation SSI 2001](#innovation-ssi-2001)
  - [Reproductions](#reproductions)
  - [Implementation](#implementation)
  - [Configuration](#innovation-ssi-2001-configuration)
  - [Supported Games](#innovation-ssi-2001-supported-games)
- [Parallel-Port DAC](#parallel-port-dac)
  - [Covox Speech Thing](#covox-speech-thing)
  - [Disney Sound Source](#disney-sound-source)
  - [Stereo-on-1 DAC](#stereo-on-1-dac)
  - [Configuration](#parallel-port-dac-configuration)
- [PC Speaker](#pc-speaker)
  - [Configuration](#pc-speaker-configuration)
- [Tandy 1000](#tandy-1000)
  - [Configuration](#tandy-configuration)

</details>

---
# Introduction

DOSBox Staging supports a wide range of sound cards that could be found in PCs of the era. **DOSBox Staging defaults to the Sound Blaster 16**, which is (mostly) backward compatible with earlier Sound Blaster models, as well as the popular AdLib sound card.

**Note**: DOSBox Staging only supports sound output. Any sound input capabilities (Mic, Line-In) these sound cards have, are not supported.

---
# Ad Lib

## AdLib Music Synthesizer Card

Released in 1987, and based on the Yamaha OPL2 chip, providing 9 channels mono FM sound. Often referred to simply as 'AdLib'. It was the first successful PC sound card, and is supported by many games of the era. Part of it's success was that it is a simple design that was easy to clone, as demonstrated by the Creative Labs Sound Blaster cards which quickly took over the market.

**Note**: Some games require the AdLib `SOUND.COM` TSR to be loaded. See the [Sound Driver pack] for details.

![AdLib_Music_Synthesizer_Card]

## AdLib Gold 1000

Released in late 1992, based on the Yamaha OPL3 chip, providing 9 channels of stereo FM sound, in addition to a 12bit DAC up-to 44kHz.
It only provides backward compatibility with the original AdLib card, not with the popular Sound Blasters.

While an excellent card at the time, it was beaten by the popular Sound Blaster cards and their clones. Ad Lib filed for bankruptcy shortly after.

![Adlib_Gold_1000]

## Configuration

DOSBox Staging does not provide true AdLib modes at this time, but as the original **AdLib Music Synthesizer Card** is very simple, it can be emulated using the following config settings:

```ini
[sblaster]
sbtype = none
oplmode = opl2
```

The OPL part of the **AdLib Gold 1000** is fully emulated, including the surround add-on module. There is no support for the DAC currently, which is not a problem as the only game that uses AdLib Gold is Dune, which doesn't use the DAC (it needs a Sound Blaster for digitised sounds).

```ini
[sblaster]
sbtype = none
oplmode = opl3gold
```

## References
- https://en.wikipedia.org/wiki/Ad_Lib,_Inc.
- https://www.dosdays.co.uk/topics/Manufacturers/adlib.php
- http://www.vgmpf.com/Wiki/index.php/AdLib_Gold_1000
- https://168-168-never.blogspot.com/2021/03/the-adlib-gold-experience.html
- [MobyGames - Games with AdLib sound support](https://www.mobygames.com/attribute/sheet/attributeId,21/)
- [MobyGames - Games with AdLib Gold sound support](https://www.mobygames.com/attribute/sheet/attributeId,76/p,2/)

[[Top]]

---
# Creative Labs

## Game Blaster

Released in August 1987 as the **Creative Music System** or **C/MS**, and subsequently re-branded as the Game Blaster. It features dual Philips SAA-1099 sound chips allowing for 6-channels, plus one noise channel of FM stereo sound.

Fewer than 100 games support this card.

This card can be emulated via the following setting:

```ini
[sblaster]
sbtype = gb
```

![ct1300b]

## Sound Blaster 1.x

Released in late 1989 as the **Sound Blaster**, it features full backward compatibility with both the **AdLib Music Synthesizer Card** and the **Game Blaster**. In addition, it adds an 8bit DAC up-to 22kHz for sound effect and speech samples.

![Soundblaster-1 0-ct1320]

A year later, a cost-reduced **Sound Blaster 1.5** was released, which made the Game Blaster compatibility optional (the customer could purchase an upgrade kit to restore the functionality). This card became _very popular_ and is therefore _supported by many DOS games of the era_.

This card can be emulated via the following setting (including Game Blaster emulation):

```ini
[sblaster]
sbtype = sb1
```

![Sound_Blaster_8bit]

## Sound Blaster 2.0

Released in October 1991, it upgrades the DAC to support up-to 44kHz samples, and adds software mixer support, but otherwise is functionally the same as the earlier Sound Blaster 1.5 card.

**Note**: This was the last Sound Blaster card to provide backward compatibility with the Game Blaster.

This card can be emulated via the following setting (including Game Blaster emulation):

```ini
[sblaster]
sbtype = sb2
```

![Soundblaster_2 0_CT1350B]

## Sound Blaster Pro

Released in May 1991 as the Sound Blaster Pro (aka **Sound Blaster Pro 1.0**). This card is backward compatible with the earlier Sound Blaster 1.5 cards. It features an upgraded DAC, supporting up-to 44kHz samples (as on the Sound Blaster 2.0), and software mixer support. 

One of its main feature though is that it provided dual Yamaha OPL2 chips for Stereo FM sound. Some games known to support it:

- [Formula 1 Grand Prix (aka World Circuit)](https://www.mobygames.com/game/dos/world-circuit)
- [F-15 Strike Eagle III](https://www.mobygames.com/game/dos/f-15-strike-eagle-iii)
- [Hi-Octane](https://www.mobygames.com/game/dos/hi-octane)
- [Ultima Underworld](https://www.mobygames.com/game/dos/ultima-underworld-the-stygian-abyss)

This is also the only card supported by the known OEM releases of **Microsoft Windows 3.0a with Multimedia Extensions**.

**Note**: Tandy sold an OEM version of this card as the **Tandy Sound Blaster Pro 16**. This is a SB Pro 1 card, and not an SB16.

This card can be emulated via the following setting:

```ini
[sblaster]
sbtype = sbpro1
```

![Sound Blaster Pro]

## Sound Blaster Pro 2

Released in late 1991. It is functionally the same as the earlier Sound Blaster Pro with one key difference. Instead of dual Yamaha OPL2 chips for stereo FM sound, it uses a single Yamaha OPL3 chip for equivalent functionality.

**Note**: Software written for the dual OPL chips of the Sound Blaster Pro 1 will not sound properly on a Sound Blaster Pro 2 (or vice-versa). As such it is important that the _right Sound Blaster Pro card_ is emulated for the game.

This card can be emulated via the following setting:

```ini
[sblaster]
sbtype = sbpro2
```

![Sound Blaster Pro 2]

## Sound Blaster 16

Release in June 1992. Backward compatible with the **Sound Blaster Pro 2**. It upgrades the DAC from 8bit to 16bit, allowing for true CD quality samples.

**This is the default sound card emulated by DOSBox Staging.**

**Note**: There are variations of the Sound Blaster 16 with an ASP (Advanced Signal Processor), also known as the CSP (Creative Signal Processor). Only a subset of the ASP functionality is implemented in DOSBox Staging. In general, you should not expect programs using the ASP to work properly.

## Sound Blaster Configuration

DOSBox Staging defaults to the following settings, regardless of Sound Blaster card emulated:

- IO Base             = 220
- IRQ                 = 7
- DMA                 = 1
- High DMA            = 5 (SB16 only)

This is important, as some games will ask for one or more of these settings during installation or startup, and providing the wrong values can result in no-sound, hanging sounds or crashes. In particular, early Sound Blaster cards defaulted to IRQ7, while starting with the SB Pro the default changed to IRQ5. This may cause some games to pre-select IRQ5 when you select a SB Pro or SB16, while DOSBox defaults to IRQ7 instead for all emulated Sound Blaster models.

Some games also require a driver or library to be present. See the [Sound Driver pack] for more details.

DOSBox Staging allows you to set the mixer levels before starting a game using the `mixer` command. However, starting with the Sound Blaster Pro 1 and Sound Blaster 2.0 cards, a software controlled mixer was added. Meaning that games can alter the various levels themselves. In some cases that may not produce the desired effect (e.g. voice samples too low compared to background music). If you want to disable the ability of games to modify the mixer, set `sbmixer = false` in the config file.

<details>
  <summary>Click to expand</summary>

```ini
[sblaster]
#              sbtype: Type of Sound Blaster to emulate. 'gb' is Game Blaster.
#                      Possible values: sb1, sb2, sbpro1, sbpro2, sb16, gb, none.
#              sbbase: The IO address of the Sound Blaster.
#                      Possible values: 220, 240, 260, 280, 2a0, 2c0, 2e0, 300.
#                 irq: The IRQ number of the Sound Blaster.
#                      Possible values: 7, 5, 3, 9, 10, 11, 12.
#                 dma: The DMA number of the Sound Blaster.
#                      Possible values: 1, 5, 0, 3, 6, 7.
#                hdma: The High DMA number of the Sound Blaster.
#                      Possible values: 1, 5, 0, 3, 6, 7.
#             sbmixer: Allow the Sound Blaster mixer to modify the DOSBox mixer.
#            sbwarmup: Silence initial DMA audio after card power-on, in milliseconds.
#                      This mitigates pops heard when starting many SB-based games.
#                      Reduce this if you notice intial playback is missing audio.
#             oplmode: Type of OPL emulation. On 'auto' the mode is determined by 'sbtype'.
#                      All OPL modes are AdLib-compatible, except for 'cms'.
#                      Possible values: auto, cms, opl2, dualopl2, opl3, opl3gold, none.
#           sb_filter: Type of filter to emulate for the Sound Blaster digital sound output:
#                        auto:      Use the appropriate filter determined by 'sbtype'.
#                        sb1, sb2, sbpro1, sbpro2, sb16:
#                                   Use the filter of this Sound Blaster model.
#                        modern:    Use linear interpolation upsampling that acts as a low-pass
#                                   filter; this is the legacy DOSBox behaviour (default).
#                        off:       Don't filter the output.
#                        <custom>:  One or two custom filters in the following format:
#                                     TYPE ORDER FREQ
#                                   Where TYPE can be 'hpf' (high-pass) or 'lpf' (low-pass),
#                                   ORDER is the order of the filter from 1 to 16
#                                   (1st order = 6dB/oct slope, 2nd order = 12dB/oct, etc.),
#                                   and FREQ is the cutoff frequency in Hz. Examples:
#                                      lpf 2 12000
#                                      hpf 3 120 lfp 1 6500
# sb_filter_always_on: Force the Sound Blaster filter to be always on
#                      (disallow programs from turning the filter off).
#          opl_filter: Type of filter to emulate for the Sound Blaster OPL output:
#                        auto:      Use the appropriate filter determined by 'sbtype' (default).
#                        sb1, sb2, sbpro1, sbpro2, sb16:
#                                   Use the filter of this Sound Blaster model.
#                        off:       Don't filter the output.
#                        <custom>:  Custom filter definition; see 'sb_filter' for details.
#          cms_filter: Filter for the Sound Blaster CMS output:
#                        on:        Filter the output (default).
#                        off:       Don't filter the output.
#                        <custom>:  Custom filter definition; see 'sb_filter' for details.

sbtype              = sb16
sbbase              = 220
irq                 = 7
dma                 = 1
hdma                = 5
sbmixer             = true
sbwarmup            = 100
oplmode             = auto
sb_filter           = modern
sb_filter_always_on = false
opl_filter          = auto
cms_filter          = on
```

</details>

![Soundblaster_16_CT2230]

## References
- https://en.wikipedia.org/wiki/Sound_Blaster
- https://dosdays.co.uk/topics/sb_sbpro.php
- https://dosdays.co.uk/topics/sb16.php
- http://nerdlypleasures.blogspot.com/2010/06/issues-with-sound-blasters.html

[[Top]]

---
# Gravis UltraSound

_The Gravis UltraSound (GUS) was notable at the time of its 1992 launch by providing sample-based music playback (marketed as "wavetable") using real-world sound recordings rather than artificial computer-generated waveforms, or "FM" synthesis, as the basis of a musical instrument. Samples of pianos or trumpets, for example, sound more like their real respective instruments._ -- [Wikipedia](https://en.wikipedia.org/wiki/Gravis_Ultrasound).

Up to 32 of these independent voices could be managed and mixed simultaneously in hardware, unlike the competing Sound Blaster cards that provided two (left and right) PCM playback streams, which had to be generated in software.

<p align="center">
  <img src="https://user-images.githubusercontent.com/8100500/191916830-9cbe4d61-e4a3-4043-843e-d6d7eef86070.jpg">
</p>

## Benefits

- **Quality**: the handful of games that took advantage of the GUS's hardware mixing capability were rewarded with greater dynamic range due to the GUS's sample interpolation or _"Interwave"_ as they called it.
    
    **One Must Fall 2097** and **Star Control 2** are two great examples where this quality difference is immediately apparent, with the games' 8-bit samples sounding much dirtier (or "fuzzy") when played via Sound Blaster versus Gravis UltraSound.

- **Noise floor**: The GUS classic [has a -85 dB noise floor]; significantly lower than the competing Sound Blaster and SBPro cards that produced noticeable hiss at high volumes.

- **Lower CPU usage**: The GUS was capable of mixing in hardware up to 32 independent voice streams at relatively high playback rates (~19 KHz at 32 voices and up to 44.1KHz at 14 voices), which was impossible for typical consumer 386 and 486 CPUs at the time. With the GUS offloading all of the playback effort, game (and demo) developers had almost the entire CPU available for other uses.

    The distinction here is that DOSBox Staging's GUS "hardware" emulation and mixing is performed in native-compiled code, which also consumes significantly fewer CPU cycles versus having the original DOS emulated software perform that work inside DOSBox Staging's emulated x86 code. For example, the MOD player "Impulse Tracker" performs its voice mixing entirely in software and simply outputs a stereo stream (and requires 10-fold the CPU cycles to do so) versus the "CapaMOD" player that offloads all the voice handling to the GUS hardware. 

## Types of Supported Game Audio

Despite its technical superiority, the GUS struggled to gain equivalent wide-spread adoption like the Sound Blaster achieved. To bolster consumer confidence they tried to be compatible with as many game audio engines as possible:

- **Gravis SBOS**: a Sound Blaster software emulator and FM translation layer; roughly 65 Sound Blaster-only games worked with it. DOSBox Staging users can entirely ignore this category, because DOSBox Staging offers excellent native Sound Blaster emulation.

- **Gravis UltraMID and MegaEM**: a Roland / SC55 / and MIDI translation layer that populated the GUS with wavetable samples that sounded similar to either Roland's or the General MIDI set, respectively. Roughly 100 games worked with UltraMID and 144 games worked with MegaEM. 

    DOSBox Staging users can also safely ignore this category because superior and flawless [Roland MT-32] emulation is available via [mt32emu]. Also General MIDI players such as [FluidSynth] or Timidity are available that offer true MIDI playback with far higher quality samples.
    
    There exists only a small number of games where the GUS MIDI banks offer comparable quality; see [below].

- **Native Support**: Roughly 40 games were developed that leveraged the GUS's multi-voice hardware mixing capabilities; also known as "tracker music". These are of the most interest to DOSBox Staging users, as their music is typically unique in sound composition (being sample-based) and superior in quality versus that offered by their Sound Blaster and/or MIDI equivalents. Check the list of supported [CDDA / GUS / MIDI games].

Follow that link to have a look at the list of [Gravis UltraSound supported games].


## Configuration

The following two sections describe how to configure DOSBox Staging for GUS-Native games and for those games that use the UltraMID `midi` files and/or `UltraMID.exe` Terminate and Stay Resident program ([TSR]).

Setting up `MEGAEM` and `SBOS` is not covered; please use DOSBox Staging's Sound Blaster and MIDI output for these games.

### GUS-Native Games

Those games support the Gravis UltraSound natively and simply need to be configured to use it. Such games do not use the `ultradir = /some/path` environment variable nor do they need the `ultramid.exe` Terminate and Stay Resident ([TSR]) program or any `midi` sound bank directory.

A list of GUS-Native games is available on the [CDDA / GUS / MIDI games] section of the Wiki.

**Note**: you might wonder why the famously touted **Crusader No Remorse** & **Crusader No Regret** games are not in the list. Similar to **Quake**, these games perform their music and effects mixing _entirely in software_, which is output to the Gravis UltraSound as a single 16-bit voice stream. Despite technically supporting the Gravis's hardware interface, they simply don't leverage any of its multi-voice capabilities - and because of that, they're not part of the [CDDA / GUS / MIDI games] list nor do they provide _any appreciable difference versus using the Sound Blaster 16_.

GUS-Native games should have all other sound devices **disabled**, DOSBox Staging's master mixer rate set to 44.1 KHz, and a fixed cycle count (typically) between `6000` and `20000`: 

<details>
  <summary>Click to expand</summary>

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

### UltraMID Games

The vast majority of games supporting `UltraMID` had their musical scores composed against a real MIDI player. So when these games' drivers map their MIDI instruments down to the GUS set, the resulting music sounds like a poor imitation of the real thing (ie: MIDI with a high-quality [Soundfont]).

We've only listed the following games where their music tracks sounds equivalent or acceptable in their own right vesus real General MIDI or MT-32 output. If you are aware of more, please raise an [issue] or edit this page.

- Hocus Pocus
- Rise of the Triad
- Turrican 2

UltraMID games are similar to native games in their configuration, however additionally rely on:
- the `ultradir` environment variable pointing to the `ULTRASND` directory,
- the  `midi` sound bank directory being present within the `ULTRASND` directory, and
- the (optional) presence of the `ultramid.exe` [TSR], which should be loaded prior to starting games that rely on it.

### Procedure

1. Start with the [GUS-Native configuration] setup described above.
2. Download and extract [ultrasnd.zip] ([mirror]) along-side your games or even inside a specific game's directory.
   
    **The resulting `ULTRASND` directory needs be available inside of a dosbox-mounted drive.**

3. Add the `ultradir` setting pointing to the mounted path of the `ULTRASND` directory, in your conf's `[gus]` section:

    ```ini
    [gus]
    gus      = true
    ultradir = c:\ultrasnd
    ```
4. Confirm your `ultradir` is setup properly, start DOSBox Staging and:
    * Type `c:`
    * Type `cd ultrasnd`
    * Type `dir`, and confirm this directory contains the `ultramid.exe` [TSR] and `midi` the sound bank directory. 

    **Note:** it's fine moving the `ULTRASND` directory to another location like to the [`U:` drive]. Just be sure to "mount" it whenever you launch the game and update the `ultradir` path accordingly.
5. All that's left is to **configure the game with GUS as the main sound card for music and/or digital effects**. You can do that usually via `setup.exe`, `setsound.exe`, or `install.exe` located in your game's directory.

Check the [config files section] for examples.


## HMI setup detection issue
Refer to the [HMI setup with GUS] section for a solution should your GUS card not being detected properly by the HMI middleware.

[[Top]]

---
# IBM PCjr
Released in March 1984, the IBM PCjr features a TI SN76496 sound chip with 3 channels, plus one noise channel of mono FM sound.

The PCjr was only on the market for roughly a year, before it was discontinued due to poor sales.

## PCjr Configuration
PCjr emulation is enabled by setting `machine=pcjr` in the dosbox config file. This will simultaneously also enable PCjr video emulation.

## References
- https://en.wikipedia.org/wiki/IBM_PCjr
- https://nerdlypleasures.blogspot.com/2015/10/the-journey-of-pcjrtandy-sound-chip.html
- [MobyGames - Games with PCjr and Tandy sound support](https://www.mobygames.com/attribute/sheet/attributeId,32/)
---
# IBM PS/1

The PS/1 Audio Card was released in 1990 by IBM exclusively for the IBM PS/1 line of computers. 

The card provided 3-voice sound along with a noise channel and an 8-bit DAC for digital sounds. The sound quality of the card was very similar to that of the IBM PCjr and Tandy 1000 computers. -- [[pixelatedarcade]]

The card's Programmable Sound Generator (PSG) is identical to the Texas Instruments SN76496 used in the IBM PCjr, but with a different input clock rate. For an in-depth comparison of the different incarnations of this chip and how it was used in various machines, see [Nerdy Pleasure's thorough write-up]. 

Support for the PS/1 Audio device in DOSBox was authored [by jmk] in 2008, and the patch has been carried forward into several forks including DOSBox Daum and DOSBox-X.

![ps1_audio_card1]

## PS/1 Configuration

By default, the PS/1 Audio card is disabled.  Turn it on using the following:

``` ini
[speaker]
ps1audio = on
```

## PS/1 Supported Games

Games known to have decent PS/1 Audio music and DAC sound effects include:

- BattleTech: The Crescent Hawks’ Revenge
- Castle of Dr. Brain
- Conquests of the Longbow: The Legend of Robin Rood
- The Dagger of Amon Ra
- Freddy Pharkas: Frontier Pharmacist
- Galleons of Glory: The Secret Voyage of Magellan
- Hoyle Classic Card Games
- King’s Quest V and VI
- Leather Goddesses of Phobos! 2
- Leisure Suit Larry 1 (1991), 5, and 6
- Lost Secret of the Rainforest
- The Manhole: New and Enhanced
- Mixed Up Fairy Tales
- Pepper’s Adventures in Time
- Police Quest 3 and In Pursuit of the Death Angel
- Prince of Persia 1 and 2
- Quest for Glory I (1992) and 2
- Roberta Williams’ Mixed-Up Mother Goose
- Shanghai II: Dragon’s Eye
- Silpheed version 3.2
- Space Quest I (1991) and IV
- The Treehouse

Note that many games claim PS/1 support although not including extensive music scores and effects: 

 - [pixelatedarcade]
 - https://www.mobygames.com/attribute/sheet/attributeId,86/offset,0/p,2/so,1a/

If you come across more games that have music and effects, please add them to the list.

[[Top]]

---
# Innovation SSI 2001
The SSI-2001 audio card was released in 1989 by the Innovation Computer Corporation. It brought Commodore's programmable sound generator chip, the Sound Interface Device (SID), to the PC. 

By this time, the SID chip had already helped initiate the demo scene and had made the Commodore 64 the best-selling home computer in history.

The SID was devised by engineer Robert "Bob" Yannes who was inspired by previous work in the synthesizer industry, but was not impressed by the current state of computer sound chips.  _"I thought the sound chips on the market, including those in the Atari computers, were primitive and obviously had been designed by people who knew nothing about music."_ — [Robert Yannes, [On the Edge: The Spectacular Rise and Fall of Commodore]]

Unfortunately the SSI-2001 never caught on and was only supported by a handful of games. The lack of support led to a lack of production, and many of the cards that did get produced were later cannibalized for their SID chips, meaning that only a couple of working cards are known to exist today. [[Reference](http://www.vgmpf.com/Wiki/index.php/SSI_2001)]

<p align="center">
  <img src="https://user-images.githubusercontent.com/8100500/191917696-f02341b0-5324-4501-a11b-04db89492d2b.jpg">
</p>

## Reproductions

Today, several SSI-2001 cards have been reproduced, such as this circa-2019 reproduction card [by Fagear] shared on the Vogons.org forums:

<p align="center">
  <img src="https://user-images.githubusercontent.com/1557255/115138611-1180a180-9fe2-11eb-94dd-2d837f15fb5f.jpg">
</p>

## Implementation

Emulation of the SID chip exists under the [reSID] and [derived projects]. Support for Innovation's SSI-2001 card in DOSBox was authored [by Vasyl] in 2006, and the patch has been carried forward into several forks including DOSBox Daum and DOSBox-X.

## Innovation SSI 2001 Configuration

Reproduction cards are the most likely (if not only) way to experience the SSI-2001 today on a hardware platform. To produce a similar experience, Staging provides similar settings that these cards offer, namely: selecting the model of SID chip to use, its clock rate, and filtering strength.

You can enable and configure support in Staging using the following section:

<details>
  <summary>Click to expand</summary>

``` ini
[innovation]
#   sidmodel: Model of chip to emulate in the Innovation SSI-2001 card:
#              - auto:  Selects the 6581 chip.
#              - 6581:  The original chip, known for its bassy and rich character.
#              - 8580:  A later revision that more closely matched the SID specification.
#                       It fixed the 6581's DC bias and is less prone to distortion.
#                       The 8580 is an option on reproduction cards, like the DuoSID.
#              - none:  Disables the card.
#             Possible values: auto, 6581, 8580, none.
#   sidclock: The SID chip's clock frequency, which is jumperable on reproduction cards.
#              - default: uses 0.895 MHz, per the original SSI-2001 card.
#              - c64ntsc: uses 1.023 MHz, per NTSC Commodore PCs and the DuoSID.
#              - c64pal:  uses 0.985 MHz, per PAL Commodore PCs and the DuoSID.
#              - hardsid: uses 1.000 MHz, available on the DuoSID.
#             Possible values: default, c64ntsc, c64pal, hardsid.
#    sidport: The IO port address of the Innovation SSI-2001.
#             Possible values: 240, 260, 280, 2a0, 2c0.
# 6581filter: The SID's analog filtering meant that each chip was physically unique.
#             Adjusts the 6581's filtering strength as a percent from 0 to 100.
# 8580filter: Adjusts the 8580's filtering strength as a percent from 0 to 100.

sidmodel   = auto
sidclock   = default
sidport    = 280
6581filter = 50
8580filter = 50
```

</details>

The above settings will produce the following in Ultima VI: [:speaker: click-to-play](https://user-images.githubusercontent.com/1557255/115122354-4eaa4c80-9f6c-11eb-9660-1feffb5183b7.mp4) 

## Innovation SSI 2001 Supported Games

Games that support the Innovation SSI-2001:
 - Airball
 - Bad Blood
 - Battle Chess II
 - BattleTech: The Crescent Hawks’ Revenge
 - F-19 Stealth Fighter
 - Falcon A.T.
 - Harpoon
 - Joe Montana Football
 - Lord of the Rings Volume 1
 - Red Storm Rising
 - Super Jeopardy
 - Ultima VI
 - Windwalker

## References
 - https://sudonull.com/post/29180-Innovation-SSI-2001-the-story-of-one-of-the-rarest-sound-cards-for-the-IBM-PC-and-its-replica-Audiom
 - https://retronn.de/imports/hwgal/hw_sound_card_innovation_ssi_2001_front.html
 - http://www.vgmpf.com/Wiki/index.php/SSI_2001
 - https://www.vogons.org/viewtopic.php?f=62&t=27045

[[Top]]

---
# Parallel-Port DAC

This is an adaptor which can be attached to the parallel printer port (aka LPT port) of a PC. Various adaptors were made, including clones. They were comparatively cheap and did not require the user to open the PC to install a sound card.

They only feature a DAC for playing (mostly short) sound samples and speech, and were as such not suited for background music in games.

## Covox Speech Thing

This parallel port dongle was released in 1987. It features a 8-bit mono DAC. Although it can in theory do CD quality sound, the sampling rate is limited by a combination of the parallel-port speed and the speed of the CPU. There is no DMA support or buffering, so high sampling rates will require a high-speed CPU, and use a lot of CPU cycles which can not be used by the game for other purposes.

Various clones were produced, and magazines even featured schematics such that people could make their own. One clone that you may find mentioned in the configuration options of some French produced games is the **Intersound MDO**.

![Covox Speech Thing]

## Disney Sound Source

Released in 1990, this is mostly a clone of the Covox Speech Thing. Unlike the Covox, it is however limited to 7kHz. But it does add a 16-byte FIFO buffer, making it less timing and CPU sensitive. Games developed for the Covox Speech Thing typically work on a Disney Sound Source, but not the other way around.

![Disney Sound Source]

## Stereo-on-1 DAC

This is a more modern Covox clone, but with stereo support. It is supported by [ModPlay v2], an Amiga MOD file player.

## Parallel-Port DAC Configuration

By default, the Parallel-Port DAC emulation is disabled. Set it to the desired type using the `lpt_dac` setting.
The DAC will be connected to a virtual LPT1 port provided by DOSBox Staging.

``` ini
[speaker]
#             lpt_dac: Type of DAC plugged into the parallel port:
#                        disney:    Disney Sound Source.
#                        covox:     Covox Speech Thing.
#                        ston1:     Stereo-on-1 DAC, in stereo up to 30 kHz.
#                        none/off:  Don't use a parallel port DAC (default).
#                      Possible values: none, disney, covox, ston1, off.
#      lpt_dac_filter: Filter for the LPT DAC audio device(s):
#                        on:        Filter the output (default).
#                        off:       Don't filter the output.
#                        <custom>:  Custom filter definition; see 'sb_filter' for details.
lpt_dac             = none
lpt_dac_filter      = on
```

## References
 - https://en.wikipedia.org/wiki/Covox_Speech_Thing
 - https://dosdays.co.uk/topics/parallel_port_soundcards.php
 - http://nerdlypleasures.blogspot.com/2014/09/the-mysterious-covox-pc-sound-devices.html
 - [Mobygames : Covox Speech Thing](https://www.mobygames.com/attribute/sheet/attributeId,43/p,2/)
 - [Mobygames : Intersound MDO](https://www.mobygames.com/attribute/sheet/attributeId,1860/p)
 - [Mobygames : Disney Sound Source](https://www.mobygames.com/attribute/sheet/attributeId,44/p,2/)

---
# PC Speaker
While not actually a sound card, the PC Speaker is the integrated mono speaker starting with the earliest IBM PC’s. It was really only meant for simple beeps, but ended up widely used by PC games as it was the lowest common-denominator for PC sound, despite its very limited capabilities.

It is effectively a single-channel square-wave generator, and with considerable CPU overhead, and some tricks, it is possible to get some half-decent sound out of it as demonstrated by RealSound.

Sound quality is heavily dependent on the type of speaker and the placement and PC case it is built into. Originally a dynamic speaker was used, but later model PCs use a tiny moving iron speaker instead which further reduces sound quality and volume.

PC Speaker emulation is enabled by default, but can be disabled by setting `pcspeaker=off` in the DOSBox config file.

## PC Speaker Configuration

```ini
[speaker]
#           pcspeaker: PC speaker emulation model:
#                        discrete: Waveform is created using discrete steps (default).
#                                  Works well for games that use RealSound-type effects.
#                        impulse:  Waveform is created using sinc impulses.
#                                  Recommended for square-wave games, like Commander Keen.
#                                  While improving accuracy, it is more CPU intensive.
#                        none/off: Don't use the PC Speaker.
#                      Possible values: discrete, impulse, none, off.
#    pcspeaker_filter: Filter for the PC Speaker output:
#                        on:        Filter the output (default).
#                        off:       Don't filter the output.
#                        <custom>:  Custom filter definition; see 'sb_filter' for details.
pcspeaker           = discrete
pcspeaker_filter    = on
```

## References
- https://en.wikipedia.org/wiki/PC_speaker
- https://en.wikipedia.org/wiki/RealSound

---
# Tandy 1000
Released in November 1984, the Tandy 1000 began as a clone of the IBM PCjr. It featured a similar TI SN76489 sound chip with 3 channels, plus one noise channel of mono FM sound.

Although there are some incompatibilities, many games supporting the IBM PCjr sound and video, also work on the Tandy 1000.

Tandy released many revisions of the Tandy 1000. Later revisions, like the Tandy 1000 SL, TL, TLX, RL and RLX models added an 8bit DAC, up-to 22kHz for digital sample sounds. Few games however support the Tandy DAC.

## Tandy Configuration
Tandy emulation is enabled by setting `machine=tandy` in the dosbox config file. This will simultaneously also enable Tandy video emulation.

Alternatively, Tandy sound emulation can be enabled for other `machine=` options using the `tandy=on` setting. But this only works for games that do not try to auto-detect a Tandy 1000 machine.

NOTE: Emulation of the Tandy DAC is only enabled if `sbtype=none` in the dosbox config file, due to resource conflicts.

```ini
[speaker]
#               tandy: Enable Tandy Sound System emulation.
#                      For 'auto', emulation is present only if machine is set to 'tandy'.
#                      Possible values: auto, on, off.
#        tandy_filter: Filter for the Tandy synth output:
#                        on:        Filter the output (default).
#                        off:       Don't filter the output.
#                        <custom>:  Custom filter definition; see 'sb_filter' for details.
#    tandy_dac_filter: Filter for the Tandy DAC output:
#                        on:        Filter the output (default).
#                        off:       Don't filter the output.
#                        <custom>:  Custom filter definition; see 'sb_filter' for details.

tandy               = auto
tandy_filter        = on
tandy_dac_filter    = on
```

## References
- https://en.wikipedia.org/wiki/Tandy_1000
- https://www.dosdays.co.uk/computers/Tandy%201000/tandy1000.php
- [MobyGames - Games with Tandy FM support](https://www.mobygames.com/attribute/sheet/attributeId,32/)
- [MobyGames - Games with Tandy DAC support](https://www.mobygames.com/attribute/sheet/attributeId,33/)

[[Top]]

---
[Adlib_Gold_1000]: https://user-images.githubusercontent.com/8100500/209944906-eb4a3b23-709c-4cbd-b717-755ce184677c.jpg
[AdLib_Music_Synthesizer_Card]: https://user-images.githubusercontent.com/8100500/209944191-27908b46-2366-4fa3-b455-040f865cd858.jpg
[below]: #ultramid-games
[by Fagear]: https://www.vogons.org/viewtopic.php?p=759708#p759708
[by jmk]: https://www.vogons.org/viewtopic.php?p=132826#p132826
[by Vasyl]: https://www.vogons.org/viewtopic.php?p=93689#p93689
[CDDA / GUS / MIDI games]: Games-with-CD-DA,-GUS-and-MIDI-audio
[config files section]: Config-file-examples
[Covox Speech Thing]: https://user-images.githubusercontent.com/17701098/205502563-93502994-ab7a-489e-bae4-8711695b788c.png
[ct1300b]: https://user-images.githubusercontent.com/8100500/209944575-5ab2efdf-6ba6-4d9b-a40d-8fcfb6baab97.jpg
[derived projects]: https://sourceforge.net/projects/sidplay-residfp/
[Disney Sound Source]: https://user-images.githubusercontent.com/17701098/205502926-cfebf763-4801-4db7-932d-24a1eae94beb.png
[FluidSynth]: MIDI#fluidsynth-gm
[Gravis UltraSound supported games]: https://www.mobygames.com/attribute/sheet/attributeId,20/
[GUS-Native configuration]: #gus-native-games
[has a -85 dB noise floor]: https://www.epanorama.net/documents/soundcardtest/gus_classic.html
[HMI setup with GUS]: Sound-issues#hmi-setup-with-gus
[issue]: https://github.com/dosbox-staging/dosbox-staging/issues
[ModPlay v2]: https://awe.com/mark/dev/modplay.html
[mt32emu]: MIDI#mt32emu
[Nerdy Pleasure's thorough write-up]: http://nerdlypleasures.blogspot.com/2015/10/the-journey-of-pcjrtandy-sound-chip.html
[On the Edge: The Spectacular Rise and Fall of Commodore]: https://en.wikipedia.org/wiki/MOS_Technology_6581
[pixelatedarcade]: https://www.pixelatedarcade.com/tech_attributes/overview/ibm-ps-1-audio-card
[ps1_audio_card1]: https://user-images.githubusercontent.com/8100500/210225224-aec2c284-f573-425c-842f-872a9d01dfd9.jpg
[reSID]: http://sidplay2.sourceforge.net/
[Roland MT-32]: MIDI#roland-mt-32
[Soundblaster-1 0-ct1320]: https://user-images.githubusercontent.com/8100500/209944621-e9c5f89a-ca24-4f5b-a4ac-f4bf84f76be0.jpg
[Sound_Blaster_8bit]: https://user-images.githubusercontent.com/8100500/209945261-c731c59a-d93a-40b3-bbc8-a834af0ad0af.JPG
[Soundblaster_2 0_CT1350B]: https://user-images.githubusercontent.com/8100500/209945507-2a188126-f686-4f4c-9443-ecba122e947e.jpg
[Sound Blaster Pro]: https://user-images.githubusercontent.com/8100500/209945713-0d83d877-ea52-4f58-8ee8-49872e5e55d5.jpg
[Sound Blaster Pro 2]: https://user-images.githubusercontent.com/8100500/209946279-3467a774-3fc7-4d8a-9948-ef350588c56d.jpg
[Soundblaster_16_CT2230]: https://user-images.githubusercontent.com/8100500/209946654-9f246401-44bc-4158-bd6a-b102016b9621.jpg
[Sound Driver pack]: https://www.vogons.org/viewtopic.php?f=33&t=76607p
[Soundfont]: MIDI#soundfonts
[Top]: Sound-Cards
[TSR]: https://en.wikipedia.org/wiki/Terminate_and_stay_resident_program
[`U:` drive]: Add-Utilities#u-drive
[ultrasnd.zip]: https://github.com/dosbox-staging/dosbox-staging/files/9690113/ultrasnd.zip
[mirror]: https://drive.google.com/file/d/1eKzcpKvIR4_V4jTLHu5-6IHIMMCX0o2H/view