- [Introduction](#introduction)
- [`U:` drive](#u-drive)
- [How to get utilities?](#how-to-get-utilities)
  - [Manually](#manually)
  - [FreeDOS Installer My Package List Editor Software (FDIMPLES)](#freedos-installer-my-package-list-editor-software-fdimples)

---
# Introduction
DOSBox Staging does include some basic utilities allowing you to install and run a wide range of progams. For instance, the [`DIR`](https://github.com/dosbox-staging/dosbox-staging/wiki/DOS-commands#dir) command will allow you to list files and directories, [`IMGMOUNT`](https://github.com/dosbox-staging/dosbox-staging/wiki/DOS-commands#IMGMOUNT) will mount CD/floppy images, etc. Those utilities are referred to as _internal programs_ and they are all detailed in the [documentation](https://github.com/dosbox-staging/dosbox-staging/blob/master/README).

For many reasons it can be interesting to add _extra_ utilities. For instance to extend DOSBox Staging capabilities or simply because a game or application won't properly run without a specific command (eg. `XCOPY.EXE`).

[[Top](Add-Utilities)]

---
# `U:` drive
To keep your DOS environment as clean as possible, it can be handy to store/install the _extra_ utilities at the same distinct location in order to have a DOS drive pointing directly at them. Hence the `U:` drive naming. You will be able to use that drive to install drivers like the ones for [Gravis Ultrasound](https://github.com/dosbox-staging/dosbox-staging/wiki/Gravis-Ultrasound-(GUS)#procedure) but also for storing [DOS/32A](https://github.com/dosbox-staging/dosbox-staging/wiki/DOS-32A-How-To) files.

**Note**: this `U:` drive is a _recommendation_. You're free to organize your files and applications the way you want. It's just to provide guidance to new users.

Let's assume you followed the example detailed on [that page](https://github.com/dosbox-staging/dosbox-staging/wiki/Get-Started). You should have now created the `UTILS` directory where you will copy over the various utilities executables. If required install the utilities or drivers to that same location but create one sub-directory to keep things tidy. Below an image to better illustrate our example. Here drivers for [Gravis Ultrasound](https://github.com/dosbox-staging/dosbox-staging/wiki/Gravis-Ultrasound-(GUS)#procedure) and [UniVBE](https://github.com/dosbox-staging/dosbox-staging/wiki/UniVBE) have been installed as well as the [DOS/32A](https://github.com/dosbox-staging/dosbox-staging/wiki/DOS-32A-How-To) files. The extra utilities `EDIT.EXE` and `XCOPY.EXE` have been added too.

![2021-09-21 130139](https://user-images.githubusercontent.com/8100500/134159612-80ee5e7e-1d67-4f48-9d70-df94723fa6b8.png)

From there you will have to tell DOSBox Staging to mount the `UTILS` directory each time you need it or you can also decide to mount it all the time by adding it to your [global config file](https://github.com/dosbox-staging/dosbox-staging/wiki/Config-file-examples#global-config-file). In both scenario you have to mount it the same way you would for any other drive:

```ini
[autoexec]
mount u ~/.config/dosbox/utils
set PATH=%PATH%;u:\
```

From now on any executables/drivers stored in that `U:` drive will be available to DOSBox Staging. Let's take a final example with the `DOSKEY` utility. You can run your favourite command-line helper with DOSBox Staging this way:

1. Download @Wengier's enhanced [DOSKEY](http://paulhoule.com/doskey/).
2. Place it in the _extra_ utilities directory (`UTILS`).
3. Add a few lines to your [global config file](https://github.com/dosbox-staging/dosbox-staging/wiki/Config-file-examples#global-config-file)'s `[autoexec]` section to mount that directory as the `U:` drive and to add it to your `PATH`.

```ini
[autoexec]
@echo off
mount u ~/.config/dosbox/utils
set PATH=%PATH%;u:\
LH doskey
```

Now, whenever you run DOSBox Staging, `DOSKEY` will be loaded in high-memory:

![](https://user-images.githubusercontent.com/1557255/130299314-f1f89689-dd69-4652-8278-512ed29041ac.png)

[[Top](Add-Utilities)]

---
# How to get utilities?

## Manually
One of the quickest and easiest way to add more utilities to your DOS environment is by searching [ibiblio.org](https://www.ibiblio.org/pub/micro/pc-stuff/freedos/files/distributions/1.2/repos/pkg-html/index.html). Most users will find everything they need from the [FreeDOS Base](https://www.ibiblio.org/pub/micro/pc-stuff/freedos/files/distributions/1.2/repos/pkg-html/group-base.html) section. Click on the name of the utility then on the _Download_ link and extract the binary for instance to your [`U:` drive](#u-drive). If you are also looking for a DOS version of the `less` command that works in Dosbox Staging, go [here](http://adoxa.altervista.org/less/index.html) and add a working `CWSDPMI.EXE` alongside it ([CWSDPMI Download Page](https://sandmann.dotster.com/cwsdpmi/)).

This is the perfect way for users to cherry-pick exactly what they need.

## FreeDOS Installer My Package List Editor Software (FDIMPLES)
For users needing more command-line tools and utilities, we recommend downloading the [FreeDOS **BonusCD**](https://www.freedos.org/download/), mounting it, and running the `fdimples.exe` package manager.

Excellent step-by-step instructions are provided by Jim Hall, the author of FreeDOS on [that page](http://www.freedos.org/books/get-started/june10-using-fdimples.html).

![fdimples](https://user-images.githubusercontent.com/1557255/133805687-528d9827-dd0f-42f8-988a-40be5011d370.png)

![fdimples-sound](https://user-images.githubusercontent.com/1557255/133805691-8bae09ef-be0b-4e49-8923-edaaaaf4dfb1.png)


[[Top](Add-Utilities)]

---