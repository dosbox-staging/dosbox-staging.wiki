<details>
  <summary>Table of index (click to expand)</summary>

- [Introduction](#introduction)
- [Video Driver](#video-driver)
- [Sound](#sound)
  - [Standard Edition](#standard-edition)
  - [Multimedia Edition](#multimedia-edition)

</details>

---
# Introduction
## Windows 3.0
Windows 3.0 is part of a series of 16-bit operating environments produced by Microsoft for use on personal computers, released May 22, 1990.

It is a successor to Windows 2.x, and provides the following new or updated features:
- Revamped UI
- Supports up to 16MB RAM
- Supports virtual memory (swap)

A minor **Windows 3.0a** update was released in December 1990 which fixed some installer problems, and allows programs to call into real-mode when started in standard mode.

## Windows 3.0 Multimedia Edition
In October 1991, Microsoft made an **OEM only** release of **Windows 3.0a with Multimedia Extensions**, also known as Windows 3.0a Multimedia Edition. It was not available as a stand-alone release.

The Multimedia Edition, in addition to any OEM customisation features:
- Support for digital audio files
- Support for MIDI devices
- Support for screensavers
- Support for joysticks
- Support for audio CD-ROMs

Two OEM Multimedia Editions are known to exist:
- Creative Labs edition, shipped with a Multimedia upgrade kit
- Tandy edition, shipped with a Multimedia upgrade kit

Both Multimedia upgrade kits shipped with a **Sound Blaster Pro**, although in the Tandy edition it was re-branded as the **Tandy Sound Blaster Pro 16**.

Unlike a regular Windows 3.0 edition, these Multimedia editions came on CD-ROM and install by default into `C:\MWINDOWS`.

[[Top]]

---
# Video driver
The best supported video adaptor for Windows 3.0 is the **Tseng Labs ET4000**. For this set `machine=svga_et4000` in your dosbox config file. The latest Windows 3.0 compatible drivers, released Jan 15, 1992 are available [here](http://vogonsdrivers.com/getfile.php?fileid=292&menustate=0).

Alternatively you can use one of the following:
- **Tseng Labs ET3000** using `machine=svga_et3000` and the drivers dated [Jan 15, 1992](https://ftp.zx.net.nz/pub/archive/files.mpoli.fi/pub/hardware/DISPLAY/TSENG/ET3-W31.ZIP)
- **Paradise Systems PVGA1A** using `machine=svg_paradise` using the drivers dated [Dec 19, 1990](http://vogonsdrivers.com/getfile.php?fileid=243&menustate=0)

When selecting a colour depth, keep in mind that some 3rd party Windows software will not work, or work properly, at colour depths greater than 256 colours.

[[Top]]

---
# Sound

## Standard Edition
Windows 3.0 does not really support sound. It only supports the PC Speaker, and even then is limited to a simple "beep" sound.

Some early Windows games will directly access the PC Speaker, without a driver, to get more complex sounds.

In addition, it is possible to install early versions of [Sound Blaster software for Windows 3.0](http://mpolibbs.steptail.com/hardware/SOUND/CLABS/WIN30.ZIP), which provides its own proprietary sound API, to allow the included Jukebox and Mixer to access the hardware.

## Multimedia Edition
The known editions only work properly with a **Sound Blaster Pro**, so be sure to set-up your dosbox config with `sbtype=sbpro1`. There are no known drivers for other sound cards, and this edition is incompatible with Sound Blaster drivers for other Windows versions.

The Creative Labs edition during installation will ask for base IO port, IRQ and DMA for the Sound Blaster Pro. But the Tandy edition will only ask for the base IO port. The Tandy edition defaults to a rather uncommon IRQ 10 and DMA 3. As such you either need to set those in your dosbox config file as `irq=10` and `dma=3`, or alternatively, after finishing the installation edit `C:\MWINDOWS\SYSTEM.INI` to set the IRQ to 7 and DMA to 1. Failing to do so can cause Windows to crash when playing sounds.

Apart from the included software from Microsoft or the OEM there is little 3rd party software that supports this edition. Be sure to look on the game box for both support for Windows 3.0 and the "Multimedia Windows" or "Windows MPC" logo.

Some known titles:
- Early Sierra Online Windows editions such as:
  - [Mixed Up Mother Goose](https://www.mobygames.com/game/win3x/roberta-williams-mixed-up-mother-goose_)
  - [King’s Quest V](https://www.mobygames.com/game/win3x/kings-quest-v-absence-makes-the-heart-go-yonder)
  - [King's Quest VI](https://www.mobygames.com/game/win3x/kings-quest-vi-heir-today-gone-tomorrow)
  - [Space Quest IV](https://www.mobygames.com/game/win3x/space-quest-iv-roger-wilco-and-the-time-rippers)
  - [Laura Bow 2](https://www.mobygames.com/game/win3x/dagger-of-amon-ra)
  - [Freddy Pharkas](https://www.mobygames.com/game/win3x/freddy-pharkas-frontier-pharmacist)
  - [EcoQuest 1](https://www.mobygames.com/game/lost-secret-of-the-rainforest) (original CD-ROM edition)
- [Battle Chess Enhanced CD-ROM](https://www.mobygames.com/game/win3x/battle-chess-enhanced-cd-rom)

[[Top]]

---
# DOSBox config
Here is an example dosbox config for use with Windows 3.0. Save this as `dosbox.conf` in the root of the directory where you will install Windows 3.0.
```
[dosbox]
memsize=16
machine=svga_et4000

[sblaster]
sbtype=sbpro1
# For the Tandy Windows 3.0 Multimedia Edition,
# you may want to un-comment the following settings
# irq=10
# dma=3

[autoexec]
@ECHO OFF
MOUNT C .
C:
IF EXIST C:\MWINDOWS\WIN.COM GOTO MWINDOWS
IF EXIST C:\WINDOWS\WIN.COM GOTO WINDOWS
ECHO No Windows installation found
GOTO END

:MWINDOWS
echo Starting Windows 3.0a with Multimedia Extensions
SET PATH=%PATH%;C:\MWINDOWS;
SET TEMP=C:\MWINDOWS\TEMP
C:\MWINDOWS\WIN.COM
GOTO END

:WINDOWS
echo Starting Windows 3.0
SET PATH=%PATH%;C:\WINDOWS;
SET TEMP=C:\WINDOWS\TEMP
C:\WINDOWS\WIN.COM
GOTO END

:END
```

---

# Resources
- https://en.wikipedia.org/wiki/Windows_3.0
- https://betawiki.net/wiki/Windows_3.0
- https://betawiki.net/wiki/Windows_3.00a_Multimedia_Edition
- https://nerdlypleasures.blogspot.com/2016/12/windows-30-multimedia-edition-early.html

[[Top]]

[Top]: Windows-3.0