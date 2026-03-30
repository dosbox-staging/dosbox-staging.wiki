> [!WARNING]
> **Parts of this page may be outdated.** The Y: drive (added in version 0.79) provides bundled third-party utilities by default, making this guide largely unnecessary. Please verify against the [official documentation](https://dosbox-staging.github.io/docs/documentation/).

<details>
  <summary>Table of contents (click to expand)</summary>

- [Introduction](#introduction)
- [`U:` drive](#u-drive)
  - [`DOSKEY`](#doskey)
- How to get utilities?
  - [Manually](#manually)
  - [FreeDOS Installer My Package List Editor Software (FDIMPLES)](#freedos-installer-my-package-list-editor-software-fdimples)
- [Selection of utilities](#selection-of-utilities)

</details>

---
# Introduction
DOSBox Staging does include some basic utilities allowing you to install and run a wide range of progams. For instance, the [`DIR`] command will allow you to list files and directories, [`IMGMOUNT`] will mount CD/floppy images, etc. Those utilities are referred to as _internal programs_. You can find more details about such programs in the [documentation].

For many reasons it can be interesting to add _extra_ utilities. For instance to extend DOSBox Staging functionalities or simply because a [game](Games-issues#flashback) or application won't properly run without a specific command (eg. `XCOPY.EXE`).

> [!NOTE]
> Starting with **DOSBox Staging 0.79** a new drive `Y:` is available, _automounted_ by default. It plays the same role as the `U:` drive described in that documentation. The files stored on `Y:` can be found under the `resources` directory. Depending on your setup it may be easier to
add files to that drive instead. Make sure to read about the [`PATH` command].


[[Top]]

---
# `U:` drive
To keep your DOS environment as clean as possible, it can be handy to store/install _extra_ utilities at the same distinct location to have a DOS drive pointing directly at them. Hence the `U:` drive naming. You will be able to use that drive to install drivers (eg. [Gravis UltraSound]) but also for storing [DOS/32A] files.

> [!NOTE]
> The `U:` drive is a _recommendation_ for new users. You're free to organize your files and applications the way you want.

<p>
<img src="https://user-images.githubusercontent.com/8100500/134159612-80ee5e7e-1d67-4f48-9d70-df94723fa6b8.png" align="right">

Let's assume you followed the [Getting Started] tutorial. You should have a `UTILS` directory where you will copy over the various utilities executables. If required install the drivers to that same location but create sub-directories to keep things tidy. 

To the right an image to illustrate our example. Here drivers for the [Gravis UltraSound] and [UniVBE] have been installed and the [DOS/32A] files have been copied over. The _extra_ utilities `EDIT.EXE` and `XCOPY.EXE` have been added too.

From there you will have to tell DOSBox Staging to mount the `UTILS` directory as `U:` drive. You can mount it all the time by adding it to your [global config file].
<br clear="right">
</p>

Mount the `U:` drive the same way you would with any other drive:

```ini
[autoexec]
mount u ~/.config/dosbox/utils
set PATH=u:\;%PATH%
```
From now on _any_ executables/drivers stored in the `U:` drive will be available to DOSBox Staging. 

> [!TIP]
> Read the [FAQ] to know more about the [`PATH` command].

## `DOSKEY`
Let's take a final example with the `DOSKEY` utility. You can run your favourite command-line helper with DOSBox Staging this way:

1. Download @Wengier's enhanced [DOSKEY].
2. Place it in the _extra_ utilities directory (`UTILS`).
3. Add a few lines to your [global config file]'s `[autoexec]` section to mount that directory as the `U:` drive and to add it to your `PATH`.

```ini
[autoexec]
@echo off
mount u ~/.config/dosbox/utils
set PATH=u:\;%PATH%
LH doskey
```

Now, whenever you run DOSBox Staging, `DOSKEY` will be loaded in high-memory:

<p align="center">
  <img src="https://user-images.githubusercontent.com/1557255/130299314-f1f89689-dd69-4652-8278-512ed29041ac.png">
</p>

[[Top]]

---
# How to get utilities?

## Manually
One of the quickest and easiest way to add more utilities to your DOS environment is by browsing the [ibiblio.org FreeDOS repository]. Most users will find everything they need from the _**FreeDOS Base**_ section at the top of the page. Click on the name of the utility you're interested with then on the _Download_ link. Extract the binary for instance to your [`U:` drive].

_**This is the perfect way for users to cherry-pick exactly what they need.**_

## FreeDOS Installer My Package List Editor Software (FDIMPLES)
For users needing more command-line tools and utilities, download the [FreeDOS **BonusCD**] which comes with the _FDIMPLES_ package manager. As of writing this is _not_ a recommended solution for new users given this package manager has to be properly configured and fine-tuned to get a seamless experience.

Excellent [step-by-step instructions] are provided by **Jim Hall**, the author of FreeDOS.

<p align="center">
  <img src="https://user-images.githubusercontent.com/1557255/133805687-528d9827-dd0f-42f8-988a-40be5011d370.png">
</p>

[[Top]]

---
# Selection of utilities
In addition to the [ibiblio.org FreeDOS repository] users may find the below utilities useful. Definitely not an exhaustive list hence feel free to contribute. 

Click on the utility's name to get to the download page.

| Name | Screenshot | Comments |
| :--- |    :---:   |   :---   |
| [LS] | ![ls_screenshot] | Listing Service [LS] version 8.0a by artSHLEE; Sang-hyun. Update by artSHLEE & YongHyun in Korea Univ. Electrical Engineering. `D /?` for help. |
| [MaxDIR] | ![MaxDIR_screenshot] | DOS color directory program. |
| [wcd] | ![wcd_screenshot] | `wcd` is a program to quickly change directory. |

[[Top]]

---

[DIR`]: DOS-commands#dir
[documentation]: https://github.com/dosbox-staging/dosbox-staging/blob/main/README
[DOS/32A]: DOS-32A-How-To
[DOSKEY]: http://paulhoule.com/doskey/
[FAQ]: Frequently-Asked-Questions
[FreeDOS **BonusCD**]: https://www.freedos.org/download/
[Getting Started]: Getting-started
[global config file]: Config-file-examples#global-config-file
[Gravis UltraSound]: Sound-Cards#gravis-ultrasound
[ibiblio.org FreeDOS repository]: https://www.ibiblio.org/pub/micro/pc-stuff/freedos/files/repositories/latest/pkg-html/
[`IMGMOUNT`]: DOS-commands#IMGMOUNT
[ls_screenshot]: https://user-images.githubusercontent.com/8100500/136785370-94ef7443-e5fd-4ac4-a49a-4d29061fec20.png
[LS]: https://www.mrdictionary.net/dos/
[mirror]: https://github.com/dosbox-staging/dosbox-staging/files/9798254/LS.zip
[MaxDIR]: https://www.c-shore.com/maxdir/
[MaxDIR_screenshot]: https://user-images.githubusercontent.com/8100500/136785345-7ef9a43a-4fb0-4d8a-81ed-1321a46fb048.jpg
[`PATH` command]: Frequently-Asked-Questions#path-command
[step-by-step instructions]: http://wiki.freedos.org/install/
[Top]: Add-Utilities
[`U:` drive]: #u-drive
[UniVBE]: UniVBE
[WCD]: https://waterlan.home.xs4all.nl/
[wcd_screenshot]: https://user-images.githubusercontent.com/8100500/136801121-4027f765-aa38-48ac-98de-0e9137ed37dd.jpg