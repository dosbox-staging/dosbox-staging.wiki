<details>
  <summary>Table of contents (click to expand)</summary>

- [Introduction](#introduction)
  - [Motivation](#motivation)
  - [Hardware Accuracy](#hardware-accuracy)
- [Development](#development)
  - [Scope](#scope)
  - [Credits](#credits)
- [Audio comparisons](#audio-comparisons)
  - [Waveform and channel comparison (Silverball)](#visual-comparison-silverball)

</details>

---
# Introduction

Gravis UltraSound (GUS) emulation within DOSBox has been very well programmed to replicate playback behavior of the original hardware, often matching algorithms documented in component processor specifications. The DOSBox-X project has expanded on this by including timed DMA transfers, mixing capabilities, and recording - all of which are necessary for improved emulation under Windows 3.1 and 95. 

## Motivation

All of that goodness aside, there are still concerns with GUS emulation:
- https://github.com/dosbox-staging/dosbox-staging/issues/425 - Low output volume versus Sound Blaster 
- https://github.com/dosbox-staging/dosbox-staging/issues/424 - Not implementing constant power panning as described in Gravis' SDK
- https://github.com/dosbox-staging/dosbox-staging/issues/278 - Issues with stereo separation and volume, as well as no output in some cases (Quake).

## Hardware Accuracy

Addressing some of these involved deviating from the current hardware-accurate implementation. Why would we consider such blasphemy? A quote says it well:

_"The pieces of software that people want to enjoy are largely important works of digital art from a bygone era. Art is meant to be enjoyed. Presenting art in a format which is not acceptable in the current day and age is doing the artwork and its creators a great disservice"_ --  **@heydojo**.

To that end, the dosbox-staging project strives to meet today's expectations on modern hardware. If that means not strictly matching original hardware behavior, then we will do so if it stays faithful to the game authors' intentions.

[[Top]]

---
# Development

The DOSBox Staging project has addressed these GUS issues through the following changes:

- Provides large DMA transfers of up to 8 KB/each.
- Uses PCM samples as-is without bit-shifting them upward or downward in volume.
- Handles the samples' fractional "inter-wave" portion using floating-point math.
- Performs volume dampening using floating point values ranging from 1.0 down to 0.0.
- Performs -3 dB constant power panning per the Gravis SDK.
- Accumulates the set of active voices using floating-point math.
- Detects and soft-limits (instead of clips) the left and right channels independently when accumulations exceed the 16-bit sample range.
- Implements three runtime states: _halt_, _initialize_, and _play_ (previously called "Reset"). The mixer's audio channel is only activated during the _play_ state.
- Produces an output stream at a rate defined by the number of active voices, which is adjusted on the fly.
- Generates a 16-bit signed stereo stream (not 32-bit) fed into dosbox's mixer.
- Produces informative and actionable audio information during playback and after shutdown. For example:

    ``` text
    --- (during play) ---
    GUS: Activated 16 voices at 38588 Hz

    --- (after shutdown) ---
    GUS: Audio comprised of 8-bit samples from 13 voices
    GUS: Peak amplitude reached 55% of max
    GUS: If it should be louder, use: mixer gus 183
    ```

Structurally, the GUS source has been brought more in-line with the dosbox-staging coding style:
- Variable names and cases have been adjusted slightly.
- All `#defines` have been replaced with `constexpr`s.
- Globals and static functions have been replaced with structs, classes and calling member functions
- Smart containers and pointers are used for dynamically allocated objects (such as the `gus` device and `voices`).
- The voice wave and volume controls are now types of a common struct.
- The voice functions that manipulate the wave and volume controls have been collapsed into common functions, which removed some code duplication.
- Various warning and effective C++ cleanups.

## Scope

Similar to the DOSBox project, the above changes are meant for gaming; they are not meant to provide exhaustive demo-scene compatibility, hardware accuracy and quirks, or to emulate the GUS within Windows 3.1 or 95 (all of which involves significantly more code, complexity, performance, and other tradeoffs).  Those looking for this level of realism should use DOSBox-X.

Those who prioritize hardware complaince above other factors should continue to use DOSBox or DOSBox-X.

## Credits

The DOSBox Staging project would not have been able to even attempt these admittedly topical adjustments without the huge technical foundation provided by the DOSBox and DOSBox-X teams. Thank you.  

[[Top]]

---
# Audio comparisons

The following is a small comparison of what can be expected when using GUS emulation:

All tests were performed by only changing the dosbox executable. The same `dosbox.conf`, game files, and their configuration/settings were used without changes between runs.

| Category | Title | Audio Sequence | DOSBox-X | DOSBox-SVN | dosbox-staging |
| --- | --- | --- | --- | --- | --- |
| Demo | 2nd Reality | Scene 3 | [:speaker: flac](https://drive.google.com/file/d/1TpE0TS4ITsEHo5vkO9DUEyppi73hwgvb/view?usp=sharing) | [:speaker: flac](https://drive.google.com/file/d/19kyNnaTLG8DmixanqC91Q4j9fhC0K-wd/view?usp=sharing) | [:speaker: flac](https://drive.google.com/file/d/1wZ-cydHZlmYDXNMngrxijT5Md-namXb5/view?usp=sharing) |
| MOD | CapaMOD | When Heaven Falls | [:speaker: flac](https://drive.google.com/file/d/11LRvCA3Q3_Du-Zy7re6EC3T6m9gzGByR/view?usp=sharing) | [:speaker: flac](https://drive.google.com/file/d/1vcxvH4luH8V0QZYt3g9wv2S9jEcW6eTT/view?usp=sharing) | [:speaker: flac](https://drive.google.com/file/d/1leZZoZWfVD2GWldq-BhOH1OhPr2tNCr3/view?usp=sharing) | 
| Native | StarCon2 | Commander Scene | [:speaker: flac](https://drive.google.com/file/d/1ZZMnTJ7x7jsOQpQs7B3oGW98rW1n6PvG/view?usp=sharing) | [:speaker: flac](https://drive.google.com/file/d/1zf7m1O3Y0mGk-7v1JXE205w9HF1cFqSz/view?usp=sharing) | [:speaker: flac](https://drive.google.com/file/d/1H0u_I06uGKF-HdLKersi8beG8v6VR0e_/view?usp=sharing) |
| Native | StarCon2 | Melnorme Scene | [:speaker: flac](https://drive.google.com/file/d/1G9m526RLw52k32yTs-NDTxS3-uIOgU3T/view?usp=sharing) | [:speaker: flac](https://drive.google.com/file/d/131Ugr8kbkHifB2vpoO9bB89W4VcGlTZh/view?usp=sharing) | [:speaker: flac](https://drive.google.com/file/d/1Ilg9TntuVWCf4eBhbBY5dRXj5PgAPOHN/view?usp=sharing) |
| Native | StarCon2 | Pkunk Scene | [:speaker: flac](https://drive.google.com/file/d/1G2sZDH_wqflk6WNP3b2pSkXPzFjZ5qJ5/view?usp=sharing) | [:speaker: flac](https://drive.google.com/file/d/1aVfvgQos2MZ_rvyjZd1GoSue6G67xKRT/view?usp=sharing) | [:speaker: flac](https://drive.google.com/file/d/1b63S4vZihDpKJABhTqby8bR6PhCm-T4s/view?usp=sharing) |
| Native | OMF 2097 | Intro + Play | [:speaker: flac](https://drive.google.com/file/d/12_HjR7uCXTs8RHXbUUW3U56ApJ0I_fHU/view?usp=sharing) | [:speaker: flac](https://drive.google.com/file/d/1wTFEBn_rJhtKcFpFbztEBc8xnzEZDslu/view?usp=sharing) | [:speaker: flac](https://drive.google.com/file/d/1LOkCkQXYTb5E5fQLCFQOEfX74Nl8fYZ4/view?usp=sharing) |
| Native | Silverball | Intro + Play | [:speaker: flac](https://drive.google.com/file/d/1Y3xbusiQVtx5BPeCjDsUe0OLhOAU2hNZ/view?usp=sharing) | [:speaker: flac](https://drive.google.com/file/d/1h1Pu0gkntlUpJRRrWNdH93msG1aZb3Iw/view?usp=sharing) | [:speaker: flac](https://drive.google.com/file/d/1GUh6ZuQtWRkvvgm0LUI9ZC9hMZQqxNwn/view?usp=sharing) |
| Wavetable | RoTT | Intro + Play | [:speaker: flac](https://drive.google.com/file/d/1QXugAiNp6SfwVl0tPjA72niMAsqbwp-2/view?usp=sharing) | [:speaker: flac](https://drive.google.com/file/d/1L0AlUhOPQPkN96_-MhNHmUqK_Bg3f35x/view?usp=sharing) | [:speaker: flac](https://drive.google.com/file/d/18XndtvvyTJk0Nr8D16MbgYlTne-ppQRH/view?usp=sharing) |

## Visual comparison (Silverball)

DOSBox-X:

![Silverball-DOSBox-X]

DOSBox:

![Silverball-DOSBox]

DOSBox Staging:

![Silverball-DOSBox-Staging]

[[Top]]

---
[Top]: Gravis-UltraSound-enhancements

[Silverball-DOSBox-X]: https://user-images.githubusercontent.com/1557255/89118706-a182b900-d45c-11ea-97fa-e8ef1fecc35b.png
[Silverball-DOSBox]: https://user-images.githubusercontent.com/1557255/89118704-a0ea2280-d45c-11ea-9a28-a9592f72e2dd.png
[Silverball-DOSBox-Staging]: https://user-images.githubusercontent.com/1557255/89118703-a0ea2280-d45c-11ea-8e99-3bfe09d3e9a2.png