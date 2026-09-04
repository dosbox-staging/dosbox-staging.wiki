<details>
  <summary>Table of index (click to expand)</summary>

- [Introduction](#introduction)
- [Which version should I use?](#which-version-should-i-use)
- [DOSBox-Staging Config](#dosbox-staging-config)
- [Installation](#installation)
- [Video](#video)
- [Mouse](#mouse)
- [Printing](#printing)
- [Known Issues](#known-issues)
- [Resources](#resources)

</details>

---
# Introduction

This guide was last verified with DOSBox-Staging version 0.83. Configuration options and behavior may change in future releases.

This guide explains how to install and run Microsoft Windows 3.0 with DOSBox Staging.

> NOTE: Running **Windows 3.0** in DOSBox-Staging, generally has little practical use outside of historical interest and compatibility testing. Most early 16-bit Windows applications will generally be easier to use with [Windows 3.1x](Windows-3.1x).

## Quick start

If you just want to get Windows 3.0 running, follow these steps:

1. Identify which Windows 3.0 edition you intend to use, using the table below.
2. Create a DOSBox Staging config file using the recommended configuration.
3. For a floppy-based edition, extract the contents of all installation disks into a single `C:\INSTALL` directory.
4. Run `SETUP` from the installation directory.
5. After installation, restart DOSBox Staging and Windows will start automatically using the configuration above.
6. If you want higher-resolution or higher-colour video, install a compatible third-party video driver.

## Which version should I use?

Windows 3.0 was released in several revisions and configurations. The standard releases were distributed on floppy disks, while the **Multimedia Edition was not released as a standalone retail product**. It was supplied by OEMs as part of multimedia hardware bundles.

| Version / bundle                                       | Installation media | Main differences                                                              |
| ------------------------------------------------------ | ------------------ | ----------------------------------------------------------------------------- |
| Windows 3.0                                            | Floppy disks       | Original retail release                                                       |
| Windows 3.0a                                           | Floppy disks       | Bug-fixes                                                                  |
| Windows 3.0a Multimedia Edition — Creative Labs bundle | CD-ROM             | Windows 3.0a with Multimedia Extensions and Creative Labs multimedia software |
| Windows 3.0a Multimedia Edition — Tandy bundle         | CD-ROM             | Windows 3.0a with Multimedia Extensions and Tandy multimedia software         |

There may have been additional OEM bundles containing the Multimedia Edition, but the **Creative Labs** and **Tandy** bundles are the two known surviving examples covered by this guide.

### Windows 3.0 and Windows 3.0a

![windows 3.0](https://user-images.githubusercontent.com/17701098/208112526-2ed45afa-a191-4962-bc36-e1d75f3cea63.png)

Windows 3.0 was released on May 22, 1990. Windows 3.0a followed in December 1990 and fixed several problems found in the original release.

Windows 3.0 provides the following new or updated features compared to its predecessor:

- Revamped UI
- Supports up to 16MB RAM
- Supports virtual memory (swap)

Both versions were available as standard retail Windows products and were distributed on floppy disks.

### Windows 3.0a Multimedia Edition

![Windows 3.0 Multimedia Edition](https://user-images.githubusercontent.com/17701098/208112672-2d6c62e0-1a3f-470f-bf92-9d9514763a68.png)

In October 1991, Microsoft released Windows 3.0a with **Multimedia Extensions** as an OEM product.

It was **not sold as a standalone retail version of Windows**. Instead, OEMs bundled it with multimedia hardware, typically including a CD-ROM drive and Sound Blaster Pro-compatible audio hardware.

The Multimedia Edition adds support for:

* Digital audio
* MIDI devices
* Screensavers
* Joysticks
* Audio CD-ROMs

Two surviving OEM bundles are known:

* **Creative Labs Multimedia Edition**
* **Tandy Multimedia Edition**

The two bundles contain substantially the same Multimedia Edition of Windows, but differ in their bundled hardware, software and associated configuration. In particular, the Tandy edition uses different default Sound Blaster IRQ/DMA settings.

Other OEM bundles may have existed, but are no longer known to survive or have not been documented sufficiently to include here.

---

# DOSBox Staging config

The following is a recommended starting configuration for Windows 3.0.

Save it as `dosbox.conf` in the directory where you intend to install Windows.

```ini
[dos]
expand_shell_variable=true

[dosbox]
memsize=16
machine=svga_et4000

[sblaster]
sbtype=sbpro1

# For the Tandy Windows 3.0 Multimedia Edition,
# uncomment these settings:
# irq=10
# dma=3

[autoexec]
@ECHO OFF

REM Change this path to the directory which will contain your Windows 1.0x installation
MOUNT C /home/myuser/winroot

C:

REM Detect the IBM OEM release
IF EXIST C:\MWINDOWS\WIN.COM GOTO MWINDOWS
IF EXIST C:\WINDOWS\WIN.COM GOTO WINDOWS

ECHO No Windows installation found
GOTO END

:MWINDOWS
ECHO Starting Windows 3.0a with Multimedia Extensions
CONFIG -SET SDL WINDOW_TITLEBAR PROGRAM='Windows 3.0a Multimedia'
SET PATH=%PATH%;C:\MWINDOWS;
SET TEMP=C:\MWINDOWS\TEMP
C:\MWINDOWS\WIN.COM
GOTO END

:WINDOWS
ECHO Starting Windows 3.0
CONFIG -SET SDL WINDOW_TITLEBAR PROGRAM='Windows 3.0'
SET PATH=%PATH%;C:\WINDOWS;
SET TEMP=C:\WINDOWS\TEMP
C:\WINDOWS\WIN.COM
GOTO END

:END
```

### Why are these settings used?

| Setting                      | Purpose                                                                            |
| ---------------------------- | ---------------------------------------------------------------------------------- |
| `expand_shell_variable=true` | Enables the shell-variable behaviour used by the startup configuration.            |
| `memsize=16`                 | Provides a 16 MB DOSBox memory configuration.                                      |
| `machine=svga_et4000`        | Provides the recommended video adapter for Windows 3.0.                            |
| `sbtype=sbpro1`              | Provides the Sound Blaster Pro hardware required by the known Multimedia Editions. |
| `irq=10` / `dma=3`           | Required for the default Tandy Multimedia Edition sound configuration.             |

The `autoexec` section detects whether standard Windows 3.0 or the Multimedia Edition is installed and launches the appropriate copy of `WIN.COM`.

If you prefer to start Windows manually, use:

```dos
C:\WINDOWS\WIN.COM
```

or, for the Multimedia Edition:

```dos
C:\MWINDOWS\WIN.COM
```

---

# Installation

The procedure below installs Windows 3.0 into a DOSBox Staging folder mount.

It is also possible to boot a real DOS installation in DOSBox Staging and run Windows 3.0 from there, but that configuration is not covered by this guide.

## Preparation: Recommended method

The easiest way to install the floppy-based versions of Windows 3.0 is to extract the contents of all installation disks into a single directory.

For example:

```dos
C:\INSTALL
```

This avoids having to swap floppy images while Windows SETUP is running and also provides a convenient copy of the installation files if Windows needs to be reinstalled later.

Start DOSBox Staging with the configuration above. The configuration mounts the directory containing `dosbox.conf` as the virtual `C:` drive.

### Copy the installation disks

Create an `INSTALL` directory:

```dos
MKDIR INSTALL
```

Then mount each disk image, copy its contents, and unmount it.

For example, for a five-disk 1.2 MB release:

```dos
MOUNT A DISK01.IMG
COPY A:\*.* C:\INSTALL
MOUNT -U A

MOUNT A DISK02.IMG
COPY A:\*.* C:\INSTALL
MOUNT -U A

MOUNT A DISK03.IMG
COPY A:\*.* C:\INSTALL
MOUNT -U A

MOUNT A DISK04.IMG
COPY A:\*.* C:\INSTALL
MOUNT -U A

MOUNT A DISK05.IMG
COPY A:\*.* C:\INSTALL
MOUNT -U A
```

Adjust the filenames and number of disks to match your Windows release.

These commands perform the following steps:

1. Create the `INSTALL` directory.
2. Mount a floppy image as drive `A:`.
3. Copy the contents of the disk to `C:\INSTALL`.
4. Unmount the disk.
5. Repeat the process for every installation disk.

Once all disks have been copied, start the installer:

```dos
C:
CD \INSTALL
SETUP
```

![Windows 3.0 setup](https://user-images.githubusercontent.com/17701098/208112875-ce27b48a-149d-4447-8a45-fc8714984aac.png)

### Alternative method: Mount all floppy images

Windows 3.0 can also be installed directly from a set of floppy images.

For example:

```dos
MOUNT A DISK01.IMG DISK02.IMG DISK03.IMG DISK04.IMG DISK05.IMG
A:
SETUP
```

When Windows SETUP asks for another disk, use `CTRL-F4` to switch to the next disk image and then tell SETUP to continue.

This method works, but is less convenient because DOSBox Staging does not provide an on-screen indication of which disk image is currently mounted.

Using the combined `C:\INSTALL` directory is therefore recommended.

> **Note:** If SETUP asks for `mouse.SYS`, press **Cancel**, followed by **Ignore**. Windows 3.0 does not require the DOS Microsoft Mouse driver when running in the DOSBox Staging DOS environment.

---

## Windows 3.0 Multimedia Edition installation

The Multimedia Edition was distributed on CD-ROM, making installation considerably simpler.

The basic procedure is:

1. Mount the CD image.
2. Change to the `MWIN` directory.
3. Run `SETUP`.

For example:

```dos
MOUNT -T CDROM D WIN30ME.ISO
D:
CD MWIN
SETUP.EXE
```

The installer will install the Multimedia Edition into `C:\MWINDOWS` by default.

![Windows 3.0MM setup - Tandy OEM](https://user-images.githubusercontent.com/17701098/208112970-0ebae86b-a8b4-4d77-9bb1-b01c99a589f9.png)

---

# Windows SETUP

The exact options presented by Windows SETUP vary between editions.

For a standard Windows 3.0 installation, select the default VGA display driver during installation:

* **Display:** VGA 640x480, 16 colors

A higher-resolution or higher-colour video driver can be installed after Windows has been successfully installed.

---

# Video

The recommended DOSBox Staging video adapter for Windows 3.0 is the **Tseng Labs ET4000**.

The configuration above therefore uses:

```ini
[dosbox]
machine=svga_et4000
```

During the initial Windows installation, use the standard:

```text
VGA 640x480, 16 colour
```

driver.

After installation, a compatible third-party Windows 3.0 video driver can be installed.

The latest known Windows 3.0-compatible ET4000 drivers were released on January 15, 1992 and is available [here](http://vogonsdrivers.com/getfile.php?fileid=292&menustate=0).

### Available ET4000 modes

Depending on the driver and color depth selected, the ET4000 driver can provide modes including:

| Resolution | Maximum color depth |
| ---------- | ------------------- |
| 640x480    | 16.7 million colors |
| 800x600    | 65,000 colors       |
| 1024x768   | 256 colors          |
| 1280x1024  | 16 colors           |

> **Important:** Do not select the ET4000 Turbo (`ETTURBO`) option during driver installation. This ET4000 variant is not supported by DOSBox Staging.

### Choosing a color depth

Although Windows 3.0 can operate at color depths greater than 256 colors with the appropriate video driver, some third-party Windows software does not work correctly at higher colour depths.

If an application behaves incorrectly, try switching Windows back to **256 colors or fewer**.

---

# Sound

## Windows 3.0

Standard Windows 3.0 has very limited built-in sound support.

It supports the PC Speaker, primarily for simple beep sounds.

Some early Windows games access the PC Speaker directly rather than using a Windows sound driver and can therefore produce more complex sounds.

Early versions of the [Sound Blaster software for Windows 3.0](http://mpolibbs.steptail.com/hardware/SOUND/CLABS/WIN30.ZIP) can also be installed. This provides a proprietary sound API used by applications such as the included Jukebox and Mixer.

## Windows 3.0 Multimedia Edition

The known Windows 3.0 Multimedia Editions require a **Sound Blaster Pro** configuration.

Use:

```ini
[sblaster]
sbtype=sbpro1
```

There are no known drivers for other sound cards, and the Multimedia Edition is not compatible with sound card drivers intended for other Windows versions.

### Creative Labs edition

During installation, the Creative Labs edition asks for the Sound Blaster Pro:

* Base I/O port
* IRQ
* DMA

Enter values matching the DOSBox Staging Sound Blaster configuration.

### Tandy edition

The Tandy edition only asks for the base I/O port during installation.

It uses the following default settings:

```text
IRQ 10
DMA 3
```

These are unusual settings, so either configure DOSBox Staging accordingly:

```ini
[sblaster]
sbtype=sbpro1
irq=10
dma=3
```

or change the Windows configuration after installation.

To use the more conventional IRQ 7 / DMA 1 configuration, edit:

```text
C:\MWINDOWS\SYSTEM.INI
```

and change the Sound Blaster settings accordingly.

> **Important:** Incorrect IRQ or DMA settings can cause Windows to crash when playing sounds.

### Multimedia software compatibility

There is relatively little third-party software specifically supporting Windows 3.0 Multimedia Edition.

When looking for compatible games or applications, check the packaging for support for:

* Windows 3.0
* Multimedia Windows
* Windows MPC

Some known examples include early Windows editions of:

* [Mixed Up Mother Goose](https://www.mobygames.com/game/win3x/roberta-williams-mixed-up-mother-goose_)
* [King’s Quest V](https://www.mobygames.com/game/win3x/kings-quest-v-absence-makes-the-heart-go-yonder)
* [King's Quest VI](https://www.mobygames.com/game/win3x/kings-quest-vi-heir-today-gone-tomorrow)
* [Space Quest IV](https://www.mobygames.com/game/win3x/space-quest-iv-roger-wilco-and-the-time-rippers)
* [Laura Bow 2](https://www.mobygames.com/game/win3x/dagger-of-amon-ra)
* [Freddy Pharkas](https://www.mobygames.com/game/win3x/freddy-pharkas-frontier-pharmacist)
* [EcoQuest 1](https://www.mobygames.com/game/lost-secret-of-the-rainforest) (original CD-ROM edition)
* [Battle Chess Enhanced CD-ROM](https://www.mobygames.com/game/win3x/battle-chess-enhanced-cd-rom)

---

# MIDI

The Windows 3.0 Multimedia Edition can use MIDI playback through its Media Player application.

By default, MIDI playback uses the Sound Blaster Pro OPL2 synthesizer.

DOSBox Staging can instead provide MIDI playback through its integrated FluidSynth synthesizer or an external MIDI device.

## Configure FluidSynth

Add the following to `dosbox.conf`:

```ini
[midi]
mididevice=fluidsynth

[fluidsynth]
soundfont=default.sf2
```

If this configuration is working, running:

```dos
MIXER
```

from the DOSBox Staging prompt should show an `FSYNTH` channel.

If it does not, change the `soundfont=` setting to point to a valid MIDI soundfont on the host system.

See the DOSBox Staging [MIDI documentation](../MIDI#soundfonts) for information about obtaining and configuring soundfonts.

## Configure MIDI Mapper in Windows

Inside Windows 3.0 Multimedia Edition:

1. Open **Control Panel**.
2. Open **MIDI Mapper**.
3. Click **New...**.
4. Enter a name, such as: `SBPro Ext MIDI`
5. Leave the description blank if desired.
6. Click **OK**.

![image](https://user-images.githubusercontent.com/17701098/208109295-666ed1a0-84ef-4836-ac18-78885b9ce4f3.png)

7. In the **MIDI Setup** window, set **Port Name** to: `SB MIDI Out`
8. Set this for all 16 lines.
9. Leave the active checkboxes enabled.
10. Click **OK** and confirm the configuration.

![image](https://user-images.githubusercontent.com/17701098/208109335-b9f2b346-7466-4788-8ce7-62c4806bef00.png)

You can then use **Media Player** to play a MIDI file.

For example:

```text
C:\MWINDOWS\MMDATA\CANYON.MID
```

---

# Mouse

DOSBox Staging provides mouse support automatically, but Windows 3.0 can optionally use an alternative mouse driver.

The improved Windows mouse driver allows the mouse to move between the Windows window and the host desktop without locking it to the Windows window when running in windowed mode.

See the [Windows 3.1x improved mouse driver](Windows-3.1x#mouse-improved-driver) documentation for details.

---

# Printing

DOSBox Staging does not emulate a printer. Windows 3.0 therefore cannot print directly via DOSBox Staging.

A workaround is to configure Windows to print to a file using a PostScript printer driver. The resulting `.ps` file can then be processed on the host system and either printed or converted to PDF.

## Install the PostScript printer

1. Open **Control Panel**.
2. Open **Printers**.
3. Select: `QMS ColorScript 100`
4. Click **Install...**.

![Install printer](https://user-images.githubusercontent.com/17701098/208148294-8b777709-1cd5-4f18-b4d0-b06f986b91e5.png)

5. When Windows asks for the setup disk, point it to the Windows installation files, for example: `C:\INSTALL`

![Printer driver disk](https://user-images.githubusercontent.com/17701098/208148430-f515f020-feda-45b0-88e0-c3622bf449f3.png)

6. Select the newly installed printer.
7. Click **Configure...**.
8. Select: `FILE:`
9. Click **Setup...**.

![Printer port setup](https://user-images.githubusercontent.com/17701098/208148801-4f08c8aa-bd32-44aa-a9de-a8a772442bb0.png)

10. Confirm that the printer is still set to: `QMS ColorScript 100`
11. Select an appropriate paper size.
12. Click **OK** until you return to **Control Panel**.

![Printer configuration](https://user-images.githubusercontent.com/17701098/208149311-f98d722d-1e80-4098-a0bb-3afdd2b72de8.png)

When an application prints, Windows will display a **Print To File** dialog.

Use a filename ending in: `.ps`

If no path is specified, Windows will normally save the file in: `C:\WINDOWS`

or, for the Multimedia Edition: `C:\MWINDOWS`

![Printing to FILE](https://user-images.githubusercontent.com/17701098/208149797-3e953989-62b4-4f64-9651-75e9dceb1247.png)

The resulting PostScript file can then be opened or converted on the host system.

### Linux hosts

Linux systems commonly have the necessary "ghostscript" PostScript tools available.

### Windows hosts

A PostScript viewer/converter such as [GSview](http://pages.cs.wisc.edu/~ghost/) can be used.

### macOS hosts

Recent versions of macOS no longer provide the same built-in PostScript support that earlier releases did.

On current macOS versions, installing Ghostscript and using its `ps2pdf` utility is one way to convert the generated PostScript file to PDF.

---

# Known issues

## SETUP asks for `mouse.SYS`

This is the DOS Microsoft Mouse driver.

When installing Windows 3.0 in DOSBox Staging's built-in DOS environment, it is not required.

Select:

1. **Cancel**
2. **Ignore**

## Windows asks for another installation disk

If you installed from individual floppy images, press `CTRL-F4` to switch to the next mounted image.

For a simpler installation, copy all installation disks into `C:\INSTALL` before running SETUP.

## Windows crashes when playing Multimedia Edition sounds

Check the Sound Blaster configuration.

For the Tandy edition, either configure:

```ini
[sblaster]
sbtype=sbpro1
irq=10
dma=3
```

or change `SYSTEM.INI` to use the alternative IRQ 7 / DMA 1 configuration.

## A Windows application does not work correctly at high colour depth

Some third-party Windows software is incompatible with colour depths greater than 256 colours.

Try using a 256-colour video mode.

## ET4000 driver causes problems

Do not enable the ET4000 Turbo (`ETTURBO`) options. They are not compatible with DOSBox Staging's ET4000 emulation.

---

# Resources

* [Wikipedia: Windows 3.0](https://en.wikipedia.org/wiki/Windows_3.0)
* [BetaWiki: Windows 3.0](https://betawiki.net/Windows_3.0)
* [BetaWiki: Windows 3.00a Multimedia Edition](https://betawiki.net/Windows_3.00a_Multimedia_Edition)
* [Nerdy Pleasures: Windows 3.0 Multimedia Edition](https://nerdlypleasures.blogspot.com/)

---

[Top](#windows-30)
