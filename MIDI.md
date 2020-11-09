- [Introduction](#introduction)
  - [MT-32](#mt-32)
  - [General Midi](#general-midi)
  - [Players](#players)
- [SoundFonts](#soundfonts)
- [Configuration](#configuration)
  - [Output Level](#output-level)
- [References](#references)

---
# Introduction

The digital equivalent of sheet music, MIDI (acronym for **M**usical **I**nstrument **D**igital **I**nterface) was commonly utilized by the video games of yesterday. MIDI doesn't have any sound information in it per se, therefore the quality of the samples utilized by your MIDI synthesizer determines the quality of your MIDI sound as much as the composition itself.

_A file format that stores and exchanges the data is also defined. Advantages of MIDI include small file size, ease of modification and manipulation and a wide choice of electronic instruments and synthesizer or digitally-sampled sounds. A MIDI recording of a performance on a keyboard could sound like a piano or other keyboard instrument; however, since MIDI records the messages and information about their notes and not the specific sounds, this recording could be changed to many other sounds, ranging from synthesized or sampled guitar or flute to full orchestra. A MIDI recording is not an audio signal, as with a sound recording made with a microphone._

-- continue reading on [Wikipedia](https://en.wikipedia.org/wiki/MIDI)

## MT-32  (Draft. To be completed!)

## General Midi  (Draft. To be completed!)

## Players (Draft. To be completed!)
* Timidity++ 
* FluidSynth

FluidSynth is real-time, high-quality, cross-platform software MIDI synthesiser based on SoundFont 2 specification.

http://www.fluidsynth.org/

World moved on to FluidSynth 2.x in the meantime; the patch was picked up by realnc and significantly improved to support FluidSynth 2.x and modern C++ (for his RetroArch dosbox-core); I picked up this version, cleaned it up for consistency with other DOSBox code and ported to dosbox-staging.

The integration with FluidSynth will be turned on by default; if version 2.0.0 or newer is missing, then configure script exits with an error.

User can explicitly disable the integration by passing --disable-fluidsynth parameter.

FluidSynth 2.x has many, many options - but not all of them should be exposed as user-facing tweaks; trim down the initial selection to bare minimum and improve documentation of those few.

See all available options here: http://www.fluidsynth.org/api/fluidsettings.xml

There's also additional perk: with built-in support, the sound is being mixed via internal DOSBox mixer - thus we can control sound levels internally, OS controls sound from a single source, and external recording software (e.g. OBS) is easier to configure :)

Compared to other FluidSynth patches we have:

* a bit improved soundfont loading :)
* new FluidSynth-specific .conf section with better documentation and conf entries more in line with rest of .conf file
* using stack-allocated buffer for transferring samples to mixer (other DOSBox channels using signed 16-bit samples do the same); should prevent some cache trashing and prevents alignment issues
* brought back copyright statement on top of the file + SPDX identifier, because it's important
* removed chorus and reverb tweaks (at least for now); I am not convinced these should be user-selectable - both effects are enabled of course (using FluidSynth defaults)

**Important note:**

FSYNTH channel seems to be _somewhat quiet_ compared to SoundBlaster, at least in some games (can be tweaked using [MIXER](https://github.com/dosbox-staging/dosbox-staging/wiki/Sound-issues#cd-audio-too-loudcant-hear-sound-effects) command). On Linux, FSYNTH is usually being enabled by default because ALSA MIDI handler looks for weird ports to be open by default - that's bad. DOSBox Staging new pop-sound-protect implemented by @kcgen ("envelope") does its job and prevents some rare popping while using FluidSynth :)

---
# Soundfonts

To put it simply, a soundFont is a library of instrumental sound samples, instructions and parameters which, when loaded by a compatible synthesizer (either implemented in hardware or in software), will dramatically change the sound of MIDI output. It follows that your choice of soundFont can have a noticeable impact on your classic video game experience.

Please keep in mind soundfonts can have **_wildly different average amplitude levels_** resulting in inconsistent output volumes when a user relies on different soundfonts for various games.

_All listed soundfonts are "ok" for personal use. Soundfonts marked "Non-free" have various usage limitations - check licensing info for the font to learn more; sometimes licensing info is embedded in the font file itself._

_Recommended soundfonts are with gaming in mind._

| Name                | Size        | License                                    | Free | Recommended | Packages
|--                   |--           |--                                          | :---: |    :---:    |--
| [Arachno]           | 155 MB      | "free" for non-commercial use              | ❌ |               | AUR: `soundfont-arachno`
| [Crisis GM]         | 1.57 **GB** | "free" for home use, paid otherwise        | ❌ |               | -
| [FatBoy]            | 316 MB      | "free" for non-commercial use, share-alike | ❌ |              | AUR: `soundfont-fatboy`
| FluidR3             | 148 MB      | custom (MIT-like)                          | ✔️ |   ✔️         | [repology: fluid]
| [GeneralUser]       | 31 MB       | custom license                             | ✔️ |              | [repology: generaluser]
| [Musyng Kite]       | 990 MB      | [CC BY-SA 3.0]                             | ✔️ |              | ?
| [OmegaGMGS2]        | 278 MB      | "free" to download                         | ❌ |              | -
| [Patch93's SC-55]   | 45 MB       | *legally grey area*                        | ❌ |              | -
| [SGM-NicePianosGuitarsBass] | 310 MB | -                                       | ❌ |   ❌        | -
| [SGM-Sal-Guit-Bass]         | 520 MB | -                                       | ❌ |   ❌        | -
| [Timbres of Heaven] | 436 MB      | several contradicting license statements   | ❌ |              | AUR: `soundfont-toh`
| [Titanic]           | 288 MB      | missing license; "not for commercial use"  | ❌ |              | AUR: `soundfont-titanic`

[Arachno]: http://www.arachnosoft.com/main/download.php?id=soundfont-sf2
[CC BY-SA 3.0]: https://creativecommons.org/licenses/by-sa/3.0/
[Crisis GM]: http://www.bismutnetwork.com/04CrisisGeneralMidi/Soundfont3.0.php
[FatBoy]: https://fatboy.site/
[GeneralUser]: http://schristiancollins.com/generaluser.php
[Musyng Kite]: https://www.kvraudio.com/forum/viewtopic.php?t=351893
[OmegaGMGS2]: https://musescore.org/en/node/109371
[Patch93's SC-55]: https://musical-artifacts.com/artifacts/1228
[repology: fluid]: https://repology.org/project/fluid-soundfont/versions
[repology: generaluser]: https://repology.org/project/generaluser-soundfont/versions
[SGM-NicePianosGuitarsBass]: https://drive.google.com/file/d/1WJuNdjHXUF7n9D7jPykZOOvIsU3q6i3g/view?usp=sharing
[SGM-Sal-Guit-Bass]: https://drive.google.com/file/d/1HV8L5FdX5xZDqpJ83UCaoWPaHFQrLKHj/view?usp=sharing
[Timbres of Heaven]: http://midkar.com/soundfonts/
[Titanic]: https://www.dropbox.com/s/5yzhvlrkf7s3tb2/titanic.sf2

---
# Configuration

When your DOSBox Staging version comes with Fluidsynth support you should be able to edit your `dosbox-staging-git.conf` file to modify the following sections.

```
[midi]
#     mpu401: Type of MPU-401 to emulate.
#             Possible values: intelligent, uart, none.
#     mididevice: Device that will receive the MIDI data from emulated MPU-401.
#             Use 'fluidsynth' to select built-in software synthesiser,
#             see the fluidsynth section for detailed configuration.
#             Use 'auto' to pick the first working device.
#             Possible values: auto, oss, alsa, fluidsynth, none.
#     midiconfig: Special configuration options for the device driver. This is usually the id or part of the name of the device you want to use
#             (find the id/name with mixer/listmidi).
#             Or in the case of coreaudio, you can specify a soundfont here.
#             When using a Roland MT-32 rev. 0 as midi output device, some games may require a delay in order to prevent 'buffer overflow' issues.
#             In that case, add 'delaysysex', for example: midiconfig=2 delaysysex
#             See the README/Manual for more details.

mpu401     = intelligent
mididevice = fluidsynth
midiconfig = 128:0

[fluidsynth]
#    soundfont: Path to a SoundFont file in .sf2 format to use with FluidSynth.
#    fluid_rate: The sample rate of the audio generated by the synthesizer.
#                (min 8000, max 96000)
#    synth_threads: If set to a value greater than 1, then additional synthesis
#                   threads will be created to take advantage of many CPU cores.
#                   (min 1, max 256)

soundfont     = /path to/soundfont.sf2
fluid_rate    = 44100
synth_threads = 2
```

Thanks to the layering approach of DOSBox [configuration files](https://github.com/dosbox-staging/dosbox-staging/wiki/Config-file-examples), you could pick a specific soundfont per game.

### Output level

With DOSBox Staging it's possible to let users adjust a given soundfont's output level and thereby allowing them to normalize the output volume, independent of the levels used (or prefered) for a given game. User can specify this as an optional second parameter following the soundfont filename in the `soundfont = ` configuration parameter.

Values can range from **1 to 500**; or 1% up to 500% of the original levels. If an invalid value is provided, it defaults to no-scaling or native levels. For example:

```
soundfont = /path to/soundfont.sf2       # default, no scaling up or down.
soundfont = /path to/soundfont.sf2  1    # attentuates to 1% of original.
soundfont = /path to/soundfont.sf2  50   # attenuates to 50% of original.
soundfont = /path to/soundfont.sf2  200  # amplifies by 200% of original.
soundfont = /path to/soundfont.sf2  800  # out of bounds, reset to default.
soundfont = /path to/soundfont.sf2 -35   # out of bounds, reset to default.
```

The user is informed when a soundfont is loaded (or not loaded), along with any attenuation or amplification percentage.

---
# References:
* https://github.com/dosbox-staging/dosbox-staging/issues/572
* https://github.com/dosbox-staging/dosbox-staging/pull/539
* https://github.com/dosbox-staging/dosbox-staging/commit/9357eebacea94bcfd1cbb668a384545409da3f03