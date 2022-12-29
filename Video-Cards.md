<details>
  <summary>Table of index (click to expand)</summary>

- [Introduction](#introduction)
- [RealMagic/ReelMagic](#realmagicreelmagic)
  - [Benefits](#benefits)
  - [Types of Supported Game Audio](#types-of-supported-game-audio)
  - [Configuration](#configuration)
    - [GUS-Native Games](#gus-native-games)
    - [UltraMID Games](#ultramid-games)
      - [Procedure](#procedure)
  - [HMI setup detection issue](#hmi-setup-detection-issue)
- [3DFX](#3dfx)
  - [Configuration](#ps1-configuration)
  - [Supported Games](#ps1-supported-games)
- [CGA](#cga)
- [S3 Trio](#s3-trio)

</details>

---
# Introduction

DOSBox Staging supports a wide range of video cards that could be found in PCs of the era. The goal is to provide a compatible set of cards which should just work with a majority of DOS games and softwares. Yet some games do support cards allowing for specific processing like hardware-accelerated [MPEG] decoder or hardware-accelerated 3D rendering. 

New users should be covered with the default setting though (refer to [S3 Trio](#s3-trio) below). Enabling specific cards can be done on a game by game basis thanks to the layered approach of DOSBox Staging [config files].

[[Top]]

---
# RealMagic/ReelMagic

### References

* [#2077](https://github.com/dosbox-staging/dosbox-staging/pull/2077)
* https://github.com/dosbox-staging/dosbox-staging/issues/1112
* https://en.wikipedia.org/wiki/RealMagic
* https://www.vogons.org/viewtopic.php?p=775327#p775327

[[Top]]

---
# CGA

https://github.com/dosbox-staging/dosbox-staging/pull/1794

https://github.com/dosbox-staging/dosbox-staging/pull/1122

[[Top]]

---
# S3 Trio

DOSBox Staging default is set to `svga_s3` which emulates an [S3 Trio64]. Considered one of the most compatible SVGA card, supporting 256 colors at up to 1600x1200 and full (24- or 32-bit) color at up to 1024x768. It is nearly 100% backwards compatible with VGA, and thus backwards compatible with CGA and EGA (except 16-color composite mode). It is not backwards compatible with special Tandy, PCjr or Hercules Monochrome graphics modes.

![S3trio64_img]

[[Top]]

---
[config files]: #Config-file-examples
[MPEG]: https://en.wikipedia.org/wiki/MPEG
[S3 Trio64]: https://www.vgamuseum.info/index.php/component/k2/item/357-s3-trio64
[S3trio64_img]: https://user-images.githubusercontent.com/8100500/209938889-6304be34-3ce4-4e7c-ad71-004e3ded105b.jpg
[Top]: Video-Cards