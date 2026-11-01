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

This page explains how to install and run Microsoft Windows 2.x with DOSBox Staging.

Windows 2.0x was Microsoft's second major release of the Windows graphical operating environment, initially released in 1987. It introduced various new features, such as:

* Overlapping windows (Windows 1.x only supported tiled windows)
* Minimization and maximization of windows.
* Improved keyboard shortcuts
* Improved shell design
* VGA graphics support
* LIM EMS 4.0 memory support

> **Important**: Windows/386 can be run under DOSBox Staging's built-in DOS environment, but only in 8086 compatibility mode. Its 386-specific protected-mode features require booting a real DOS installation in DOSBox Staging.

## Quick start

If you just want to get Windows 2.x running, follow these steps:

1. Identify your Windows 2.x edition using the table below.
2. Configure DOSBox Staging using the recommended configuration.
3. Copy the Windows installation disks into a single `C:\INSTALL` directory.
4. Run `SETUP` from `C:\INSTALL`.
5. Start Windows using the appropriate command:
    - `WIN.COM` for standard Windows 2.x and Windows/286.
    - `WIN86.COM` for Windows/386 when running from DOSBox Staging's built-in DOS.

## Which version should I use?

Generally the last version should be preferred, in this case **Windows/286 2.11** or **Windows/386 2.11**.

The Windows 2.x naming scheme can be confusing. The `/286` and `/386` suffixes describe the systems the editions were marketed for, but they do not necessarily prevent the software from running on earlier CPUs.

| Edition               | Typical installation directory | Start command under DOSBox Staging | 386 features   |
|-----------------------|--------------------------------|------------------------------------|----------------|
| Windows/386 2.01	| C:\WIN386	                 | WIN86.COM                          | Not available  |
| Windows 2.03	        | C:\WINDOWS                     | WIN.COM                            | Not applicable |
| Windows/386 2.03	| C:\WIN386                      | WIN86.COM                          | Not available  |
| Windows/286 2.10/2.11	| C:\WINDOWS                     | WIN.COM                            | Not applicable |
| Windows/386 2.10/2.11	| C:\WIN386                      | WIN86.COM                          | Not available  |

What do /286 and /386 mean?

* Editions ending in /286 were marketed for 286-class computers.
 * Editions ending in /386 were marketed for 386-class computers.
* Editions without either suffix were primarily intended for 8086/8088-class computers.

In practice, `/286` editions can also run on 8086/8088 systems. Their main 286-specific addition was the bundled HIMEM.SYS driver, which provides access to the High Memory Area (HMA) on 286 and later systems.

Likewise, `/386` editions can run on 8086/8088 or 286 systems by starting Windows with `WIN86.COM` rather than `WIN386.EXE`. They simply do not provide the 386-specific enhancements in that mode.

> **NOTE**: Running Windows 2.x in DOSBox-Staging, generally has little practical use outside of historical interest and compatibility testing. Most early 16-bit Windows applications will generally be easier to use with Windows 3.1x.

---

# DOSBox Staging config

Here is an example DOSBox-Staging configuration file for use with Windows 2.x. Save this as dosbox.conf in the root of the directory where you will install Windows 2.x. Make sure to adjust the MOUNT path for the virtual C: drive to a suitable location for your host system.

```ini
[dos]
ver=3.1
ems=false
xms=false
umb=false
expand_shell_variable=true

[dosbox]
memsize=16

[autoexec]
@ECHO OFF

REM Change this path to the directory which will contain your Windows 2.x installation
MOUNT C /home/myuser/winroot

C:

REM Detect the Windows version
IF EXIST C:\WINDOWS\WIN.COM     GOTO WINDOWS
IF EXIST C:\WIN386\HIMEM.SYS    GOTO WIN386
IF EXIST C:\WIN386\CVTPAINT.EXE GOTO WIN386
IF EXIST C:\WIN386\WIN86.COM    GOTO WIN386.201
ECHO No Windows installation found
GOTO END

:WINDOWS
ECHO Starting Windows 2.x
CONFIG -SET SDL WINDOW_TITLEBAR PROGRAM='Windows 2.x'
SET PATH=%PATH%;C:\WINDOWS;
C:\WINDOWS\WIN.COM
GOTO END

:WIN386.201
ECHO Starting Windows/386 2.01 in 8086 mode with serial mouse
CONFIG -SET SDL WINDOW_TITLEBAR PROGRAM='Windows/386 2.01'
CONFIG -SET MOUSE COM_MOUSE_MODEL=2BUTTON
CONFIG -SET SERIAL SERIAL1=mouse
SET PATH=%PATH%;C:\WIN386
C:\WIN386\WIN86.COM
GOTO END

:WIN386
ECHO Starting Windows/386 2.x in 8086 mode with PS/2 mouse
CONFIG -SET SDL WINDOW_TITLEBAR PROGRAM='Windows/386 2.x'
SET PATH=%PATH%;C:\WIN386
C:\WIN386\WIN86.COM
GOTO END

:END
```

### Why are these settings used?
| Setting                    | Purpose                                                                    |
|----------------------------|----------------------------------------------------------------------------|
| ver=3.1                    | Reports DOS version 3.1, which is necessary for Windows 2.x compatibility. |
| ems=false                  | Disables EMS memory emulation.                                             |
| xms=false                  | Disables XMS memory emulation.                                             |
| umb=false                  | Disables upper-memory blocks.                                              |
| expand_shell_variable=true | Enables the shell-variable behaviour used by the configuration.            |
| memsize=16                 | Provides a 16 MB DOSBox memory configuration.                              |

The automatic startup section detects the installed Windows edition and launches the appropriate executable.

If you prefer to start Windows manually, the important commands are:
```bat
C:\WINDOWS\WIN.COM
```
or, for Windows/386 running in 8086 compatibility mode:
```bat
C:\WIN386\WIN86.COM
```
# Installation
The procedure below installs Windows 2.x into a DOSBox Staging folder mount.

It is also possible to boot real DOS in DOSBox Staging and install Windows 2.x there. That configuration is particularly relevant if you want to use Windows/386's 386 features; see [Running Windows 2.x from real DOS](#running-windows-2x-from-real-dos).

## Preparation: Recommended method
**In short**: For the simplest installation, extract the contents of all Windows 2.x floppy images into a single `C:\INSTALL` directory, start DOSBox-Staging with the configuration file above, and run `C:\INSTALL\SETUP`.

**Step-by-step**: Start DOSBox-Staging with the above config file, and ensure the DOSBox-Staging virtual C: drive is mounted to a host folder:

The next step is to extract the contents of all the disk images and copy this content into a single folder, such as INSTALL. This is also useful if in the future you ever need to re-install Windows 1.0x. You can use any program that can open the disk image files to extract them, including DOSBox-Staging itself!

For example, from the DOSBox-Staging terminal when using a 4 disk Windows version:

Create the `INSTALL` directory:

```bat
MKDIR INSTALL
```

Then mount each disk image, copy its contents, and unmount it.

```bat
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
```

> **NOTE**: Adjust both the disk image names and the amount of disks in the above example as required for the version you intend to use.

These commands perform the following steps:

1. create an `INSTALL` directory
2. mount a floppy disk image on the DOSBox-Staging virtual A: drive
3. copy the contents of the floppy disk to the `INSTALL` folder
4. unmount the floppy disk
5. repeat steps 2-4 until all disks have been copied.

The final two steps are to use the `SUBST` command to map the `INSTALL` folder on the emulated C: drive to the DOS drive A:. This is necessary as some early Windows 2.x SETUP programs expect its installation source to be presented as a floppy drive. Followed by the actual SETUP program to perform the installation.

```bat
SUBST A: INSTALL
A:
SETUP
```

## Preparation: Alternative method

Windows 2.x shipped on four to ten floppy disks, depending on version and media type. It is possible to mount them all and swap between them with a key combination, when prompted by the Windows SETUP program to swap the disk. But this is a laborious process, and DOSBox-Staging provides no feedback that the disk has been swapped or which disk is the current one (other than looking at the DOSBox-Staging LOG output).

If you want to use this process, it is recommended to use high-density media types such as 1.2MB disk images to minimize the amount of disk swaps needed.

e.g., to mount a 4 disk Windows version to the A: drive:

```bat
MOUNT A DISK01.IMG DISK02.IMG DISK03.IMG DISK04.IMG
A:
SETUP
```

When SETUP prompts you to change a disk, press the key combination (by default CTRL-F4), to swap to the next disk in the sequence, and confirm to SETUP that the next disk is inserted.

---

# Windows SETUP
The exact options shown by `SETUP` depend on the Windows edition.

**Windows/386 2.01**
The recommended options for DOSBox Staging are:

1. Press ENTER to start the installation.
2. Install to: `C:\WIN386`
3. Computer: **COMPAQ 80386-Based Personal computers**
4. Display adapter: **VGA 640x480**
5. Select the appropriate keyboard layout.
6. Select: **Microsoft Bus or Serial Mouse**
7. Confirm the settings with: **No Change**
8. When asked about a printer, select: **Continue Setup**
9. Select the appropriate country for regional settings.

**Windows 2.03**
For standard Windows 2.03:

1. Select: **Install on a hard disk**.
2. Install to: `C:\WINDOWS`
3. Computer: **IBM Personal System/2 Model 50, 60 or 80**
4. Display adapter: **IBM (or 100% compatible) VGA (Video Graphics Array)**
5. Select the appropriate keyboard layout.
6. Select:
    - **Microsoft Mouse connected to PS/2 Mouse Port**
    - or:
    - **IBM Personal Systems/2 Mouse**
7. Confirm with: **No Change**
8. When asked about a printer, select: **Continue Setup**
9. Select the appropriate country for regional settings.
10. Select: **Finish Setup**

**Windows/386 2.03**
For Windows/386 2.03:

1. Select: **Install on a hard disk**.
2. Install to: `C:\WIN386`
3. Computer: **IBM Personal System/2 Model 80**
4. Display adapter: **VGA Video Graphics Array 640x480**
5. Select the appropriate keyboard layout.
6. Select:
    - **Microsoft Mouse connected to PS/2 Mouse Port**
    - or:
    - **IBM Personal Systems/2 Mouse**
7. Confirm with: **No Change**
8. When asked about a printer, select: **Continue Setup**
9. Select the appropriate country for regional settings.
10. Select: **Finish Setup**

**Windows/286 2.10 / 2.11**
For Windows/286 2.1x:

1. Select: **Continue Setup**.
2. Install to: `C:\WINDOWS`
3. Computer: **IBM Personal System/2 Model 50, 60 or 80**
4. Select the appropriate keyboard layout
5. For running from the DOSBox shell, select: **No extended memory**
6. When asked about a printer, select: **Continue Setup**
7. Select the appropriate country for regional settings.
8. Select: **Finish Setup**
9. Select: **No modification to AUTOEXEC.BAT**
10. Select: **Continue without running Memset**

**Windows/386 2.10 / 2.11**
For Windows/386 2.1x:

1. Select: **Continue Setup**.
2. Install to: `C:\WIN386`
3. Computer: **IBM Personal System/2 Model 80**
4. Select the appropriate keyboard layout
5. When asked about a printer, select: **Continue Setup**
6. Select the appropriate country for regional settings.
7. Select: **No modification to AUTOEXEC.BAT**
8. Select: **Continue without running Memset**

Once the SETUP program finishes and returns you to the DOS Shell, run the following command to "reboot" DOSBox-Staging and start Windows 2.x:

```bat
CONFIG -R
```

---

# Video

The best standard video option that DOSBox Staging can offer is:
```text
VGA 640 × 480, 16 colours
```
While there are no Windows 2.x drivers for any of the SVGA adapters that DOSBox-Staging can emulate, there is a [patch](https://www.seasip.info/Windows/Win2x/) available that can convert the Windows 2.x EGA or VGA driver to VESA 800x600 in 16 colors.

---

# Mouse
Except for the initial **Windows/386 2.01** release, Windows 2.x supports the IBM PS/2 mouse that DOSBox-Staging emulates by default. For the initial Windows/386 2.01 release it is necessary to configure DOSBox-Staging to emulate a serial mouse instead, and select an appropriate mouse model during Windows SETUP.

DOSBox-Staging by default provides a DOS Mouse driver. However, Windows requires its own mouse driver to be used instead, which must be selected during Windows SETUP.

Because of this change of mouse driver, you loose seamless mouse support when running DOSBox-Staging in windowed mode, and you must click in the DOSBox-Staging window for it to "capture" the mouse and allow it to be used by Windows.

To release the mouse, you can (by default) press the middle mouse button or use the CTRL-F10 key combination.

It is possible to set DOSBox-Staging to seamless mouse mode regardless, but this can cause some issues with the mouse cursor positioning, especially around the window borders. To enable this, add the following lines to your DOSBox-Staging config file:

```ini
[mouse]
mouse_capture = seamless
```

If you find your mouse too sensitive in Windows 2.x, you may want to change the default sensitivity by setting something like mouse_sensitivity = 60 (default value is 100) in the `[mouse]` section of your DOSBox-Staging config file.

**Windows/386 2.01**
There is one mouse type supported by Windows/386 2.01 that can be used with DOSBox-Staging

Microsoft mouse This is the mouse used in the config example. It supports up-to 2 mouse buttons.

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

Then during Windows SETUP, when asked what kind of pointing device you have, select the "Microsoft Bus or Serial Mouse" option.

---

# Printing

Printing is not currently supported. DOSBox-Staging does not emulate a printer, as such Windows 2.x cannot print. The usual "print to file" workaround available in later Windows versions also is not supported by this release.

---

# Known issues

## SETUP asks for an installation disk that is already present

Some versions of the Windows 2.x `SETUP` program have a bug where they cannot find files in the installation directory, even when all installation files have been copied to the hard disk.

For example, `SETUP` may ask for the Microsoft Windows Write and VM-Control Disk even though its files are already in `C:\INSTALL`.

**Workaround**
Exit the SETUP program and make the installation directory available as drive `A:`:

```bat
SUBST A C:\INSTALL
A:
SETUP
```

This will restart the SETUP program to continue the installation.

---

## Windows/386 reports "Unsupported DOS version"

When running Windows/386 from DOSBox Staging's built-in DOS environment, start Windows with:

```bat
WIN86.COM
```

Do not use:

```bat
WIN386.EXE
```

Windows/386 2.x can only run in 8086 compatibility mode in this emulated environment.

## Windows/386 starts, but its 386 features are unavailable

This is expected when using DOSBox Staging's built-in DOS environment.

Windows/386's 386-specific protected-mode features require a real DOS environment.

If you need actual 386 mode, boot a real DOS installation inside DOSBox Staging instead.

## Windows 2.1x cannot use the HMA

Windows 2.1x supports the High Memory Area (HMA).

When running from the DOSBox Staging shell, however, the HMA is already in use. DOSBox Staging does not support the `DOS=LOW` `CONFIG.SYS` option needed to make the HMA available to Windows 2.1x.

This limitation can be avoided by booting real DOS in DOSBox Staging.

## Windows/386 2.1x reports that the memory configuration has changed

Windows/386 2.1x may display a warning at startup saying that the memory configuration has been altered.

When running from the DOSBox Staging shell, you must confirm this warning each time by clicking OK.

---

# Running Windows 2.x from real DOS

The limitations described above apply specifically to running Windows 2.x from DOSBox Staging's built-in DOS environment.

It is also possible to boot a real DOS installation inside DOSBox Staging.

This is useful when you need:

* Windows/386's actual 386 protected-mode functionality.
* HMA support in Windows 2.1x.

Issues that you may encounter when running Windows 2.x from real DOS:

* Windows 2.x refuses to run under DOS 5.0 or later unless `SETVER` is used to report a compatible DOS version. When using DOS 5.0 or later, load `SETVER` before starting Windows 2.x.
* With DOS 5.0 or later, the DOS `HIMEM.SYS` driver normally occupies the HMA. To allow Windows 2.1x to use the HMA, add: `DOS=LOW` to `CONFIG.SYS`.

---

# Historical version information

* Windows/386 2.01 (1987-09-07) was an early Windows/386 release, specifically targeting the Compaq Deskpro 386.
* Windows 2.03 and Windows/386 2.03 (1987-11-16) adds additional drivers and support for IBM PC-Compatible systems. It also added support the the IBM PS/2 mouse.
* Windows/286 2.10 and Windows/386 2.10 (1988-05-27) adds HMA support through the bundled HIMEM.SYS driver.
* Windows/286 2.11 and Windows/386 2.11 (1989-03-13) included changes to memory management, AppleTalk support, and updated printer drivers intended to improve printing performance.

---

# Resources

* [Wikipedia: Windows 2.0](https://en.wikipedia.org/wiki/Windows_2.0)
* [Wikipedia: Windows 2.1x](https://en.wikipedia.org/wiki/Windows_2.1x)
* [BetaWiki: Windows 2.x](https://betawiki.net/wiki/Windows_2.x)
* [OS/2 Museum: Windows/386 2.01](https://www.os2museum.com/wp/windows386-2-01/)
* [Overview of Windows 1.x/2.x Applications](https://toastytech.com/guis/win2x.html)(Overview of Windows 1.x/2.x Applications)