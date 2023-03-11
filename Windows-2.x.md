<details>
  <summary>Table of index (click to expand)</summary>

- [Introduction](#introduction)
  - [Windows 2.01](#windows-201)
  - [Windows 2.03](#windows-203)
  - [Windows 2.1x](#windows-21x)
- [DOSBox Config](#dosbox-config)
- [Installation](#installation)
- [Printing](#printing)
- [Resources](#resources)

</details>

---
# Introduction
Windows 2.x is a successor to Windows 1.x. It introduced the following new features:

- Overlapping windows (Windows 1.x only supported tiled windows)
- Minimization and maximization of windows.
- Better keyboard shortcuts
- Improved shell design
- VGA graphics support
- EMS memory support

The naming convention of Windows 2.x can be confusing.

## Windows 2.01
Released on September 7, 1987 as **Windows/386 2.01**.
It was an early release, specific to the then-new Compaq Deskpro 386.

The /386 suffix meant it supports the protected mode of the 386 CPU, and allows DOS applications to run in "virtual 8086" mode.

To run this version in 386 mode in DOSBox, it is necessary to first boot **real DOS** in DOSBox.

From the DOSBox shell, it is only possible to run it in 8086 compatibility mode by starting it using the `win86.com` executable.
Trying to run the `win386.exe` executable from the DOSBox shell, will result in an "Error: Unsupported DOS version" message.

When running `SETUP` to install Windows/386 2.01, it is recommended to select the following options for use with DOSBox:
- Install to `C:\WIN386`
- Select "COMPAQ 80386-Based Personal computers"
- Select "VGA 640x480"
- Select a keyboard layout from the list
- Select "Microsoft Bus or Serial Mouse"
- Confirm selection with "No Change"
- Optionally configure a printer
- Select appropriate country settings

NOTE: The installer seems to have a bug, where even if all installation files are on the HDD in a folder, the installation will fail to find the files from the "Microsoft Windows Write and VM-Control Disk", and will ask for the disk to be inserted.
As such, make sure you have that disk mounted on A: before running `SETUP`, and point the installer to it when it asks for the disk.

## Windows 2.03
Release on November 16, 1987. The only Windows 2.x release **without** /286 or /386 suffix.

Adds more drivers, and supports the IBM PC and compatibles. This is the first Windows 2.x release to support PS/2 mice.
Does not utilize any 286 or 386 specific CPU features.

When running `SETUP` to install Windows 2.03, it is recommended to select the following options for use with DOSBox:
- Select "Install on a hard disk"
- Install to `C:\WINDOWS`
- Select "IBM Personal System/2 Model 50, 60 or 80"
- Select "IBM (or 100% compatible) VGA (Video Graphics Array)"
- Select a keyboard layout from the list
- Select "Microsoft Mouse connected to PS/2 Mouse Port" (or "IBM Personal Systems/2 Mouse")
- Confirm selection with "No Change"
- Optionally configure a printer
- Select appropriate country settings
- Select "Finish Setup"

## Windows 2.1x
Windows 2.10 was released on May 27, 1988 as two editions: **Windows/286 2.10** and **Windows/386 2.10**.
Support was added for HMA (High Memory Area), via the included HIMEM.SYS driver, which requires at least a 286 CPU.

Windows 2.11 was released on March 13, 1989 as two editions: **Windows/286 2.11** and **Windows/386 2.11**.
It contains some minor changes to memory management, AppleTalk support, and faster printing with updated printer drivers.

To run a /286 edition with the HMA support, or a /386 edition in 386 mode in DOSBox, it is necessary to first boot **real DOS** in DOSBox.

From the DOSBox shell, it is only possible to run them in 8086 compatibility mode by starting them using the `win86.com` executable.

Trying to run the /386 edition using the `win386.exe` executable from the DOSBox shell, will cause a hang on the Windows startup screen, with corrupted screen contents.

When running `SETUP` to install **Windows/286 2.1x**, it is recommended to select the following options:
- Select "Continue Setup"
- Install to `C:\WINDOWS`
- Select "IBM Personal System/2 Model 50, 60 or 80"
- Optionally adjust keyboard, otherwise confirm selection with "No Change"
- For running from the DOSBox shell, select "No extended memory"
- Optionally configure a printer
- Select appropriate country settings
- Select "Finish Setup"
- Select "No modification to AUTOEXEC.BAT"
- Select "Continue without running Memset"

When running `SETUP` to install **Windows/386 2.1x**, it is recommended to select the following options:
- Select "Continue Setup"
- Install to `C:\WIN386`
- Select "IBM Personal System/2 Model 80"
- Optionally adjust keyboard, otherwise confirm selection with "No Change"
- Optionally configure a printer
- Select appropriate country settings
- Select "No modification to AUTOEXEC.BAT"
- Select "Continue without running Memset"

NOTE: The /386 editions will complain on Windows startup from the DOSBox shell that the memory configuration has been altered.
The same will happen with the /286 edition if you selected to allow Windows to use extended memory during `SETUP`.
Simply select OK to continue. This is because it expects that the Windows provided `HIMEM.SYS` has been loaded to provide HMA for Windows.
On real DOS 5.0 or later this can be resolved when using the DOS provided HIMEM.SYS, and setting `DOS=LOW` in CONFIG.SYS, but this is not supported by the DOSBox shell.

[[Top]]

---
# DOSBox config
Here is an example dosbox config for use with Windows 2.x. Save this as `dosbox.conf` in the root of the directory where you will install Windows 2.x.
Make sure to adjust the mount path for the C: drive to a suitable location.

```ini
[dos]
ver=4.0
ems=false
xms=false
umb=false
expand_shell_variable=true

[dosbox]
memsize=16

[autoexec]
@ECHO OFF
MOUNT C /home/myuser/winroot
C:
IF EXIST C:\WINDOWS\WIN.COM GOTO WINDOWS
IF EXIST C:\WIN386\HIMEM.SYS GOTO WIN386
IF EXIST C:\WIN386\WIN86.COM GOTO WIN201
ECHO No Windows installation found
GOTO END

:WINDOWS
ECHO Starting Windows 2.x
SET PATH=%PATH%;C:\WINDOWS;
C:\WINDOWS\WIN.COM
GOTO END

:WIN201
ECHO Starting Windows/386 2.01 in 8086 mode with serial mouse
CONFIG -SET SERIAL SERIAL1=mouse
SET PATH=%PATH%;C:\WIN386
C:\WIN386\WIN86.COM
GOTO END

:WIN386
ECHO Starting Windows/386 2.1x in 8086 mode
SET PATH=%PATH%;C:\WIN386
C:\WIN386\WIN86.COM
GOTO END

:END
```

[[Top]]

---
# Installation
The installation steps provided are for installing Windows 2.x in a folder mount. It is also possible to boot real DOS in DOSBox and run Windows 2.x from there, but this is not covered by these instructions.

Start DOSBox with the above config file, and mount the DOSBox virtual C: drive to a folder:

e.g. to mount the current host directory (`.`) as the virtual DOSBox C: drive, and make it the current drive:

```bat
MOUNT C .
C:
```

Windows 2.x shipped on four to ten floppy disks, depending on edition and media type.
It is possible to mount them all and swap between them with the CTRL-F4 hot-key when prompted by the Windows installer to swap the disk.
But this is a laborious process, and DOSBox provides no feedback that the disk has been swapped or which disk is the current one (other then looking at the LOG output).

If you want to use this process, it is recommended to use high-density media types such as 1.2MB disk images.

e.g., when using a 4 disk version (1.2MB media type):

```bat
IMGMOUNT A DISK01.IMG DISK02.IMG DISK03.IMG DISK04.IMG
A:
SETUP
```

Another way is to extract the contents of all the disk images and place it in a single folder, such as `INSTALL`.
This is also useful if in the future you ever need to re-install Windows 2.x.
You can use any program that can open the disk image files to extract them, including DOSBox itself!

e.g., from DOSBox when using a 4 disk version (1.2MB media type):

```bat
MKDIR INSTALL
IMGMOUNT -T FLOPPY A DISK01.IMG
COPY A:\*.* C:\INSTALL
IMGMOUNT -U A
IMGMOUNT -T FLOPPY A DISK02.IMG
COPY A:\*.* C:\INSTALL
IMGMOUNT -U A
IMGMOUNT -T FLOPPY A DISK03.IMG
COPY A:\*.* C:\INSTALL
IMGMOUNT -U A
IMGMOUNT -T FLOPPY A DISK04.IMG
COPY A:\*.* C:\INSTALL
IMGMOUNT -U A
```
What you are doing here, in order is
1. create an `INSTALL` directory
2. mount a floppy disk image on the DOSBox virtual A: drive
3. copy the contents of the floppy disk to the `INSTALL` folder
4. unmount the floppy disk
5. repeat steps 2-4 until all disks have been copied.

After this, you can start the Windows installation simply from the `C:\INSTALL` folder, and the installer will not prompt for disk changes.

```bat
CD INSTALL
SETUP
```

[[Top]]

---
# Printing
DOSBox-Staging has no support for emulating a printer, or even for emulating a parallel printer port.
As such you cannot print directly from Windows 2.x to a real printer.

Also the work-around available in later Windows versions to print to a file does not appear to be supported by Windows 2.x.

[[Top]]

---

# Resources
- https://en.wikipedia.org/wiki/Windows_2.0
- https://en.wikipedia.org/wiki/Windows_2.1x
- https://betawiki.net/wiki/Windows_2.x
- https://www.os2museum.com/wp/windows386-2-01/
- https://toastytech.com/guis/win1x2x.html

[[Top]]

[Top]: Windows-2.x
