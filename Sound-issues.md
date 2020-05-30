# Note:
Over 99.5% of DOS games use 8-bit PCM audio making sbtype = sbpro2 perfectly suitable without loss in quality or risking this startup 'pop' side-effect. The **only games** that need `sbtype = sb16` or `gus` are [these games](Games-that-play-16-bit-audio)
 that play 16-bit audio.

# Symptom(s):
* Initialization using DMA transfer causes audible 'pop'.
* For 16-bit audio games, default volume is lower than 8-bit games.
* Missing the low-pass filter that exists in hardware. ([discussion](https://www.vogons.org/viewtopic.php?f=32&t=49802))

# Check:
* https://github.com/dosbox-staging/dosbox-staging/issues/407
