# Draft. To be completed!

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


### Sound Fonts (alphabetical order)

| Name        | Size        | Free<sup>*</sup>   | License                                | Packages
|--           |--           |--                  |--                                      |--
| [Arachno]   | 155 MB      | No                 | *non-commercial*                       | -
| [Crisis GM] | 1.57 **GB** | No                 | *"free" for home use, can be licensed* | -
| [FatBoy]    | 316 MB      | No                 | *share-alike, non-commercial*          | AUR: `soundfont-fatboy`
| FluidR3     |             | Yes                | custom/MIT                             | [FluidR3 packages]

* - All listed soundfonts can be used for playing the games; non-free means a font can't be freely used in some cases

[Arachno]: http://www.arachnosoft.com/main/download.php?id=soundfont-sf2
[Crisis GM]: http://www.bismutnetwork.com/04CrisisGeneralMidi/Soundfont3.0.php
[FatBoy]: https://fatboy.site/
[FluidR3 packages]: https://repology.org/project/fluid-soundfont/versions

TODO: move rest of soundfonts to the table above

* [GeneralUser](http://schristiancollins.com/generaluser.php) (~30MB)
* [Musyng Kite (former Evanessence)](https://www.kvraudio.com/forum/viewtopic.php?t=351893) (~1GB!)
* [OmegaGMGS2](http://www.mediafire.com/download/2as606szvw1pbw8/OmegaGMGS2.sf2) (265MB)
* [Roland SC-55](https://musical-artifacts.com/artifacts/1228) (~45MB)
* [SGM-NicePianosGuitarsBass](https://drive.google.com/file/d/1WJuNdjHXUF7n9D7jPykZOOvIsU3q6i3g/view?usp=sharing) (~310MB)
* [SGM-Sal-Guit-Bass](https://drive.google.com/file/d/1HV8L5FdX5xZDqpJ83UCaoWPaHFQrLKHj/view?usp=sharing) (~520MB)
* [Timbres of Heaven](http://midkar.com/soundfonts/) (287MB)
* [Titanic SoundFont](https://www.google.com/search?q=Titanic+SoundFont) (289MB)
* [Yamaha](https://www.google.com/search?client=firefox-b-d&q=yamaha+xg+sound+set)

### Recommended players
* Timidity++ 
* FluidSynth

### References:
* https://github.com/dosbox-staging/dosbox-staging/issues/572
* https://github.com/dosbox-staging/dosbox-staging/pull/539