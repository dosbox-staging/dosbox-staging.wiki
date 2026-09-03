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
- [Historical version information](#historical-version-information)
- [Resources](#resources)

</details>

---
# Introduction
This guide was last verified with DOSBox-Staging version 0.83. Configuration options and behavior may change in future releases.

Windows 1.0x was Microsoft's first release of the Windows graphical operating environment, initially released in 1985.

There were four official releases, plus some OEM editions. The IBM OEM edition is the most interesting as it adds notable hardware support.

| Version      | Release       | Notable additions                         | Recommended video | Mouse           |
| ------------ | ------------- | ----------------------------------------- | ----------------- | --------------- |
| 1.01         | Nov. 20, 1985 | Initial US release                        | EGA               | Microsoft Mouse |
| 1.02         | May 14, 1986  | International keyboards/regional settings | EGA               | Microsoft Mouse |
| 1.03         | Aug. 24, 1986 | Additional drivers, including Tandy       | EGA               | Microsoft Mouse |
| 1.04         | Apr. 8, 1987  | Basic PS/2 support                        | EGA               | Microsoft Mouse |
| 1.04 IBM OEM | May 27, 1987  | VGA, MCGA, 8514/A, PS/2 mouse             | VGA               | PS/2 Mouse      |

NOTE: Various other OEM versions were released by system vendors, these have not been tested with DOSBox-Staging, and may not work as they were meant for specific hardware which is not emulated.

---
## Which version should I use?

Generally the **Windows 1.04** or **1.04 IBM OEM** versions should be preferred.

Important: **Windows 1.04 IBM OEM** is different from the standard Windows 1.04 release. If you want VGA and PS/2 mouse support, use the IBM OEM release and select the appropriate video and mouse drivers during SETUP.

NOTE: Running **Windows 1.0x** in DOSBox-Staging, generally has little practical use outside of historical interest and compatibility testing. Most early 16-bit Windows applications will generally be easier to use with [Windows 3.1x](Windows-3.1x).


---
# DOSBox-Staging config
Here is an example DOSBox-Staging configuration file for use with Windows 1.0x. Save this as `dosbox.conf` in the root of the directory where you will install Windows 1.0x.
Make sure to adjust the **MOUNT** path for the virtual C: drive to a suitable location for your host system.

```ini
[dos]
ver=3.4
expand_shell_variable=true

[autoexec]
@ECHO OFF

REM Change this path to the directory which will contain your Windows 1.0x installation
MOUNT C /home/myuser/winroot

C:
SET PATH=%PATH%;C:\WINDOWS;

REM Detect the IBM OEM release
IF EXIST C:\WINDOWS\IBMMOUSE.DRV GOTO WINDOWS.IBM
IF EXIST C:\WINDOWS\WIN.COM      GOTO WINDOWS

ECHO No Windows installation found
GOTO END

:WINDOWS
ECHO Starting Windows 1.0x with Microsoft Mouse
CONFIG -SET SDL WINDOW_TITLEBAR PROGRAM='Windows 1.0x'
CONFIG -SET MOUSE COM_MOUSE_MODEL=2BUTTON
CONFIG -SET SERIAL SERIAL1=mouse
C:\WINDOWS\WIN.COM
GOTO END

:WINDOWS.IBM
ECHO Starting Windows 1.04 IBM OEM Release
CONFIG -SET SDL WINDOW_TITLEBAR PROGRAM='Windows 1.04 IBM OEM'
C:\WINDOWS\WIN.COM
GOTO END

:END
```

[[Top]]

---
# Installation

The installation steps provided are for installing Windows 1.0x in a folder mount. It is also possible to boot real DOS in DOSBox-Staging and run Windows 1.0x from there, but this is not covered by these instructions.

Two preparation methods are described below. For both methods it is assumed that you have started DOSBox-Staging with the config file above.

## Preparation: Recommended method

**In short:** For the simplest installation, extract the contents of all Windows 1.x floppy images into a single `C:\INSTALL` directory, start DOSBox-Staging with the configuration file above, and run `C:\INSTALL\SETUP`.

Windows 1.x has unusual installation requirements and does not properly recognize a conventional hard-disk directory as installation media. The procedure below uses a floppy substitution method to work around this limitation.

**Step-by-step:** Start DOSBox-Staging with the above config file, and ensure the DOSBox-Staging virtual C: drive is mounted to a host folder:

The next step is to extract the contents of all the disk images and copy this content into a single folder, such as `INSTALL`.
This is also useful if in the future you ever need to re-install Windows 1.0x.
You can use any program that can open the disk image files to extract them, including DOSBox-Staging itself!

```bat
MKDIR INSTALL
```

For example, from the DOSBox-Staging terminal when using a 5 disk Windows version:

Create the `INSTALL` directory:
```bat
MKDIR INSTALL
```

Then mount each disk image, copy its contents, and unmount it.


```bat
MKDIR INSTALL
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

NOTE: Adjust both the disk image names and the amount of disks in the above example as required for the version you intend to use.

These commands perform the following steps:
1. create an `INSTALL` directory
2. mount a floppy disk image on the DOSBox-Staging virtual A: drive
3. copy the contents of the floppy disk to the `INSTALL` folder
4. unmount the floppy disk
5. repeat steps 2-4 until all disks have been copied.

The final two steps are to use the `SUBST` command to map the `INSTALL` folder on the emulated C: drive to the DOS drive A:. This is necessary as Windows 1.x SETUP expects its installation source to be presented as a floppy drive. Followed by the actual `SETUP` program to perform the installation.

```bat
SUBST A: INSTALL
A:
SETUP
```

---
## Preparation: Alternative method

Windows 1.0x shipped on three to seven floppy disks, depending on version and media type.
It is possible to mount them all and swap between them with a key combination, when prompted by the Windows SETUP program to swap the disk.
But this is a laborious process, and DOSBox-Staging provides no feedback that the disk has been swapped or which disk is the current one (other than looking at the DOSBox-Staging LOG output).

If you want to use this process, it is recommended to use high-density media types such as 1.2MB disk images to minimize the amount of disk swaps needed.

e.g., to mount a 5 disk Windows version to the A: drive:

```bat
MOUNT A DISK01.IMG DISK02.IMG DISK03.IMG DISK04.IMG DISK05.IMG
A:
SETUP
```

When SETUP prompts you to change a disk, press the key combination (by default CTRL-F4), to swap to the next disk in the sequence, and confirm to SETUP that the next disk is inserted.

## Windows SETUP
### Windows 1.01
As this was a US-only release, there are no options for regional preferences, such as keyboard layout.

During SETUP select the following options:

1. Continue
2. Install to **C:\WINDOWS**
3. Continue to confirm requirements
4. Pointing device: **Microsoft Mouse (Bus/Serial)**
5. Graphics adapter: **EGA (more than 64K) with Enhanced Color Display**
6. Accept the default/continue for the remaining disks:
   - Build
   - Utilities
   - Printer
   - Desktop Applications
   - Microsoft Write Program

### Windows 1.02 - 1.04
The main difference is that you will be asked to select your keyboard layout.

1. Continue
2. Select to "Setup on a hard disk"
2. Install to **C:\WINDOWS**
3. Continue to confirm requirements
4. Keyboard: Select an appropriate option for your system
4. Pointing device: **Microsoft Mouse (Bus/Serial)**
5. Graphics adapter: **EGA (more than 64K) with Enhanced Color Display**
6. Accept the default/continue for the remaining disks:
   - Build
   - Utilities
   - Printer
   - Desktop Applications
   - Microsoft Write Program

### Windows 1.04 IBM OEM
This release introduces IBM PS/2 specific hardware support.

1. Continue
2. Select to "Setup on a hard disk"
2. Install to **C:\WINDOWS**
3. Continue to confirm requirements
4. Keyboard: Select an appropriate option for your system
4. Pointing device: **IBM Personal System/2 Mouse**
5. Graphics adapter: **IBM Personal System/2 Model 50, 60, 80**
6. Accept the default/continue for the remaining disks:
   - Build
   - Utilities
   - Printer
   - Desktop Applications
   - Microsoft Write Program

The above options will setup Windows for PS/2 mouse and VGA graphics.

[[Top]]

---
# Video
By default, the best possible video option that DOSBox-Staging can offer is:

| Windows version      | Maximum supported configuration | Option to select in Windows SETUP               |
| -------------------- | ------------------------------- |-------------------------------------------------|
| Windows 1.01–1.04    | EGA 640×350, 16 colors          | EGA (more than 64K) with Enhanced Color Display |
| Windows 1.04 IBM OEM | VGA 640×480, 16 colors          | IBM Personal System/2 Model 50, 60, 80          |

While there are no Windows 1.0x drivers for any of the SVGA adapters that DOSBox-Staging can emulate, there is a [patch available](http://www.seasip.info/DOS/Win1/vga.html) that can convert the Windows 1.0x EGA driver to VESA 800x600 in 16 colors.
But note that this does not work with the Windows 1.04 IBM OEM release, as that release does not include the necessary EGA drivers.

[[Top]]

---
# Mouse
Except for the special **Windows 1.04 IBM OEM** release, Windows 1.0x does not support the IBM PS/2 mouse that DOSBox-Staging emulates by default. As such it is necessary to configure DOSBox-Staging to emulate a serial mouse instead, and select an appropriate mouse model during Windows SETUP.

DOSBox-Staging by default provides a DOS Mouse driver. However, Windows requires its own mouse driver to be used instead, which must be selected during Windows `SETUP`.

Because of this change of mouse driver, you loose seamless mouse support when running DOSBox-Staging in windowed mode, and you must click in the DOSBox-Staging window for it to "capture" the mouse and allow it to be used by Windows.

To release the mouse, you can (by default) press the middle mouse button or use the CTRL-F10 key combination.

It is possible to set DOSBox-Staging to seamless mouse mode regardless, but this can cause some issues with the mouse cursor positioning, especially around the window borders.
To enable this, add the following lines to your DOSBox-Staging config file:

```ini
[mouse]
mouse_capture = seamless
```

If you find your mouse too sensitive in Windows 1.0x, you may want to change the default sensitivity by setting something like `mouse_sensitivity = 60` (default value is 100) in the `[mouse]` section of your DOSBox-Staging config file.

### Windows 1.0x

There are two mouse types supported by Windows 1.0x that can be used with DOSBox-Staging

**Microsoft mouse**
This is the mouse used in the config example. It supports up-to 2 mouse buttons.

Set the following options in your DOSBox-Staging config:
```ini
[mouse]
com_mouse_model = 2button

[serial]
serial1 = mouse
```
Or run the following commands from the DOSBox-Staging terminal:
```bat
CONFIG -SET MOUSE COM_MOUSE_MODEL=2BUTTON
CONFIG -SET SERIAL SERIAL1=MOUSE
```

Then during Windows SETUP, when asked what kind of pointing device you have, select the "Microsoft Mouse (Bus/Serial)" option.

**Mouse Systems mouse**
This is an alternative mouse that can be used. It supports up-to 3 mouse buttons.

Set the following options in your DOSBox-Staging config:
```ini
[serial]
serial1 = mouse
```
or run the following command from the DOSBox terminal:
```bat
CONFIG -SET SERIAL SERIAL1=MOUSE
```

Then during Windows SETUP, when asked what kind of pointing device you have, select the "Mouse Systems or VisiOn Mouse (COM1)" option.


Then during Windows SETUP, when asked what kind of pointing device you have, select the "Microsoft Mouse (Bus/Serial)" option.

### Windows 1.04 IBM OEM

This is the only Windows 1.0x release that supports the IBM PS/2 mouse, which DOSBox-Staging emulates by default. As such it does not require any special DOSBox-Staging config settings. During Windows SETUP, when asked what kind of pointing device you have, simply select the "IBM Personal System/2 Mouse" option.

[[Top]]

---
# Printing

Printing is not currently supported. DOSBox-Staging does not emulate a printer, as such Windows 1.0x cannot print. The usual "print to file" workaround available in later Windows versions also is not supported by this release.

[[Top]]

---

# Historical version information
- Windows 1.01 (1985-11-20) was the initial US release. As it was an early release, specifically meant for the US market, it lacks support for international keyboards or other regional settings.
- Windows 1.02 (1986-05-14) adds (limited) support for international keyboards and regional settings.
- Windows 1.03 (1986-08-24) adds additional drivers, including for Tandy 1000 graphics.
- Windows 1.04 (1986-04-08) adds very basic support for IBM PS/2 (but lacks drivers for PS/2 mouse or VGA).
- Windows 1.04 IBM OEM (1987-05-27). Released by IBM as part of their "Personal Publishing System" and "Collegiate Kit" bundles. This release adds support for VGA, MCGA, 8514/A and PS/2 Mouse.

[[Top]]

# Known issues
## Running Windows 1.0x SETUP
Windows 1.0x SETUP does not really support installing from a HDD folder. As such you need to trick it by first running something like `SUBST A: C:\INSTALL`, and then running `SETUP`.

## Running Windows 1.0x from real DOS
When running Windows 1.0x under DOS 4.0 or later, load `SETVER` before starting Windows. See the DOS documentation for the appropriate `SETVER` configuration for your DOS version.

# Resources
- [Wikipedia: Windows 1.0](https://en.wikipedia.org/wiki/Windows_1.0)
- [BetaWiki: Windows 1.0](https://betawiki.net/wiki/Windows_1.0)
- [Overview of Windows 1.x/2.x Applications](https://toastytech.com/guis/win1x2x.html)

[[Top]]

[Top]: Windows-1.0x
