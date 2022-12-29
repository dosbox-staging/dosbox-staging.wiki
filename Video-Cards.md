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

New users should be covered with the default setting though (refer to [S3 Trio](#s3-trio) below). Enabling specific cards can be done on a game by game basis thanks to the layered approach of DOSBox Staging [config files].

That page will also cover some other cards or graphic mode as those could be tricky to properly setup or to reproduce rather accurately their colors.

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

**Note**: most ReelMagic MPEG file assets have been encoded in a non-standard way which prevents them from playing in a standard MPEG media player such as [VLC]. In order to get things properly working in DOSBox, a few changes to the MPEG decoder have been introduced.

Thanks to the amazing work by **Jon Dennis** (@jrdennisoss) this card can now be simply enabled in DOSBox Staging. Feel free to have a look to [Jon Dennis' repository].

![RealMagic_ISA_MPEG_decoder_card]

Thanks to @kcgen for sharing the following video showing the capabilities of such card.

<p align="center">
  <a href="https://user-images.githubusercontent.com/1557255/201304952-7bfdcb94-db38-4ccb-a04e-7c70b384f673.mp4">
    <img src="https://user-images.githubusercontent.com/8100500/209943074-d4682102-da51-4261-b11b-904f7f2580cd.jpg" width="640">
  </a>
</p>

## Configuration

To enable the RealMagic card add the following section to your game's config file (or in the global config).

```ini
[reelmagic]
reelmagic = on
```

## Supported games

Thanks to [Vogons](https://www.vogons.org/viewtopic.php?p=775327#p775327) for providing such list.

1. Dragon's Lair
2. Space Ace
3. Return to Zork
4. The Horde
5. The Psychotron
6. Entity
7. Conspiracy
8. Flash Traffic
9. Silent Steel
10. Prince Interactive

11. 11th Hour
12. Brain Dead at 13
13. Cowboy Casino
14. Crime Patrol
15. Dragon's Lair II
16. Dune
17. Gabriel Knight: Sins of the Fathers
18. King's Quest VI
19. Lord of the Rings
20. Man Enough
21. Police Quest 4
22. Return to Cyber City
23. Space Pirates
24. Under a Killing Moon
25. Video Cube - Space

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
[S3 Trio64]: https://www.vgamuseum.info/index.php/component/k2/item/357-s3-trio64
[S3trio64_img]: https://user-images.githubusercontent.com/8100500/209938889-6304be34-3ce4-4e7c-ad71-004e3ded105b.jpg
[Sigma Designs]: https://en.wikipedia.org/wiki/Sigma_Designs
[Sound Blaster]: Sound-Cards#sound-blaster-pro
[Top]: Video-Cards
[VLC]: https://www.videolan.org/vlc/index.html