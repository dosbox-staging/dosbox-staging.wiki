# Introduction

Gravis UltraSound (GUS) emulation within dosbox has been very well programmed to replicate playback behavior of the original hardware, often matching algorithms documented in component processor specifications. The DOSBox-X project has expanded on this by including timed DMA transfers, mixing capabilities, and recording - all of which are necessary for improved emulation under Windows 3.1 and 95. 

All of that goodness aside, there are still concerns with GUS emulation:
- Low output volume versus Sound Blaster - https://github.com/dosbox-staging/dosbox-staging/issues/425
- Not implementing constant power panning as described in Gravis' SDK (Instead using the hardware-accurate log-based algorithm described in AMD's component chip specification) - https://github.com/dosbox-staging/dosbox-staging/issues/424
- Stereo separation and volume issues, as well as no output at all in some cases (Quake) - https://github.com/dosbox-staging/dosbox-staging/issues/278

# Development

The dosbox-staging project has attempted to address these issues under a feature branch: `feature/gus-improvements-1`, implementing the following relatively minor adjustments:

- Provides large DMA transfers of up to 64KB/each, similar that of the ISA bus.
- Uses PCM samples as-is without bit-shifting them upward in volume.
- Handles the samples' fractional "inter-wave" portion using floating-point math.
- Performs volume dampening using floating point values (ranging from 1.0 down to 0.0).
- Performs -3 dB constant power panning per the Gravis SDK.
- Accumulates the set of active voices using floating-point math.
- Detects and soft-limits (instead of clipping) the left and right channels independently when accumulations exceed the 16-bit sample range.
- Generates the output samples dynamically as a function of the number of active voices.
- Generates a 16-bit signed stereo stream (not 32-bit) to dosbox's mixer.
- Add a couple actionable log output line, for example:

    ``` text
    GUS: Activated 16 voices at 38588 Hz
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
- The voice functions that manipulate the wave and volume controls have been collapsed into the same functions (removing some code duplication).
- Various warning and effective C++ cleanups.

# Credits

The dosbox-staging project would not have been able to even attempt these admittedly topical adjustment without the huge technical foundation provided by the DOSBox and DOSBox-X teams.  Thank you!

# Listening Tests


