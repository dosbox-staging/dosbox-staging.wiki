- [Introduction](#introduction)
  - [MT-32](#mt-32)
  - [General Midi](#general-midi)
  - [Players](#players)
- [Configuration](#configuration)
- [SoundFonts](#soundfonts)
  - [Free](#free)
  - [Non-Free](#non-free)
  - [Not Recommended](#not-recommended)
- [References](#references)

---
# Introduction (Draft. To be completed!)

FluidSynth is real-time, high-quality, cross-platform software MIDI
synthesiser based on SoundFont 2 specification.

http://www.fluidsynth.org/

World moved on to FluidSynth 2.x in the meantime; the patch was picked
up by realnc and significantly improved to support FluidSynth 2.x and
modern C++ (for his RetroArch dosbox-core); I picked up this version,
cleaned it up for consistency with other DOSBox code and ported to
dosbox-staging.

The integration with FluidSynth will be turned on by default; if version
2.0.0 or newer is missing, then configure script exits with an error.

User can explicitly disable the integration by passing
--disable-fluidsynth parameter.

FluidSynth 2.x has many, many options - but not all of them should be
exposed as user-facing tweaks; trim down the initial selection to bare
minimum and improve documentation of those few.

See all available options here:
http://www.fluidsynth.org/api/fluidsettings.xml

There's also additional perk: with built-in support, the sound is being mixed via internal DOSBox mixer - thus we can control sound levels internally, OS controls sound from a single source, and external recording software (e.g. OBS) is easier to configure :)

Compared to other FluidSynth patches we have:

    a bit improved soundfont loading :)
    new FluidSynth-specific .conf section with better documentation and conf entries more in line with rest of .conf file
    using stack-allocated buffer for transferring samples to mixer (other DOSBox channels using signed 16-bit samples do the same); should prevent some cache trashing and prevents alignment issues
    brought back copyright statement on top of the file + SPDX identifier, because it's important
    removed chorus and reverb tweaks (at least for now); I am not convinced these should be user-selectable - both effects are enabled of course (using FluidSynth defaults)

Some observations:

    FSYNTH channel seems to be somewhat quiet compared to SB, at least in the games I tried (can be tweaked using mixer command of course)
    I did no performance testing at all; I expect there will be at least small performance penalty
    On Linux, FSYNTH is usually being enabled by default because ALSA MIDI handler looks for weird ports to be open by default - that's bad
    Seems to work much better than FluidSynth 1.x I used in the past :)
    I noticed our new pop-sound-protect implemented by @kcgen ("envelope") does its job and prevents some rare popping while using FluidSynth :)


## MT-32

## General Midi

## Players
* Timidity++ 
* FluidSynth

---
# Configuration
Soundfonts can have wildly different average amplitude levels resulting in
inconsistent output volumes when a user different sound fonts for various
games.

This commit lets users adjust a given soundfont's output level and thereby
allowing them to normalize the output volume, independent of the levels used
(or prefered) for a given game.

User can specify this as an optional second parameter following the soundfont
filename in the "soundfont = " configuration parameter.

Values can range from 1 to 500; or 1% up to 500% of the original levels.
If an invalid value is provided, it defaults to no-scaling or native levels.

For example:

soundfont = /path to/soundfont.sf2       # default, no scaling up or down.
soundfont = /path to/soundfont.sf2  1    # attentuates to 1% of original.
soundfont = /path to/soundfont.sf2  50   # attenuates to 50% of original.
soundfont = /path to/soundfont.sf2  200  # amplifies by 200% of original.
soundfont = /path to/soundfont.sf2  800  # out of bounds, reset to default.
soundfont = /path to/soundfont.sf2 -35   # out of bounds, reset to default.

The user is informed when a soundfont is loaded (or not loaded), along
with any attenuation or amplification percentage.

---
# Soundfonts

_All listed soundfonts are "ok" for personal use. Soundfonts marked "Non-free" have various usage limitations - check licensing info for the font to learn more; sometimes licensing info is embedded in the font file itself._

### Free

| Name                | Size        | License                                                   | Packages
|--                   |--           |--                                                         |--
| FluidR3             | 148 MB      | **Free** - custom (MIT-like)                              | [repology: fluid]
| [GeneralUser]       | 31 MB       | **Free** - custom license                                 | [repology: generaluser]
| [Musyng Kite]       | 990 MB      | **Free** - [CC BY-SA 3.0]                                 | ?

### Non-Free

| Name                | Size        | License                                                   | Packages
|--                   |--           |--                                                         |--
| [Arachno]           | 155 MB      | **Non-free** - "free" for non-commercial use              | AUR: `soundfont-arachno`
| [Crisis GM]         | 1.57 **GB** | **Non-free** - "free" for home use, paid otherwise        | -
| [FatBoy]            | 316 MB      | **Non-free** - "free" for non-commercial use, share-alike | AUR: `soundfont-fatboy`
| [OmegaGMGS2]        | 278 MB      | **Non-free** - "free" to download                         | -
| [Patch93's SC-55]   | 45 MB       | **Non-free** - *legally grey area*                        | -
| [Timbres of Heaven] | 436 MB      | **Non-free** - several contradicting license statements   | AUR: `soundfont-toh`
| [Titanic]           | 288 MB      | **Non-free** - missing license; "not for commercial use"  | AUR: `soundfont-titanic`

### Not recommended

Below soundfonts are simply not appropriate for gaming.

| Name                        | Size        | License     | Packages
|--                           |--           |--           |--
| [SGM-NicePianosGuitarsBass] | 310 MB      | -           | -
| [SGM-Sal-Guit-Bass]         | 520 MB      | -           | -

[Arachno]: http://www.arachnosoft.com/main/download.php?id=soundfont-sf2
[Crisis GM]: http://www.bismutnetwork.com/04CrisisGeneralMidi/Soundfont3.0.php
[FatBoy]: https://fatboy.site/
[GeneralUser]: http://schristiancollins.com/generaluser.php
[Musyng Kite]: https://www.kvraudio.com/forum/viewtopic.php?t=351893
[OmegaGMGS2]: https://musescore.org/en/node/109371
[Patch93's SC-55]: https://musical-artifacts.com/artifacts/1228
[SGM-NicePianosGuitarsBass]: https://drive.google.com/file/d/1WJuNdjHXUF7n9D7jPykZOOvIsU3q6i3g/view?usp=sharing
[SGM-Sal-Guit-Bass]: https://drive.google.com/file/d/1HV8L5FdX5xZDqpJ83UCaoWPaHFQrLKHj/view?usp=sharing
[Timbres of Heaven]: http://midkar.com/soundfonts/
[Titanic]: https://www.dropbox.com/s/5yzhvlrkf7s3tb2/titanic.sf2

[repology: fluid]: https://repology.org/project/fluid-soundfont/versions
[repology: generaluser]: https://repology.org/project/generaluser-soundfont/versions
[CC BY-SA 3.0]: https://creativecommons.org/licenses/by-sa/3.0/


---
# References:
* https://github.com/dosbox-staging/dosbox-staging/issues/572
* https://github.com/dosbox-staging/dosbox-staging/pull/539
* https://github.com/dosbox-staging/dosbox-staging/commit/9357eebacea94bcfd1cbb668a384545409da3f03