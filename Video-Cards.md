<details>
  <summary>Table of index (click to expand)</summary>

- [Introduction](#introduction)
- [Hercules Graphics Card](#hercules-graphics-card)
- [IBM PCjr](#ibm-pcjr)
- [Paradise Systems](#paradise-systems)
- [RealMagic/ReelMagic](#realmagicreelmagic)
  - [RealMagic/ReelMagic supported games](#realmagicreelmagic-supported-games)
- [S3 Trio64](#s3-trio64)
- [Tandy](#tandy)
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

The Hercules Graphics Card was released in 1982 by Hercules Computer Technology. It is a monochrome card that is backward compatible with [MDA] with the addition of a single 720x350 graphics mode. This made it a very popular card for businesses, and due to its graphics support it is supported by many games. The vertical refresh of Hercules like MDA is only 50Hz, but with the phosphor glow of green and amber monochrome monitors this was not noticeable.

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
# IBM PCjr

The PCjr was introduced by IBM in March 1984, and discontinued due to poor sales just over a year later. It’s integrated video card is backwards compatible with CGA, but adds a few additional modes:

* 160x200 at 16 colours
* 320x200 at 16 colours
* 640x200 at 4 colours

The vertical refresh of the PCjr like [CGA] is 60Hz, which matches up well with the majority of modern 60Hz LCDs.

## PCjr keyboard shortcuts

The PCjr config has the same keyboard shortcuts as those of CGA:

* CTRL-F11 cycles between early and late model IBM CGA adapter emulation
* CTRL-F12 cycles between Auto, RGBI and Composite monitor output

## PCjr configuration

**Note**: Enabling PCjr mode, also enables PCjr sound emulation

```ini
[dosbox]
machine = pcjr
```

## References

* https://en.wikipedia.org/wiki/IBM_PCjr#Video
* https://dosdays.co.uk/topics/graphics.php#Tandy
* [MobyGames: Games featuring PCjr/Tandy graphics support](https://www.mobygames.com/attribute/sheet/attributeId,31/)

[[Top]]

---
# Paradise Systems

The Paradise Systems PVGA1A is a SuperVGA (SVGA) card introduced in 1988. It is backward compatible with [CGA] (RGBI only), [EGA], [MCGA] and [VGA]. The emulated adapter defaults to 512 KiB video memory, but using the `vmemsize =` option can also be set to 256 KiB or 1 MiB.

![paradise_pvga1a]

### Paradise Systems configuration

```ini
[dosbox]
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

## RealMagic/ReelMagic supported games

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

## RealMagic/ReelMagic configuration

To enable the RealMagic card add the following section to your game's config file (or in the global config).

```ini
[reelmagic]
reelmagic = on
```

## References

* [#2077](https://github.com/dosbox-staging/dosbox-staging/pull/2077)
* https://github.com/dosbox-staging/dosbox-staging/issues/1112
* https://en.wikipedia.org/wiki/RealMagic
* https://www.vogons.org/viewtopic.php?p=775327#p775327
* https://www.vogons.org/viewtopic.php?p=1057229#p1057229

[[Top]]

---
# S3 Trio64

SuperVGA (SVGA) card, introduced in 1994 by S3 Graphics. Considered one of the most compatible SVGA cards, supporting 256 colors at up to 1600x1200 and full (24- or 32-bit) color at up to 1024x768. It is nearly 100% backwards compatible with [VGA], and thus backwards compatible with [CGA] and [EGA] (except 16-color composite mode). It is not backwards compatible with special [Tandy], [PCjr] or [Hercules Monochrome] graphics modes.

DOSBox Staging defaults to this adapter with 4 MiB video RAM, but also be configured with 512 KiB, 1 MiB, 2 MiB, or 8 MiB. Note that official S3 Trio64 drivers only support up to 4 MiB video RAM. The 8 MiB video RAM option is only useful for programs supporting the VBE mode.

![S3trio64_img]

## VESA BIOS Extensions

The emulated S3 Trio64 adapter supports VESA BIOS Extensions (VBE) 2.0 by default.

By setting `machine = vesa_oldvbe` instead, a S3 Trio64 with VBE 1.2 will be emulated. This is necessary for some older VESA VBE programs that are incompatible with VBE 2.0.

By setting `machine = vesa_nolfb` instead, a S3 Trio64 with VBE 2.0 will be emulated, but with a no-linear frame buffer hack. This can sometimes be faster than the regular `svga_s3` option. Only needed for a few games due to either a bug in DOSBox or in the linear-frame buffer mode of the game.

## S3 Trio64 configuration

```ini
[dosbox]
# vesa_modes: Controls the selection of VESA 1.2 and 2.0 modes offered:
#             compatible   A tailored selection that maximizes game compatibility.
#                          This is recommended along with 4 or 8 MB of video memory.
#             halfline     Supports the low-resolution halfline VESA 2.0 mode used by
#                          Extreme Assault. Use only if needed, as it's not S3 compatible.
#             all          Offers all modes for a given video memory size, however
#                          some games may not use them properly (flickering) or may need
#                          more system memory (mem = ) to use them.
#             Possible values: compatible, all, halfline.
machine    = svga_s3
vmemsize   = auto
vesa_modes = compatible
```

## References

* https://en.wikipedia.org/wiki/S3_Trio
* https://en.wikipedia.org/wiki/VESA_BIOS_Extensions

[[Top]]

---
# Tandy

Tandy graphics, sometimes abbreviated to **TGA**, was introduced with the Tandy 1000 in 1984, which began as a clone of the IBM [PCjr]. It has all the CGA and PCjr video modes, but some differences exist, such as how the video memory is mapped, which can cause incompatibilities. Later Tandy 1000 models added a video mode, called "Tandy Video II" or ETGA for 640x200 at 16 colours.

Tandy computers with Tandy Graphics were available on the market for much longer than the IBM PCjr, resulting in many games that supported it. Tandy computers were also made available with faster 286 and 386SX processors, while the original IBM PCjr was only ever available with a 4.77MHz 8088.

The vertical refresh of the Tandy 1000 like [CGA] is 60Hz, which matches up well with the majority of modern 60Hz LCDs.

Tandy (and PCjr) graphics in games often looks identical to [EGA]. In fact it seems that game developers typically used the same graphics assets for both.

## Tandy keyboard shortcuts

The Tandy config has the same keyboard shortcuts as those of CGA:

* CTRL-F11 cycles between early and late model IBM CGA adapter emulation
* CTRL-F12 cycles between Auto, RGBI and Composite monitor output

## Tandy configuration

**Note**: Enabling Tandy mode, also enables Tandy sound emulation.

```ini
[dosbox]
machine = tandy
```

## References

* https://en.wikipedia.org/wiki/Tandy_Graphics_Adapter
* https://www.dosdays.co.uk/computers/Tandy%201000/tandy1000.php
* https://dosdays.co.uk/topics/graphics.php#Tandy
* [MobyGames: Games featuring PCjr/Tandy graphics support](https://www.mobygames.com/attribute/sheet/attributeId,31/)

[[Top]]

---
# Tseng Labs

## ET3000

The Tseng Labs ET3000 is an early SuperVGA (SVGA) card introduced in 1987. The emulated adapter features 512 KiB video memory, and cannot be changed.

### ET3000 video modes

In addition to standard [CGA] (RGBI mode only), [EGA], [MCGA] and [VGA] this card supports the following display modes with the right applications and drivers:

- 640x480 with 256 colours
- 800x600 with 16 colours
- 1024x768 with 16 colours

![tseng_labs_et3000ax]

### ET3000 configuration

```ini
[dosbox]
machine = svga_et3000
```

### References

* https://www.dosdays.co.uk/topics/Manufacturers/tseng_labs.php#ET3000

## ET4000

The Tseng Labs ET4000 is a SuperVGA (SVGA) card introduced in 1989 and became fairly popular. The emulated ET4000 adapter defaults to 1 MiB video memory, but can optionally be reduced to 256 KiB or 512 KiB. Its SVGA modes are supported by various games.

### ET4000 video modes

In addition to standard [CGA] (RGBI mode only), [EGA], [MCGA] and [VGA] this card supports various additional modes, such as those listed below.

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

![tseng_et4000]

### ET4000 configuration

```ini
[dosbox]
machine  = svga_et4000
vmemsize = auto
```

### References

* https://en.wikipedia.org/wiki/Tseng_Labs_ET4000
* https://archive.org/embed/tseng-labs-et4000-vga-manual
* https://www.dosdays.co.uk/topics/Manufacturers/tseng_labs.php#ET4000
* https://www.computer.org/publications/tech-news/chasing-pixels/1990-tseng-et4000

[[Top]]

---
[config files]: Config-file-examples
[Hercules_HGC]: https://user-images.githubusercontent.com/8100500/211145402-278378f5-b372-4dc5-ba82-91dc4fdf52b8.png
[Hercules Monochrome]: #hercules-graphics-card
[Hercules_image]: https://user-images.githubusercontent.com/8100500/211148529-2689ca3e-9eaa-407d-8e95-ab098f65f6b8.png
[Hercules_maniac]: https://user-images.githubusercontent.com/8100500/211148535-10448d07-916d-48ba-af0e-b993f4f354e0.png
[MDA]: Graphics-Modes#ibm-mda
[CGA]: Graphics-Modes#ibm-cga
[EGA]: Graphics-Modes#ibm-ega
[MCGA]: Graphics-Modes#ibm-mcga
[VGA]: Graphics-Modes#ibm-vga
[Jon Dennis' repository]: https://github.com/jrdennisoss/dosboxrm
[MPEG]: https://en.wikipedia.org/wiki/MPEG
[paradise_pvga1a]: https://user-images.githubusercontent.com/8100500/211145937-704c2832-7109-43cf-8bc9-58f034725147.jpg
[PCjr]: #ibm-pcjr
[RealMagic_ISA_MPEG_decoder_card]: https://user-images.githubusercontent.com/8100500/209941950-35321820-ec50-4fb0-994e-d054545a24a0.jpg
[ReelMagic_Ad]: https://user-images.githubusercontent.com/8100500/210815797-35de31da-8498-428e-8844-8cecb8e62aeb.png
[ReelMagic_Lite_Ad]: https://user-images.githubusercontent.com/8100500/210218440-972e2dd2-c423-464a-9a6e-7d5a87df746b.jpg
[S3 Trio64]: https://www.vgamuseum.info/index.php/component/k2/item/357-s3-trio64
[S3trio64_img]: https://user-images.githubusercontent.com/8100500/209938889-6304be34-3ce4-4e7c-ad71-004e3ded105b.jpg
[Sigma Designs]: https://en.wikipedia.org/wiki/Sigma_Designs
[Sound Blaster]: Sound-Cards#sound-blaster-pro
[Sound Blaster 16]: Sound-Cards#sound-blaster-16
[Tandy]: #tandy
[Top]: Video-Cards
[tseng_labs_et3000ax]: https://user-images.githubusercontent.com/8100500/211145964-1651ac5a-c846-4713-bdd7-a43e73e578c9.jpg
[tseng_et4000]: https://user-images.githubusercontent.com/8100500/211145987-cd8012f9-c404-4921-a93b-4dcdc77ec1ac.png
[VLC]: https://www.videolan.org/vlc/index.html