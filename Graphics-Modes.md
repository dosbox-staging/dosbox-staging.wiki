<details>
  <summary>Table of index (click to expand)</summary>

- [Introduction](#introduction)
- IBM
  - [IBM MDA](#ibm-mda)
  - [IBM CGA](#ibm-cga)
  - [IBM PCjr](#ibm-pcjr)
  - [IBM EGA](#ibm-ega)
  - [IBM MCGA](#ibm-mcga)
  - [IBM VGA](#ibm-vga)

</details>

---
# Introduction

DOSBox Staging supports a wide range of video cards and video modes that could be found in PCs of the era. The goal is to provide a set of cards which should just work with a majority of DOS games and softwares. 

New users are covered thanks to the default settings (refer to [S3 Trio]). That page covers various machines and graphics modes associated as those can be tricky to setup or to accurately emulate. This should help on determining best settings for the early DOS games and softwares.

**Note**: enabling a specific mode can be done on a game-by-game basis thanks to the layered approach of DOSBox Staging [config files].

[[Top]]

---
# IBM

## IBM MDA

MDA stands for **Monochrome Display Adapter**, and it was introduced by IBM alongside the original IBM PC in 1981.

As the name implies it is monochrome. It was normally used in combination with a green or amber display. Moreover, it can only display text and characters from the built-in font in 80 columns and 25 lines with a font size of 7x11 (in a 9x14 'box'). The only extras that it has are underlined text, bright text and inverse. The vertical refresh of MDA is only 50Hz, but with the phosphor glow of green and amber monochrome monitors this was not noticeable.

The main selling feature of this adaptor, compared to CGA, was its clarity as it uses effectively a 720x350 resolution, which made it very popular for business software. For games, you’re going to be limited to text mode games, like text adventures.

This adapter is _not_ emulated by DOSBox Staging. But MDA is supported by the Hercules Graphics Card emulation option.

### References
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

By default, the following keyboard shortcuts, specific to CGA are available:

* CTRL-F11 cycles between early and late model IBM CGA adapter emulation
* CTRL-F12 cycles between Auto, RGBI and Composite monitor output

When using `machine=cga_mono`, this shortcut is available:

* CTRL-F11 cycles between CGA monochrome palettes (white, paperwhite, green, amber)

### CGA configuration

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

### References

* https://en.wikipedia.org/wiki/Color_Graphics_Adapter
* https://www.reenigne.org/blog/comparison-of-cga-card-versions/
* https://nerdlypleasures.blogspot.com/2013/11/ibm-pc-color-composite-graphics.html
* https://dosdays.co.uk/topics/graphics.php#CGA
* https://www.seasip.info/VintagePC/cga.html
* [MobyGames: Games featuring CGA support](https://www.mobygames.com/attribute/sheet/attributeId,1)
* [MobyGames: Games featuring CGA (Tweaked) support](https://www.mobygames.com/attribute/sheet/attributeId,5)
* [MobyGames: Games featuring 40x25 text mode support](https://www.mobygames.com/attribute/sheet/attributeId,8/)
* https://github.com/dosbox-staging/dosbox-staging/pull/1794
* https://github.com/dosbox-staging/dosbox-staging/pull/1122
* https://devtidbits.com/2008/03/16/dosbox-graphic-and-machine-emulation-cga-vga-tandy-pcjr-hercules/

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

### PCjr configuration

**Note**: Enabling PCjr mode, also enables PCjr sound emulation

```ini
[dosbox]
#           machine: The type of machine DOSBox tries to emulate.
#                    Possible values: hercules, cga, cga_mono, tandy, pcjr, ega, vgaonly, svga_s3, svga_et3000, svga_et4000, svga_paradise, vesa_nolfb, vesa_oldvbe.
machine           = pcjr
```

### References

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

DOSBox Staging emulates the EGA card with an EGA monitor. But with a real IBM EGA card it is also possible to use an MDA or CGA monitor.

Although rare, some software depends on this, such as the [IBM Fantasy Land Demo](https://www.os2museum.com/wp/fantasyland-on-vga/), which expects a CGA monitor with 200-line text mode and 8x8 font, and will not work properly with a regular EGA monitor with 350-line text mode and 8x14 font.

### EGA configuration

```ini
[dosbox]
#           machine: The type of machine DOSBox tries to emulate.
#                    Possible values: hercules, cga, cga_mono, tandy, pcjr, ega, vgaonly, svga_s3, svga_et3000, svga_et4000, svga_paradise, vesa_nolfb, vesa_oldvbe.
machine           = ega
```

### References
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

### references

* https://en.wikipedia.org/wiki/Multi-Color_Graphics_Array
* https://dosdays.co.uk/topics/graphics.php#MCGA
* [PCGamingWiki: Workaround for Thexder MCGA on VGA](https://www.pcgamingwiki.com/wiki/Thexder)
* [MobyGames: Games featuring MCGA support](https://www.mobygames.com/attribute/sheet/attributeId,36/)

## IBM VGA

VGA stands for **Video Graphics Array** and was introduced by IBM in 1987. One of the stand-out features was that it could display up to 256 colours from a palette of 262,144.

It features 256 KiB of video RAM (fixed), and is backward compatible with CGA (RGBI only), EGA and MCGA.

### VGA configuration

DOSBox Staging does not have a true VGA emulation mode. For normal use it is recommended to use the default `machine=svga_s3` which is backward compatible with VGA.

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

### References

* https://en.wikipedia.org/wiki/Video_Graphics_Array
* https://dosdays.co.uk/topics/graphics.php#VGA
* [MobyGames: Games featuring VGA support](https://www.mobygames.com/attribute/sheet/attributeId,2/)
* [MobyGames: Games featuring VGA (Tweaked) support](https://www.mobygames.com/attribute/sheet/attributeId,7/)

[[Top]]

---
[config files]: Config-file-examples
[S3 Trio]: Video-Cards#s3-trio64
[Top]: Graphics-Modes