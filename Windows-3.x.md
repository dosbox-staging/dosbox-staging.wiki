<details>
  <summary>Table of index (click to expand)</summary>

- [Introduction](#introduction)
- [Running Windows 3.1x in high resolutions](#running-windows-31x-in-high-resolutions)
- [Setting up native Windows networking](#setting-up-native-windows-networking)

</details>

---
# Introduction

Windows 3.x is a series of 16-bit operating environments produced by Microsoft for use on personal computers, released from 1990 to 1993.

The series began with Windows 3.0, which was first sold during May 1990 as a successor to Windows 2.x. Subsequent versions were released between 1992 and 1993, notably Windows 3.1, until the series was superseded by the Windows 9x series starting in 1995 with Windows 95.

The best version of Windows to run with DOSBox Staging is currently Windows for Workgroups 3.11 (as of version 0.78.0). DOSBox Staging versions prior to 0.78.0 did not support the networking feature of Windows for Workgroups 3.11 unless booted into a disk image.

[[Top]]

---
# Running Windows 3.1x in high resolutions

![Windows 3.11 running in high resolution mode.](https://anttipeltola.eu/pics/winhighres1.png)

****Please note: Windows 3.1x is restricted to addressing a maximum framebuffer size of 4 MB. This means maximum mode achieved will be 1600x1200 at 16-bit colours.****

First you need to download S3 Vision964 driver for Windows 3.1x from [this link](https://anttipeltola.eu/misc/964141B5.ZIP) (.ZIP).

Uncompress and copy the directory inside your DOSBox directory as C:\S3_964 for example.

Go into your Windows directory and type SETUP to run Windows setup program.

Use arrow keys to navigate to Display section and press ENTER to continue:

![Windows setup program main screen.](https://anttipeltola.eu/pics/winhighres2.png)

Scroll to the bottom of the the list with arrow keys, select Other and press ENTER:

![Windows setup program driver selection.](https://anttipeltola.eu/pics/winhighres3.png)

Type in the directory where you uncompressed the driver bundle and press ENTER to continue:

![Windows driver bundle directory selection.](https://anttipeltola.eu/pics/winhighres4.png)

Pick desired mode from the list using arrows keys and press ENTER to continue:

![Windows driver bundle S3 driver selection.](https://anttipeltola.eu/pics/winhighres5.png)

Now exit the Windows setup program by pressing ENTER to continue:

![Windows setup program main screen.](https://anttipeltola.eu/pics/winhighres6.png)

Type in the directory where you uncompressed the driver bundle. Files will be copied to Windows SYSTEM directory and Setup program will quit:

![Final Windows driver bundle directory selection.](https://anttipeltola.eu/pics/winhighres7.png)

Run Windows by typing `WIN`.

[[Top]]

---
# Setting up native Windows networking

Internet is full of advice how to set up native Windows 3.x networking so i won't touch it in general. This section only helps you along with the DOSBox Staging specific part.

You need to initialise and start your Windows networking subsystem first. It's not done automatically with Staging but there is a workaround for this.

First you need `DEVICE.COM` that is pulled from late DR-DOS that is available from [this link](https://anttipeltola.eu/misc/files/DEVICE.COM.zip) (.ZIP).

Make a directory for example `C:\CMDTOOLS` and extract `DEVICE.COM` there.

Create a `.BAT` file (eg. `NETSTART.BAT`) in `C:\CMDTOOLS` and copy/paste the following to it:

```ini
@ECHO OFF  
ECHO Starting Windows networking subsystem...  
DEVICE C:\WINDOWS\IFSHLP.SYS  
C:\WINDOWS\NET START  
```

Now you just have to run `NETSTART.BAT` to start the Windows networking subsystem and after that run Windows. Starting Windows networking subsystem automatically with `AUTOEXEC.BAT` may cause problems with games like Crusader: No Remorse for example.

[[Top]]

---

[Top]: Windows-3.x