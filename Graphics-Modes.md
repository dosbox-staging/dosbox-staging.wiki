<details>
  <summary>Table of index (click to expand)</summary>

- [Introduction](#introduction)
- [Hercules Graphics Card](#hercules-graphics-card)
- [IBM MDA](#ibm-mda)
- [IBM CGA](#ibm-cga)
- [IBM EGA](#ibm-ega)
- [IBM MCGA](#ibm-mcga)
- [IBM VGA](#ibm-vga)

</details>

---
# Introduction

DOSBox Staging supports a wide range of video cards and video modes that could be found in PCs of the era. The goal is to provide a set of cards which should just work with a majority of DOS games and softwares. 

New users are covered thanks to the default settings (refer to [S3 Trio]). The page covers cards with associated famous PC graphics modes specifically. Those can be tricky to setup in order to get an accurate picture. This should help on determining best settings for early DOS games and softwares. DOSBox Staging also provides a range of settings to tweak the image however you like.

**Note**: enabling a specific mode can be done on a game-by-game basis thanks to the layered approach of DOSBox Staging [config files].

[[Top]]

---
# Hercules Graphics Card

The Hercules Graphics Card was released in 1982 by Hercules Computer Technology. It is a monochrome card that is backward compatible with MDA with the addition of a single 720x350 graphics mode. This made it a very popular card for businesses, and due to its graphics support it is supported by many games. The vertical refresh of Hercules like MDA is only 50Hz, but with the phosphor glow of green and amber monochrome monitors this was not noticeable.

**Note**: Some software like CheckIt and QBasic may detect a Hercules adapter as MDA, unless a TSR like `MSHERC.COM` is loaded into memory.

![Hercules_HGC]
| Simulated Hercules image | Maniac Mansion 'Hercules' |
|-----------|-------------|
| ![Hercules_image] | ![Hercules_maniac]  |

## Hercules keyboard shortcuts

* CTRL-F11 cycles between monochrome palettes (white, paperwhite, green, amber)

## Hercules configuration

```ini
[dosbox]
machine = hercules

[render]
# monochrome_palette: Select default palette for monochrome display.
#                     Works only when emulating hercules or cga_mono.
#                     Possible values: white, paperwhite, green, amber.
monochrome_palette = white
```

## References

* https://en.wikipedia.org/wiki/Hercules_Graphics_Card
* https://dosdays.co.uk/topics/graphics.php#HGC
* [MobyGames: Games featuring Hercules support](https://www.mobygames.com/attribute/sheet/attributeId,4)

[[Top]]

---
# IBM MDA

MDA stands for **Monochrome Display Adapter**, and it was introduced by IBM alongside the original IBM PC in 1981.

As the name implies it is monochrome. It was normally used in combination with a green or amber display. Moreover, it can only display text and characters from the built-in font in 80 columns and 25 lines with a font size of `7x11` (in a `9x14` 'box'). The only extras that it has are underlined text, bright text and inverse. The vertical refresh of MDA is only 50Hz, but with the phosphor glow of green and amber monochrome monitors this was not noticeable.

The main selling feature of this adaptor, compared to CGA, was its clarity as it uses effectively a `720x350` resolution, which made it very popular for business software. For games, you’re going to be limited to text mode games, like text adventures.

This adapter is _not_ emulated by DOSBox Staging. But MDA is supported by the [Hercules Graphics Card] emulation option.

![MDA_IBM_PC_Original]
| Image rendered in MDA | Display on a 5150 monitor |
|-----------|-------------|
| ![MDA_Image_rendered_in_text_mode] | ![MDA_ibm_5150_text]  |

## References
* https://en.wikipedia.org/wiki/IBM_Monochrome_Display_Adapter
* https://dosdays.co.uk/topics/graphics.php#MDA
* https://www.seasip.info/VintagePC/mda.html
* [MobyGames: Games featuring 80x25 text mode support](https://www.mobygames.com/attribute/sheet/attributeId,9/)

[[Top]]

---
# IBM CGA

CGA stands for **Color Graphics Adapter**, and like MDA was introduced by IBM alongside the original IBM PC in 1981.

As the name implies, it supports colour, and unlike MDA, it supports drawing to the screen which made it popular for games. Due to the higher price of the adapter and monitor, and the lower resolution, it was less popular for business use than MDA and later Hercules. Also note that CGA is not backward compatible with MDA. The vertical refresh of CGA is 60Hz, which matches up well with the majority of modern 60Hz LCDs.

## RGBI vs Composite mode

One of the features, at least of the IBM CGA adapters, is that they support two types of monitors. Either a digital RGBI monitor, or an analogue composite monitor (or NTSC TV) connected via RCA.

The composite connection suffers from a lower quality picture with colour bleeding. But it also allows for something called artefact colours, which is a way to have more colours. So where CGA with a RGBI monitor would be limited to just 4 colours in 320x200, with composite you can have 16. This composite mode was specifically supported by some games, such as those from Sierra.

When the DOSBox CGA emulation detects that a game is trying to use artefact colours, it will auto-enable the composite mode emulation. As such you cannot experience non-artefact 4-colour CGA mode with such games with `machine = cga`. The workaround is to use the keyboard shortcut to switch to RGBI output, or to a later model video card like EGA or VGA which is backwards compatible with CGA, as these later cards do not support the composite mode, you will get RGBI output instead. But you may have to find a way to force the game to use CGA, if it also supports EGA or VGA.

![CGA_card]
| CGA palette 0 | CGA palette 1 |
|-----------|-------------|
| ![Cga_p0] | ![Cga_p1]   |

## CGA keyboard shortcuts

By default, the following keyboard shortcuts, specific to CGA are available:

* CTRL-F11 cycles between early and late model IBM CGA adapter emulation
* CTRL-F12 cycles between Auto, RGBI and Composite monitor output

When using `machine = cga_mono`, this shortcut is available:

* CTRL-F11 cycles between CGA monochrome palettes (white, paperwhite, green, amber)

## CGA configuration

There are two CGA modes provided by DOSBox, `cga` and `cga_mono`. As the name implies, the later will be in monochrome, and the monochrome colour can be set with the `monochrome_palette` option.

In addition, except for Hercules, all the other DOSBox Staging emulated video adapters are backwards compatible with CGA RGBI mode.

```ini
[dosbox]
machine = cga

[render]
# monochrome_palette: Select default palette for monochrome display.
#                     Works only when emulating hercules or cga_mono.
#                     Possible values: white, paperwhite, green, amber.
monochrome_palette = white
```

## References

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

[[Top]]

---
# IBM EGA

EGA stands for **Enhanced Graphics Adapter** and was introduced by IBM in 1984, as the official follow-on to CGA. It still only supports up to 16 colours on-screen, but out of a pallet of 64 colours and at a higher resolution.

The original IBM adapters came with just 64KiB video RAM, but could be upgraded to 128 or 192KiB. The EGA emulation provided by DOSBox is however fixed at 256 KiB.

**EGA is backward compatible with CGA (RGBI only)**, but _not with MDA_. It provides the follow additional video modes (with EGA monitor):

- 320x200 with 16 colours
- 640x200 with 16 colours
- 640x350 with 16 colours

The vertical refresh of EGA like CGA is 60Hz, which matches up well with the majority of modern 60Hz LCDs.

## EGA monitor type

DOSBox Staging emulates the EGA card with an EGA monitor. But with a real IBM EGA card it is also possible to use an MDA or CGA monitor.

Although rare, some software depends on this, such as the [IBM Fantasy Land Demo], which expects a CGA monitor with 200-line text mode and 8x8 font, and will not work properly with a regular EGA monitor with 350-line text mode and 8x14 font.

![EGA_card]
| EGA with CGA palette | EGA with EGA palette |
|-----------|-------------|
| ![EGA_CGA_palette] | ![EGA_EGA_palette]  |

## EGA configuration

```ini
[dosbox]
machine = ega
```

## References
* https://en.wikipedia.org/wiki/Enhanced_Graphics_Adapter
* https://dosdays.co.uk/topics/graphics.php#EGA
* [MobyGames: Games featuring EGA support](https://www.mobygames.com/attribute/sheet/attributeId,3)
* [MobyGames: Games featuring EGA (Tweaked) support](https://www.mobygames.com/attribute/sheet/attributeId,6)

[[Top]]

---
# IBM MCGA

MCGA stands for **Multi-Color Graphics Array** and was introduced by IBM on April 2, 1987 as integrated in the IBM PS/2 Model 30 and a bit later that year on the Model 25. It features 64 KiB video RAM, and cannot be changed. No stand-alone MCGA cards were ever produced.

MCGA supports all CGA display modes (RGBI only) plus 640×480 monochrome at a refresh rate of 60 Hz, and 320×200 with 256 colours (out of a palette of 262,144) at 70 Hz. It does not however provide backwards compatibility with EGA. In effect, MCGA can be thought of as either an enhanced CGA card, or a cost-reduced VGA card.

As the high-colour mode is near identical to the one offered by VGA, many games have a combined "MCGA/VGA" video option, and selecting MCGA with a VGA adapter normally also works.

One rare example of a game that offers an MCGA option, but does not work on VGA is [Thexder]. This is not because the game could not have worked on VGA, but rather because it looks for specific machine settings that are only true on the above PS/2 Models.

DOSBox Staging does not provide true MCGA emulation. If MCGA is needed by the software, select VGA or one of the emulated SVGA adapters in DOSBox Staging.

## references

* https://en.wikipedia.org/wiki/Multi-Color_Graphics_Array
* https://dosdays.co.uk/topics/graphics.php#MCGA
* [PCGamingWiki: Workaround for Thexder MCGA on VGA](https://www.pcgamingwiki.com/wiki/Thexder)
* [MobyGames: Games featuring MCGA support](https://www.mobygames.com/attribute/sheet/attributeId,36/)

[[Top]]

---
## IBM VGA

VGA stands for **Video Graphics Array** and was introduced by IBM in 1987. One of the stand-out features was that it could display up to 256 colours from a palette of 262,144. It features 256 KiB of video RAM (fixed), and is backward compatible with CGA (RGBI only), EGA and MCGA.

DOSBox Staging does not have a true VGA emulation mode. _For normal use it is recommended_ to use the default `machine = svga_s3` which is backward compatible with VGA.

The provided `machine = vgaonly` option has some changes to improve VGA compatibility, but which makes it slower for the common use-case.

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

## VGA configuration

```ini
[dosbox]
machine = vgaonly
```

## References

* https://en.wikipedia.org/wiki/Video_Graphics_Array
* https://dosdays.co.uk/topics/graphics.php#VGA
* [MobyGames: Games featuring VGA support](https://www.mobygames.com/attribute/sheet/attributeId,2/)
* [MobyGames: Games featuring VGA (Tweaked) support](https://www.mobygames.com/attribute/sheet/attributeId,7/)

[[Top]]

---
[CGA_card]: https://user-images.githubusercontent.com/8100500/211146935-98215d28-0d6d-48e1-8bff-a1f898f72b22.jpg
[Cga_p0]: https://user-images.githubusercontent.com/8100500/211146936-e5d25a57-2a14-430d-bbcf-20111f0e1c6b.png
[Cga_p1]: https://user-images.githubusercontent.com/8100500/211146937-3279d0df-622e-447f-9023-f1e2950b12b5.png
[config files]: Config-file-examples
[EGA_card]: https://user-images.githubusercontent.com/8100500/211147577-0530b6c7-b779-4b5a-996d-81a7677325df.jpg
[EGA_CGA_palette]: https://user-images.githubusercontent.com/8100500/211147579-03756c81-33e3-4e6a-9fdb-7e859e4fb2d8.png
[EGA_EGA_palette]: https://user-images.githubusercontent.com/8100500/211147582-692eb34c-d8d1-4c48-8b55-e9db27cdb9ba.png
[Hercules Graphics Card]: #hercules-graphics-card
[Hercules_HGC]: https://user-images.githubusercontent.com/8100500/211145402-278378f5-b372-4dc5-ba82-91dc4fdf52b8.png
[Hercules_image]: https://user-images.githubusercontent.com/8100500/211148529-2689ca3e-9eaa-407d-8e95-ab098f65f6b8.png
[Hercules_maniac]: https://user-images.githubusercontent.com/8100500/211148535-10448d07-916d-48ba-af0e-b993f4f354e0.png
[MDA_IBM_PC_Original]: https://user-images.githubusercontent.com/8100500/211146776-06ea0c08-91c2-44ff-87a2-4fb15cfc5ec1.jpg
[MDA_Image_rendered_in_text_mode]: https://user-images.githubusercontent.com/8100500/211146784-0782e247-4f7b-4f00-8d0c-12bb06d35c9c.png
[MDA_ibm_5150_text]: https://user-images.githubusercontent.com/8100500/211147392-6cb6d957-2888-43d0-9921-de0e32d139f5.jpg
[IBM Fantasy Land Demo]: https://www.os2museum.com/wp/fantasyland-on-vga/
[S3 Trio]: Video-Cards#s3-trio64
[Thexder]: https://www.mobygames.com/game/dos/thexder
[Top]: Graphics-Modes