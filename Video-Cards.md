<details>
  <summary>Table of index (click to expand)</summary>

- [Introduction](#introduction)
- [CGA](#cga)
- [RealMagic/ReelMagic](#realmagicreelmagic)
  - [Configuration](#configuration)
  - [Supported games](#supported-games)
- [S3 Trio](#s3-trio)

</details>

---
# Introduction

DOSBox Staging supports a wide range of video cards that could be found in PCs of the era. The goal is to provide a compatible set of cards which should just work with a majority of DOS games and softwares. Yet some games do support cards allowing for specific processing like hardware-accelerated [MPEG] decoder or hardware-accelerated 3D rendering. 

New users should be covered with the default setting though (refer to [S3 Trio](#s3-trio) below). Keep in mind that enabling specific card(s) can be done on a game-by-game basis thanks to the layered approach of DOSBox Staging [config files].

That page will also cover other video cards as those could be tricky to properly setup or to reproduce rather accurately their colors.

[[Top]]

---
# CGA

## References

* https://github.com/dosbox-staging/dosbox-staging/pull/1794
* https://github.com/dosbox-staging/dosbox-staging/pull/1122

[[Top]]

---
# RealMagic/ReelMagic

RealMagic (or ReelMagic), from [Sigma Designs], was one of the first fully compliant [MPEG] playback boards on the market in the mid-1990s. RealMagic is a hardware-accelerated MPEG decoder that mixes its video stream into a computer video card's output through the video card's feature connector. It is also a [Sound Blaster]-compatible sound card. [[Wikipedia](https://en.wikipedia.org/wiki/RealMagic)]

**Note**: most ReelMagic MPEG file assets have been encoded in a non-standard way which prevents them from playing in a standard MPEG media player such as [VLC]. In order to get things properly working in DOSBox Staging, a few changes to the MPEG decoder have been introduced.

Thanks to the amazing work by **Jon Dennis** (@jrdennisoss) this card can now be simply enabled in DOSBox Staging. Feel free to have a look to [Jon Dennis' repository].

![RealMagic_ISA_MPEG_decoder_card]

<details>
  <summary>Thanks to @kcgen for sharing this video showing off the capabilities of the card. (click to see).</summary>

<p align="center">
  <a target="_blank" rel="noopener noreferrer" href="https://user-images.githubusercontent.com/1557255/201304952-7bfdcb94-db38-4ccb-a04e-7c70b384f673.mp4">
    <img src="https://user-images.githubusercontent.com/8100500/209943074-d4682102-da51-4261-b11b-904f7f2580cd.jpg" width="640">
  </a>
</p>

</details>

<details>
  <summary>Advertisement for the ReelMagic Lite (click to see).</summary>

![ReelMagic_Ad]

</details>

## Configuration

To enable the RealMagic card add the following section to your game's config file (or in the global config).

```ini
[reelmagic]
reelmagic = on
```

## Supported games

Thanks to [Vogons](https://www.vogons.org/viewtopic.php?p=775327#p775327) for providing such list.

| Game         | 'ReelMagic' special edition | `reelmagic_key` |    Comments   |
|     :---:    |            :---:            |      :---:      |     :---:     |
| 11th Hour, The | ? | ? | Requires testing |
| Brain Dead at 13 | ? | ? | Requires testing |
| Cowboy Casino | ? | ? | Requires testing |
| Conspiracy | ✔️ | `auto` | Known as KGB |
| Crime Patrol | ✔️ | `auto` |
| Crime Patrol 2: Drug Wars | ✔️ | `auto` | Known as Drug Wars |
| Dragon's Lair | ✔️ | `auto` |
| Dragon's Lair II | ? | ? | Requires testing |
| Dune | ? | ? | Requires testing |
| Entity | ✔️ | `auto` |
| Flash Traffic | ✔️ | `auto` |
| Gabriel Knight: Sins of the Fathers | ? | ? | Requires testing |
| Horde, The | ✔️ | `thehorde` |
| King's Quest VI | ? | ? | Requires testing |
| Lord of the Rings, Volume 1 | ✔️ | `auto` |
| Man Enough | ✔️ | `auto` |
| Police Quest 4 | ? | ? | Requires testing |
| Prince Interactive | ✔️ | `auto` |
| Psychotron, The | ✔️ | `auto` |
| Return to Cyber City | ? | ? | Requires testing |
| Return to Zork | ✔️ | `auto` |
| Silent Steel | ❌ | `auto` |
| Space Ace | ✔️ | `auto` |
| Space Pirates | ? | ? | Requires testing |
| Under a Killing Moon | ? | ? | Requires testing |
| Video Cube - Space | ? | ? | Requires testing |

## References

* [#2077](https://github.com/dosbox-staging/dosbox-staging/pull/2077)
* https://github.com/dosbox-staging/dosbox-staging/issues/1112
* https://en.wikipedia.org/wiki/RealMagic
* https://www.vogons.org/viewtopic.php?p=775327#p775327

[[Top]]

---
# S3 Trio

DOSBox Staging default is set to `svga_s3` which emulates an [S3 Trio64]. Considered one of the most compatible SVGA card, supporting 256 colors at up to 1600x1200 and full (24- or 32-bit) color at up to 1024x768. It is nearly 100% backwards compatible with VGA, and thus backwards compatible with CGA and EGA (except 16-color composite mode). It is not backwards compatible with special Tandy, PCjr or Hercules Monochrome graphics modes.

![S3trio64_img]

[[Top]]

---
[config files]: Config-file-examples
[Jon Dennis' repository]: https://github.com/jrdennisoss/dosboxrm
[MPEG]: https://en.wikipedia.org/wiki/MPEG
[RealMagic_ISA_MPEG_decoder_card]: https://user-images.githubusercontent.com/8100500/209941950-35321820-ec50-4fb0-994e-d054545a24a0.jpg
[ReelMagic_Ad]: https://user-images.githubusercontent.com/8100500/210218440-972e2dd2-c423-464a-9a6e-7d5a87df746b.jpg
[S3 Trio64]: https://www.vgamuseum.info/index.php/component/k2/item/357-s3-trio64
[S3trio64_img]: https://user-images.githubusercontent.com/8100500/209938889-6304be34-3ce4-4e7c-ad71-004e3ded105b.jpg
[Sigma Designs]: https://en.wikipedia.org/wiki/Sigma_Designs
[Sound Blaster]: Sound-Cards#sound-blaster-pro
[Top]: Video-Cards
[VLC]: https://www.videolan.org/vlc/index.html