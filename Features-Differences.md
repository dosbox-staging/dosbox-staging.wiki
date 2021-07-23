- [Differences compared to upstream DOSBox "SVN"](#differences-compared-to-upstream-dosbox-svn)
- [Codecs supported for CD-DA emulation](#codecs-supported-for-cd-da-emulation)
- [For developers](#for-developers)

---
## Differences compared to upstream DOSBox "SVN"
 
| *Feature*                   | *DOSBox Staging*                                     | *DOSBox SVN*
|-                            |-                                                     |-
| **Pixel-perfect mode**      | Yes (`output=openglpp` or `output=texturepp`)        | N/A
| **Resizable window**        | Yes (for all `output=opengl` modes)                  | N/A
| **Relative window size**    | Yes (`windowresolution=small`, `medium`, or `large`) | `windowresolution=X%`
| **[OPL] emulators**         | compat, fast, mame, nuked<sup>[8]</sup>              | compat, fast, mame
| **[CGA]/mono support**      | Yes (`machine=cga_mono`)<sup>[9]</sup>               | Only CGA with colour
| **PCjr CGA composite mode** | Yes (`machine=pcjr` with composite hotkeys)          | N/A
| **[Wayland] support**       | Experimental (use `SDL_VIDEODRIVER=wayland`)         | N/A
| **Modem phonebook file**    | Yes (`phonebookfile=<name>`)                         | N/A
| **Autotype command**        | Yes<sup>[10]</sup>                                   | N/A
| **Startup verbosity**       | Yes<sup>[11]</sup>                                   | N/A
| **[GUS] enhancements**      | Yes<sup>[12]</sup>                                   | N/A
| **Raw mouse input**         | Yes (`raw_mouse_input=true`)                         | N/A
| **[FluidSynth][FS] MIDI**   | Yes<sup>[13]</sup> (FluidSynth 2.x)                  | Only external synths
| **[MT-32] emulator**        | Yes<sup>＊</sup> (libmt32emu 2.4.2)                  | N/A

<sup>＊- Requires original ROM files</sup>

[OPL]: https://en.wikipedia.org/wiki/Yamaha_YMF262
[CGA]: https://en.wikipedia.org/wiki/Color_Graphics_Adapter
[Wayland]: https://en.wikipedia.org/wiki/Wayland_(display_server_protocol)
[GUS]:   https://en.wikipedia.org/wiki/Gravis_Ultrasound
[MT-32]: https://en.wikipedia.org/wiki/Roland_MT-32
[FS]:    http://www.fluidsynth.org/
[8]:     https://www.vogons.org/viewtopic.php?f=9&t=37782
[9]:     https://github.com/dosbox-staging/dosbox-staging/commit/ffe3c5ab7fb5e28bae78f07ea987904f391a7cf8
[10]:    https://github.com/dosbox-staging/dosbox-staging/commit/239396fec83dbba6a1eb1a0f4461f4a427d2be38
[11]:    https://github.com/dosbox-staging/dosbox-staging/pull/477
[12]:    https://github.com/dosbox-staging/dosbox-staging/wiki/Gravis-UltraSound-Enhancements
[13]:    https://github.com/dosbox-staging/dosbox-staging/issues/262#issuecomment-734719260

---
## Codecs supported for CD-DA emulation

DOSBox Staging does not support audio playback using physical CDs. Using CD Digital Audio emulation (loading CD music via [cue sheets](https://en.wikipedia.org/wiki/Cue_sheet_(computing)) or mounting [ISO images](https://en.wikipedia.org/wiki/ISO_image)) is preferred instead.

|                | DOSBox Staging<sup>†</sup> | DOSBox SVN<sup>‡</sup>
|-               |-                           |-
| **Opus**       | Yes (libopus)              | No
| **OGG/Vorbis** | Yes (built-in)             | Yes - SDL\_sound 1.2 (libvorbis)<sup>[6],＊</sup>
| **MP3**        | Yes (built-in)             | Yes - SDL\_sound 1.2 (libmpg123)<sup>[6],＊,§</sup>
| **FLAC**       | Yes (built-in)             | No<sup>§</sup>
| **WAV**        | Yes (built-in)             | Yes - SDL\_sound 1.2 (built-in)<sup>[7],＊</sup>
| **AIFF**       | No                         | Yes - SDL\_sound 1.2 (built-in)<sup>[7],＊</sup>

<sup>＊- SDL 1.2 was last updated 2013-08-17 and SDL\_sound 2008-04-20</sup>\
<sup>† - 8/16/24 bit-depth, 22.05/44.1/48 kHz, and mono or stereo</sup>\
<sup>‡ - 44.1 kHz stereo only</sup>\
<sup>§ - Broken or unsupported in either SDL\_sound or DOSBox</sup>

[6]:https://www.dosbox.com/wiki/MOUNT#Mounting_a_CUE.2FBIN-Pair_as_volume
[7]:https://sourceforge.net/p/dosbox/code-0/HEAD/tree/dosbox/trunk/src/dos/cdrom_image.cpp#l536

---

## For developers

|                                | DOSBox Staging                | DOSBox
|-                               |-                              |-
| **Version control**            | Git                           | [SVN]
| **Language**                   | C++14                         | C++03<sup>[1]</sup>
| **SDL**                        | >= 2.0.5                      | 1.2<sup>＊</sup>
| **Buildsystem**                | Meson or Visual Studio 2019   | Autotools or Visual Studio 2003
| **CI**                         | Yes                           | No
| **Static analysis**            | Yes<sup>[2],[3],[4],[5]</sup> | No
| **Dynamic analysis**           | Yes                           | No
| **clang-format**               | Yes                           | No
| **[Development builds]**       | Yes                           | No
| **Unit tests**                 | Yes<sup>[6]</sup>             | No
| **Automated regression tests** | WIP                           | No

[SVN]:https://sourceforge.net/projects/dosbox/
[1]:https://sourceforge.net/p/dosbox/patches/283/
[2]:https://github.com/dosbox-staging/dosbox-staging/actions?query=workflow%3A%22Code+analysis%22
[3]:https://lgtm.com/projects/g/dosbox-staging/dosbox-staging/
[4]:https://scan.coverity.com/projects/dosbox-staging
[5]:https://github.com/dosbox-staging/dosbox-staging/actions?query=workflow%3A%22PVS-Studio+analysis%22
[6]:tests/README.md
[Development builds]:https://dosbox-staging.github.io/downloads/devel/