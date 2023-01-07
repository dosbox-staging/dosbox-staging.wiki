<details>
  <summary>Table of index (click to expand)</summary>

- [Introduction](#introduction)
- [IBM](#ibm)
  - [IBM MDA](#ibm-mda)
  - [IBM CGA](#ibm-cga)
  - [IBM PCjr](#ibm-pcjr)
  - [IBM EGA](#ibm-ega)
  - [IBM MCGA](#ibm-mcga)
  - [IBM VGA](#ibm-vga)
- [Paradise Systems](#paradise-systems)
  - [Paradise Systems configuration](#paradise-systems-configuration)
- [RealMagic/ReelMagic](#realmagicreelmagic)
  - [RealMagic/ReelMagic supported games](#realmagicreelmagic-supported-games)
  - [RealMagic/ReelMagic configuration](#realmagicreelmagic-configuration)
- [S3 Trio64](#s3-trio64)
- [Tandy 1000](#tandy-1000)
- [Tseng Labs](#tseng-labs)
  - [ET3000](#et3000)
  - [ET4000](#et4000)

</details>

---
# Introduction

Provided the versatility of the IBM PC thanks to its user-expandable nature, users could plug in just about any expansion cards. This allowed for easy customization. Many cards for serial or parallel ports, graphics or audio were available. Some cards were very popular (eg. [Sound Blaster 16], [S3 Trio64](#s3-trio64)). 

DOSBox Staging comes with default settings allowing most games and software of the era to run out-of-the box. Some very specific video-processing features like hardware-accelerated [MPEG] decoder are supported too.

**Note**: enabling specific card(s) can be done on a game-by-game basis thanks to the layered approach of DOSBox Staging [config files].

---
# Hercules Graphics Card
The Hercules Graphics Card was released in 1982 by Hercules Computer Technology.

It is a monochrome card that is backward compatible with MDA, with the addition of a single 720x350 graphics mode. This made it a very popular card for businesses, and due to its graphics support it is supported by many games. The vertical refresh of Hercules like MDA is only 50Hz, but with the phosphor glow of green and amber monochrome monitors this was not noticeable.

**NOTE**: Some software like CheckIt and QBasic may detect a Hercules adapter as MDA, unless a TSR like `MSHERC.COM` is loaded into memory.

### Hercules keyboard shortcuts
Keyboard shortcuts:

* CTRL-F11 cycles between monochrome palettes (white, paperwhite, green, amber)

### Hercules config settings
```ini
[dosbox]
#           machine: The type of machine DOSBox tries to emulate.
#                    Possible values: hercules, cga, cga_mono, tandy, pcjr, ega, vgaonly, svga_s3, svga_et3000, svga_et4000, svga_paradise, vesa_nolfb, vesa_oldvbe.
machine           = hercules

[render]
# monochrome_palette: Select default palette for monochrome display.
#                     Works only when emulating hercules or cga_mono.
#                     You can also cycle through available colours using F11.
#                     Possible values: white, paperwhite, green, amber.
monochrome_palette = white
```

## Hercules References
* https://en.wikipedia.org/wiki/Hercules_Graphics_Card
* https://dosdays.co.uk/topics/graphics.php#HGC
* [MobyGames: Games featuring Hercules support](https://www.mobygames.com/attribute/sheet/attributeId,4)

[[Top]]

---
# IBM
## IBM MDA
MDA stands for **Monochrome Display Adapter**, and it was introduced by IBM alongside the original IBM PC in 1981.

As the name implies it is monochrome. It was normally used in combination with a green or amber display. Moreover, it can only display text and characters from the built-in font in 80 columns and 25 lines with a font size of 7x11 (in a 9x14 'box'). The only extras that it has are underlined text, bright text and inverse. The vertical refresh of MDA is only 50Hz, but with the phosphor glow of green and amber monochrome monitors this was not noticeable.

The main selling feature of this adaptor, compared to CGA, was its clarity as it uses effectively a 720x350 resolution, which made it very popular for business software. For games, you’re going to be limited to text mode games, like text adventures.

This adapter is not emulated by DOSBox Staging. But MDA is supported by the Hercules Graphics Card emulation option.

### MDA References
* https://en.wikipedia.org/wiki/IBM_Monochrome_Display_Adapter
* https://dosdays.co.uk/topics/graphics.php#MDA
* https://www.seasip.info/VintagePC/mda.html
* [MobyGames: Games featuring 80x25 text mode support](https://www.mobygames.com/attribute/sheet/attributeId,9/)

## IBM CGA
CGA stands for Color Graphics Adapter, and like MDA was introduced by IBM alongside the original IBM PC in 1981.

As the name implies, it supports colour, and unlike MDA, it supports drawing to the screen which made it popular for games. Due to the higher price of the adapter and monitor, and the lower resolution, it was less popular for business use than MDA and later Hercules. Also note that CGA is not backward compatible with MDA. The vertical refresh of CGA is 60Hz, which matches up well with the majority of modern 60Hz LCDs.

### RGBI vs Composite mode
One of the features, at least of the IBM CGA adapters, is that they support two types of monitors. Either a digital RGBI monitor, or an analogue composite monitor (or NTSC TV) connected via RCA.

The composite connection suffers from a lower quality picture with colour bleeding. But it also allows for something called artefact colours, which is a way to have more colours. So where CGA with a RGBI monitor would be limited to just 4 colours in 320x200, with composite you can have 16. This composite mode was specifically supported by some games, such as those from Sierra.

When the DOSBox CGA emulation detects that a game is trying to use artefact colours, it will auto-enable the composite mode emulation. As such you cannot experience non-artefact 4-colour CGA mode with such games with `machine=cga`. The workaround is to use the keyboard shortcut to switch to RGBI output, or to a later model video card like EGA or VGA which is backwards compatible with CGA, as these later cards do not support the composite mode, you will get RGBI output instead. But you may have to find a way to force the game to use CGA, if it also supports EGA or VGA.

### CGA keyboard shortcuts
Keyboard shortcuts:
By default, the following keyboard shortcuts, specific to CGA are available:

* CTRL-F11 cycles between early and late model IBM CGA adapter emulation
* CTRL-F12 cycles between Auto, RGBI and Composite monitor output

When using `machine=cga_mono`, this shortcut is available:

* CTRL-F11 cycles between CGA monochrome palettes (white, paperwhite, green, amber)

### CGA config settings
There are two CGA modes provided by DOSBox, `cga` and `cga_mono`. As the name implies, the later will be in monochrome, and the monochrome colour can be set with the `monochrome_palette` option.

In addition, except for Hercules, all the other DOSBox Staging emulated video adapters are backwards compatible with CGA RGBI mode.
```ini
[dosbox]
#           machine: The type of machine DOSBox tries to emulate.
#                    Possible values: hercules, cga, cga_mono, tandy, pcjr, ega, vgaonly, svga_s3, svga_et3000, svga_et4000, svga_paradise, vesa_nolfb, vesa_oldvbe.
machine           = cga

[render]
# monochrome_palette: Select default palette for monochrome display.
#                     Works only when emulating hercules or cga_mono.
#                     You can also cycle through available colours using F11.
#                     Possible values: white, paperwhite, green, amber.
monochrome_palette = white
```
### CGA References
* https://en.wikipedia.org/wiki/Color_Graphics_Adapter
* https://www.reenigne.org/blog/comparison-of-cga-card-versions/
* https://nerdlypleasures.blogspot.com/2013/11/ibm-pc-color-composite-graphics.html
* https://dosdays.co.uk/topics/graphics.php#CGA
* https://www.seasip.info/VintagePC/cga.html
* [MobyGames: Games featuring CGA support](https://www.mobygames.com/attribute/sheet/attributeId,1)
* [MobyGames: Games featuring CGA (Tweaked) support](https://www.mobygames.com/attribute/sheet/attributeId,5)
* [MobyGames: Games featuring 40x25 text mode support](https://www.mobygames.com/attribute/sheet/attributeId,8/)

## IBM PCjr
The PCjr was introduced by IBM in March 1984, and discontinued due to poor sales just over a year later. It’s integrated video card is backwards compatible with CGA, but adds a few additional modes:
* 160x200 at 16 colours
* 320x200 at 16 colours
* 640x200 at 4 colours

The vertical refresh of the PCjr like CGA is 60Hz, which matches up well with the majority of modern 60Hz LCDs.

### PCjr keyboard shortcuts
The PCjr config has the same keyboard shortcuts as those of CGA:

* CTRL-F11 cycles between early and late model IBM CGA adapter emulation
* CTRL-F12 cycles between Auto, RGBI and Composite monitor output

### PCjr config settings
**NOTE**: Enabling PCjr mode, also enables PCjr sound emulation
```ini
[dosbox]
#           machine: The type of machine DOSBox tries to emulate.
#                    Possible values: hercules, cga, cga_mono, tandy, pcjr, ega, vgaonly, svga_s3, svga_et3000, svga_et4000, svga_paradise, vesa_nolfb, vesa_oldvbe.
machine           = pcjr
```
### PCjr References
* https://en.wikipedia.org/wiki/IBM_PCjr#Video
* https://dosdays.co.uk/topics/graphics.php#Tandy
* [MobyGames: Games featuring PCjr/Tandy graphics support](https://www.mobygames.com/attribute/sheet/attributeId,31/)

## IBM EGA
EGA stands for **Enhanced Graphics Adapter** and was introduced by IBM in 1984, as the official follow-on to CGA. It still only supports up to 16 colours on-screen, but out of a pallet of 64 colours and at a higher resolution.

The original IBM adapters came with just 64KiB video RAM, but could be upgraded to 128 or 192KiB. The EGA emulation provided by DOSBox is however fixed at 256 KiB.

EGA is backward compatible with CGA (RGBI only), but not with MDA.
It provides the follow additional video modes (with EGA monitor):
- 320x200 with 16 colours
- 640x200 with 16 colours
- 640x350 with 16 colours

The vertical refresh of EGA like CGA is 60Hz, which matches up well with the majority of modern 60Hz LCDs.

### EGA monitor type
DOSBox Staging emulates the EGA card with an EGA monitor.
But with a real IBM EGA card it is also possible to use an MDA or CGA monitor.

Although rare, some software depends on this, such as the [IBM Fantasy Land Demo](https://www.os2museum.com/wp/fantasyland-on-vga/), which expects a CGA monitor with 200-line text mode and 8x8 font, and will not work properly with a regular EGA monitor with 350-line text mode and 8x14 font.

### EGA config settings
```ini
[dosbox]
#           machine: The type of machine DOSBox tries to emulate.
#                    Possible values: hercules, cga, cga_mono, tandy, pcjr, ega, vgaonly, svga_s3, svga_et3000, svga_et4000, svga_paradise, vesa_nolfb, vesa_oldvbe.
machine           = ega
```
### EGA References
* https://en.wikipedia.org/wiki/Enhanced_Graphics_Adapter
* https://dosdays.co.uk/topics/graphics.php#EGA
* [MobyGames: Games featuring EGA support](https://www.mobygames.com/attribute/sheet/attributeId,3)
* [MobyGames: Games featuring EGA (Tweaked) support](https://www.mobygames.com/attribute/sheet/attributeId,6)

## IBM MCGA
MCGA stands for **Multi-Color Graphics Array** and was introduced by IBM on April 2, 1987 as integrated in the IBM PS/2 Model 30 and a bit later that year on the Model 25. It features 64 KiB video RAM, and cannot be changed. No stand-alone MCGA cards were ever produced.

MCGA supports all CGA display modes (RGBI only) plus 640×480 monochrome at a refresh rate of 60 Hz, and 320×200 with 256 colours (out of a palette of 262,144) at 70 Hz. It does not however provide backwards compatibility with EGA. In effect, MCGA can be thought of as either an enhanced CGA card, or a cost-reduced VGA card.

As the high-colour mode is near identical to the one offered by VGA, many games have a combined "MCGA/VGA" video option, and selecting MCGA with a VGA adapter normally also works.

One rare example of a game that offers an MCGA option, but does not work on VGA is [Thexder](https://www.mobygames.com/game/dos/thexder). This is not because the game could not have worked on VGA, but rather because it looks for specific machine settings that are only true on the above PS/2 Models.

DOSBox Staging does not provide true MCGA emulation. If MCGA is needed by the software, select VGA or one of the emulated SVGA adapters in DOSBox Staging.

### MCGA references
* https://en.wikipedia.org/wiki/Multi-Color_Graphics_Array
* https://dosdays.co.uk/topics/graphics.php#MCGA
* [PCGamingWiki: Workaround for Thexder MCGA on VGA](https://www.pcgamingwiki.com/wiki/Thexder)
* [MobyGames: Games featuring MCGA support](https://www.mobygames.com/attribute/sheet/attributeId,36/)

## IBM VGA
VGA stands for **Video Graphics Array** and was introduced by IBM in 1987. One of the stand-out features was that it could display up to 256 colours from a palette of 262,144.

It features 256 KiB of video RAM (fixed), and is backward compatible with CGA (RGBI only), EGA and MCGA.

### VGA config settings
DOSBox Staging does not have a true VGA emulation mode.
For normal use it is recommended to use the default `machine=svga_s3` which is backward compatible with VGA.

The provided `machine=vgaonly` option has some changes to improve VGA compatibility, but which make it slower for the common use-case.

* Disables non-VGA modes
* Default 80x25 text mode of 720x400 with a 9x16 font, instead of the 640x400 with 8x16 font for the svga_* options.
* Colour depth is [reduced](https://www.vogons.org/viewtopic.php?f=32&t=67379&p=761632)
* Support for changing display parameters by scanline, needed by some games. e.g.,
  * Lemmings
  * Oh No More Lemmings
  * Pinball Fantasies
* Support for video blanking tricks, needed by some games. e.g.,
  * Alien Carnage
  * Halloween Harry

```ini
[dosbox]
#           machine: The type of machine DOSBox tries to emulate.
#                    Possible values: hercules, cga, cga_mono, tandy, pcjr, ega, vgaonly, svga_s3, svga_et3000, svga_et4000, svga_paradise, vesa_nolfb, vesa_oldvbe.
machine           = vgaonly
```

### VGA References

* https://en.wikipedia.org/wiki/Video_Graphics_Array
* https://dosdays.co.uk/topics/graphics.php#VGA
* [MobyGames: Games featuring VGA support](https://www.mobygames.com/attribute/sheet/attributeId,2/)
* [MobyGames: Games featuring VGA (Tweaked) support](https://www.mobygames.com/attribute/sheet/attributeId,7/)

[[Top]]

---
# Paradise Systems

The Paradise Systems PVGA1A is a SuperVGA (SVGA) card introduced in 1988. It is backward compatible with CGA (RGBI only), EGA, MCGA and VGA.

The emulated adapter defaults to 512 KiB video memory, but using the `vmemsize=` option can also be set to 256 KiB or 1 MiB.

### Paradise Systems configuration

```ini
#            machine: The type of machine DOSBox tries to emulate.
#                     Possible values: hercules, cga, cga_mono, tandy, pcjr, ega, vgaonly, svga_s3, svga_et3000, svga_et4000, svga_paradise, vesa_nolfb, vesa_oldvbe.vesa_nolfb, vesa_oldvbe.
#           vmemsize: Video memory in MiB (1-8) or KiB (256 to 8192). 'auto' uses the default per video adapter.
#                     Possible values: auto, 1, 2, 4, 8, 256, 512, 1024, 2048, 4096, 8192.
machine  = svga_paradise
vmemsize = auto
```

[[Top]]

---
# RealMagic/ReelMagic

RealMagic (or ReelMagic), from [Sigma Designs], was one of the first fully compliant [MPEG] playback boards on the market in the mid-1990s. RealMagic is a hardware-accelerated MPEG decoder that mixes its video stream into a computer video card's output through the video card's feature connector. It is also a [Sound Blaster]-compatible sound card. [[Wikipedia](https://en.wikipedia.org/wiki/RealMagic)]

**Note**: most ReelMagic MPEG file assets have been encoded in a non-standard way which prevents them from playing in a standard MPEG media player such as [VLC]. In order to get things properly working in DOSBox Staging, a few changes to the MPEG decoder have been introduced.

Thanks to the amazing work by **Jon Dennis** (@jrdennisoss) this card can now be simply enabled in DOSBox Staging. Feel free to have a look to [Jon Dennis' repository].

![RealMagic_ISA_MPEG_decoder_card]

<details>
  <summary>Thanks to @kcgen for sharing this video showing off the capabilities of the card. (click to see).</summary>

  <a href="https://user-images.githubusercontent.com/1557255/201304952-7bfdcb94-db38-4ccb-a04e-7c70b384f673.mp4">
    <img src="https://user-images.githubusercontent.com/8100500/209943074-d4682102-da51-4261-b11b-904f7f2580cd.jpg" width="640">
  </a>

</details>

<details>
  <summary>Advertisement for the ReelMagic (click to see).</summary>

![ReelMagic_Ad]

</details>

<details>
  <summary>Advertisement for the ReelMagic **Lite** (click to see).</summary>

![ReelMagic_Lite_Ad]

</details>

### RealMagic/ReelMagic supported games

Thanks to [Vogons](https://www.vogons.org/viewtopic.php?p=775327#p775327) for providing such list.

| Game         | 'ReelMagic' special edition | `reelmagic_key` |    Comments   |
|     :---:    |            :---:            |      :---:      |     :---:     |
| 11th Hour, The | ? | ? | Requires testing |
| Brain Dead at 13 | ? | ? | Requires testing |
| Cowboy Casino | ? | ? | Requires testing |
| Conspiracy / KGB | ❌ | `auto` | Emulation not working yet. |
| Crime Patrol | ✔️ | `auto` |
| Crime Patrol 2: Drug Wars | ✔️ | `auto` | Known as Drug Wars |
| Dragon's Lair | ✔️ | `auto` |
| Dragon's Lair II | ? | ? | Requires testing |
| Dune | ? | ? | Requires testing |
| Entity | ✔️ | `auto` | Jon Denis:  "game does freeze when picking up scrolls on 386SX with ReelMagic Lite as well." |
| Flash Traffic | ✔️ | `auto` |
| Gabriel Knight: Sins of the Fathers | ? | ? | Requires testing |
| Horde, The | ✔️ | `thehorde` |
| J.R.R. Tolkien's The Lord of the Rings, Vol. I | ✔️ | `auto` |
| King's Quest VI | ? | ? | Requires testing |
| Man Enough | ✔️ | `auto` |
| Police Quest 4 | ? | ? | Requires testing |
| Prince Interactive | ✔️ | `auto` |
| Psychotron, The | ✔️ | `auto` |
| Return to Cyber City | ? | ? | Requires testing |
| Return to Zork | ✔️ | `auto` |
| Silent Steel | ? | ? | Requires testing |
| Space Ace | ✔️ | `auto` |
| Space Pirates | ? | ? | Requires testing |
| Under a Killing Moon | ? | ? | Requires testing |
| Video Cube - Space | ? | ? | Requires testing |

### RealMagic/ReelMagic configuration

To enable the RealMagic card add the following section to your game's config file (or in the global config).

```ini
[reelmagic]
reelmagic = on
```

### References

* [#2077](https://github.com/dosbox-staging/dosbox-staging/pull/2077)
* https://github.com/dosbox-staging/dosbox-staging/issues/1112
* https://en.wikipedia.org/wiki/RealMagic
* https://www.vogons.org/viewtopic.php?p=775327#p775327
* https://www.vogons.org/viewtopic.php?p=1057229#p1057229

[[Top]]

---
# S3 Trio64
SuperVGA (SVGA) card, introduced in 1994 by S3 Graphics.

Considered one of the most compatible SVGA cards, supporting 256 colors at up to 1600x1200 and full (24- or 32-bit) color at up to 1024x768. It is nearly 100% backwards compatible with VGA, and thus backwards compatible with CGA and EGA (except 16-color composite mode). It is not backwards compatible with special Tandy, PCjr or Hercules Monochrome graphics modes.

DOSBox Staging defaults to this adapter with 4 MiB video RAM, but also be configured with 512 KiB, 1 MiB, 2 MiB, or 8 MiB. Note that official S3 Trio64 drivers only support up to 4 MiB video RAM. The 8 MiB video RAM option is only useful for programs supporting the VBE mode.

![S3trio64_img]

## VESA BIOS Extensions
The emulated S3 Trio64 adapter supports VESA BIOS Extensions (VBE) 2.0 by default.

By setting `machine=vesa_oldvbe` instead, a S3 Trio64 with VBE 1.2 will be emulated. This is necessary for some older VESA VBE programs that are incompatible with VBE 2.0.

By setting `machine=vesa_nolfb` instead, a S3 Trio64 with VBE 2.0 will be emulated, but with a no-linear frame buffer hack. This can sometimes be faster than the regular `svga_s3` option. Only needed for a few games due to either a bug in DOSBox or in the linear-frame buffer mode of the game.

## S3 Trio64 configuration
```ini
[dosbox]
#            machine: The type of machine DOSBox tries to emulate.
#                     Possible values: hercules, cga, cga_mono, tandy, pcjr, ega, vgaonly, svga_s3, svga_et3000, svga_et4000, svga_paradise, vesa_nolfb, vesa_oldvbe.vesa_nolfb, vesa_oldvbe.
#           vmemsize: Video memory in MiB (1-8) or KiB (256 to 8192). 'auto' uses the default per video adapter.
#                     Possible values: auto, 1, 2, 4, 8, 256, 512, 1024, 2048, 4096, 8192.
#         vesa_modes: Controls the selection of VESA 1.2 and 2.0 modes offered:
#                       compatible   A tailored selection that maximizes game compatibility.
#                                    This is recommended along with 4 or 8 MB of video memory.
#                       halfline     Supports the low-resolution halfline VESA 2.0 mode used by
#                                    Extreme Assault. Use only if needed, as it's not S3 compatible.
#                       all          Offers all modes for a given video memory size, however
#                                    some games may not use them properly (flickering) or may need
#                                    more system memory (mem = ) to use them.
#                     Possible values: compatible, all, halfline.
machine            = svga_s3
vmemsize           = auto
vesa_modes         = compatible
```
## S3 Trio64 references
* https://en.wikipedia.org/wiki/S3_Trio
* https://en.wikipedia.org/wiki/VESA_BIOS_Extensions

[[Top]]

---
# Tandy 1000
Tandy graphics, sometimes abbreviated to TGA, was introduced with the Tandy 1000 in 1984, which began as a clone of the IBM PCjr.

It has all the CGA and PCjr video modes, but some differences exist, such as how the video memory is mapped, which can cause incompatibilities. Later Tandy 1000 models added a video mode, called "Tandy Video II" or ETGA for 640x200 at 16 colours.

Tandy computers with Tandy Graphics were available on the market for much longer than the IBM PCjr, resulting in many games that supported it. Tandy computers were also made available with faster 286 and 386SX processors, while the original IBM PCjr was only ever available with a 4.77MHz 8088.

The vertical refresh of the Tandy 1000 like CGA is 60Hz, which matches up well with the majority of modern 60Hz LCDs.

Tandy (and PCjr) graphics in games often looks identical to EGA. In fact it seems that game developers typically used the same graphics assets for both.

### Tandy keyboard shortcuts
The Tandy config has the same keyboard shortcuts as those of CGA:

* CTRL-F11 cycles between early and late model IBM CGA adapter emulation
* CTRL-F12 cycles between Auto, RGBI and Composite monitor output

### Tandy config settings
**NOTE**: Enabling Tandy mode, also enables Tandy sound emulation.
```ini
[dosbox]
#           machine: The type of machine DOSBox tries to emulate.
#                    Possible values: hercules, cga, cga_mono, tandy, pcjr, ega, vgaonly, svga_s3, svga_et3000, svga_et4000, svga_paradise, vesa_nolfb, vesa_oldvbe.
machine           = tandy
```
## Tandy references
* https://en.wikipedia.org/wiki/Tandy_Graphics_Adapter
* https://www.dosdays.co.uk/computers/Tandy%201000/tandy1000.php
* https://dosdays.co.uk/topics/graphics.php#Tandy
* [MobyGames: Games featuring PCjr/Tandy graphics support](https://www.mobygames.com/attribute/sheet/attributeId,31/)

[[Top]]

---
# Tseng Labs
## ET3000
The Tseng Labs ET3000 is an early SuperVGA (SVGA) card introduced in 1987.
The emulated adapter features 512 KiB video memory, and cannot be changed.

### ET3000 video modes
In addition to standard CGA (RGBI mode only), EGA, MCGA and VGA this card supports the following display modes with the right applications and drivers:

- 640x480 with 256 colours
- 800x600 with 16 colours
- 1024x768 with 16 colours

### ET3000 config settings
```ini
[dosbox]
#           machine: The type of machine DOSBox tries to emulate.
#                    Possible values: hercules, cga, cga_mono, tandy, pcjr, ega, vgaonly, svga_s3, svga_et3000, svga_et4000, svga_paradise, vesa_nolfb, vesa_oldvbe.
machine           = svga_et3000
```
### ET3000 references
* https://www.dosdays.co.uk/topics/Manufacturers/tseng_labs.php#ET3000

## ET4000
The Tseng Labs ET4000 is a SuperVGA (SVGA) card introduced in 1989 and became fairly popular. The emulated ET4000 adapter defaults to 1 MiB video memory, but can optionally be reduced to 256 KiB or 512 KiB. Its SVGA modes are supported by various games.

### ET4000 video modes
In addition to standard CGA (RGBI mode only), EGA, MCGA and VGA this card supports various additional modes, such as those listed below.

Supported video modes also depends on the application and the amount of video RAM.

|           | 256 KiB     | 512 KiB     | 1024 KiB                |
|-----------|-------------|-------------|-------------------------|
| 320x480   | 256 colours |             |                         |
| 640x200   |             | 256 colours |                         |
| 640x350   | 16 colours  |             |                         |
| 640x480   | 16 colours  | 256 colours | 32K, 64K, 16.7M colours |
| 800x600   | 16 colours  | 256 colours | 32K, 64K colours        |
| 1024x768  |             | 16 colours  | 256 colours             |
| 1280x1024 |             |             | 16 colours              |

### ET4000 config settings
```ini
#            machine: The type of machine DOSBox tries to emulate.
#                     Possible values: hercules, cga, cga_mono, tandy, pcjr, ega, vgaonly, svga_s3, svga_et3000, svga_et4000, svga_paradise, vesa_nolfb, vesa_oldvbe.vesa_nolfb, vesa_oldvbe.
#           vmemsize: Video memory in MiB (1-8) or KiB (256 to 8192). 'auto' uses the default per video adapter.
#                     Possible values: auto, 1, 2, 4, 8, 256, 512, 1024, 2048, 4096, 8192.
machine            = svga_et4000
vmemsize           = auto
```

### ET4000 references
* https://en.wikipedia.org/wiki/Tseng_Labs_ET4000
* https://archive.org/embed/tseng-labs-et4000-vga-manual
* https://www.dosdays.co.uk/topics/Manufacturers/tseng_labs.php#ET4000
* https://www.computer.org/publications/tech-news/chasing-pixels/1990-tseng-et4000

[[Top]]

---
[config files]: Config-file-examples
[Jon Dennis' repository]: https://github.com/jrdennisoss/dosboxrm
[MPEG]: https://en.wikipedia.org/wiki/MPEG
[RealMagic_ISA_MPEG_decoder_card]: https://user-images.githubusercontent.com/8100500/209941950-35321820-ec50-4fb0-994e-d054545a24a0.jpg
[ReelMagic_Ad]: https://user-images.githubusercontent.com/8100500/210815797-35de31da-8498-428e-8844-8cecb8e62aeb.png
[ReelMagic_Lite_Ad]: https://user-images.githubusercontent.com/8100500/210218440-972e2dd2-c423-464a-9a6e-7d5a87df746b.jpg
[S3 Trio64]: https://www.vgamuseum.info/index.php/component/k2/item/357-s3-trio64
[S3trio64_img]: https://user-images.githubusercontent.com/8100500/209938889-6304be34-3ce4-4e7c-ad71-004e3ded105b.jpg
[Sigma Designs]: https://en.wikipedia.org/wiki/Sigma_Designs
[Sound Blaster]: Sound-Cards#sound-blaster-pro
[Sound Blaster 16]: Sound-Cards#sound-blaster-16
[Top]: Video-Cards
[VLC]: https://www.videolan.org/vlc/index.html