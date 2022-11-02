<details>
  <summary>Table of index (click to expand)</summary>

- [Disclaimer](#disclaimer)

- [Introduction](#introduction)

- [Getting Started](#getting-started)

</details>

---
# Disclaimer

**Running Windows 9x and any other unsupported systems on DOSBox Staging may cause file corruption inside your .img file. This is for advanced users only. Always backup your data.**

---
# Introduction

Since commit [e53bff7](//github.com/dosbox-staging/dosbox-staging/commit/e53bff7b52ea9a1f19b97f553167a6a0ad54d6e5) by [**@Wengier**](https://github.com/dosbox-staging/dosbox-staging/commits?author=Wengier), Dosbox Staging started testing FAT32 support. Due to this, 2gb .img files containing FAT32 HDDs with Windows 9x installed were able to be booted on DOSBox Staging. However, unbeknownst to the team at the time of adding the FAT32 branch, DOSBox Staging was able to run Windows 9x without any code specifically written for it. This wiki page contains some of the information compiled by the efforts and help of [**@kcgen**](https://github.com/dosbox-staging/dosbox-staging/commits?author=kcgen), [**@rderooy**](https://github.com/dosbox-staging/dosbox-staging/commits?author=rderooy), [**@FeralChild64**](https://github.com/dosbox-staging/dosbox-staging/commits?author=FeralChild64), [**@Wengier**](https://github.com/dosbox-staging/dosbox-staging/commits?author=Wengier), and the tester [**@ThomasEricB**](https://github.com/dosbox-staging/dosbox-staging/commits?author=ThomasEricB).

---
# Getting Started

Before you boot Windows 9x in DOSBox Staging for the first time, here are some of the tools you might need:

- [DOSBox-X](https://github.com/joncampbell123/dosbox-x) — Either if you want to install Windows yourself or [with a pre-made setup from internet archive (like this one)](https://archive.org/details/windows-98_202207), you will need DOSBox-X to setup your display settings. You will also need to disable your startup programs, either in the startup folder or inside the program itself. To change your display settings on Windows 98, go to the Start Menu > Settings > Control Panel > Display > Settings. Then is recommended for you to set your resolution at `640 by 480 pixels` and `True Color (32 bit)`. Like this:
<img src="https://user-images.githubusercontent.com/9662095/199598219-9d39a303-cda6-4e3d-8e88-2f7ad73e3e9b.png" height="300">

- [OSFMount for Windows](https://www.osforensics.com/tools/mount-disk-images.html) or similar — If for whatever reason need to add or remove files that are inside your .img file containing Windows 9x. To edit your .img on OSFMount, click `Mount new` or press Alt+N. Then on Step 1 select `Mount as RAM Drive`, Step 2 select `Mount entire image as virtual disk` and on Step 4 **unselect** `Read-only drive` and then select `Mount as removable media`. Like this:
<img src="https://user-images.githubusercontent.com/9662095/199603090-8a875b13-986c-41f2-92a1-933856eb8597.png" height="300">
