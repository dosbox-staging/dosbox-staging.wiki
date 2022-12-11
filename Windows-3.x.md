<details>
  <summary>Table of index (click to expand)</summary>

- [Introduction](#introduction)
- [Running Windows 3.1x in high resolutions](#running-windows-31x-in-high-resolutions)
- [Improved Windows 3.1x mouse driver](#improved-windows-31x-mouse-driver)
- [Setting up native Windows networking](#setting-up-native-windows-networking)
- [Localization and Windows 3.1x](#localization-and-windows-31x)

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

****Please note: Windows 3.1x is restricted to addressing a maximum framebuffer size of 4 MB. This means maximum mode achieved will be 1600x1200 at 16-bit colors. Some old Windows software malfunctions when too much colors are available, it is generally a good idea to stick to at most 64K colors.****

First you need to make sure the DOSBox Staging is configured for emulating the S3 graphics adapter - the configuration file should contain:

```ini
[dosbox]
machine  = svga_s3
vmemsize = 4
```

Do not set `vmemsize` above 4, or else the Windows driver will malfunction.

Download S3 Vision964 driver for Windows 3.1x from [this link](https://anttipeltola.eu/misc/964141B5.ZIP) (.ZIP).

Uncompress and copy the directory inside your DOSBox directory as `C:\S3_964` for example.

If you are using a localized version of Windows, check the [Driver installation overriding fonts](#driver-installation-overriding-fonts) chapter now.

Go into your Windows directory and type SETUP to run Windows setup program.

Use arrow keys to navigate to Display section and press ENTER to continue:

![Windows setup program main screen.](https://user-images.githubusercontent.com/48332137/205486047-ef18080b-edb0-4b57-afc1-fae9db409d97.png)

Scroll to the bottom of the the list with arrow keys, select Other and press ENTER:

![Windows setup program driver selection.](https://user-images.githubusercontent.com/48332137/205486062-31c32a75-9304-470c-82ad-830a3c740823.png)

Type in the directory where you uncompressed the driver bundle and press ENTER to continue:

![Windows driver bundle directory selection.](https://user-images.githubusercontent.com/48332137/205486068-452beae5-968c-4e67-9f12-05d3aca27862.png)

Pick desired mode from the list using arrows keys and press ENTER to continue:

![Windows driver bundle display mode selection.](https://user-images.githubusercontent.com/48332137/205486077-80145c5e-940f-472d-8103-8025f523fdaa.png)

Now complete the installation and exit the Windows setup program by pressing ENTER:

![Windows setup program final confirmation.](https://user-images.githubusercontent.com/48332137/205486084-9221937e-017b-475b-a38f-5c33b83b780a.png)

Run Windows by typing `WIN`.

[[Top]]

---
# Improved Windows 3.1x mouse driver

**Note: full support of this driver is implemented from DOSBox Staging 0.80.0-alpha onward.**

Mouse drivers bundled with Windows have some disadvantages:
- they don't play well with seamless mouse capture settings
- they don't support mouse wheel

Both problems can be addressed by installing a 3rd party mouse driver - it is recommended to use the one from VBADOS package by **@javispedro**. The guide was written using release 0.63 of the driver, but is likely to stay relevant for future versions. It assumes DOS is NOT booted from a disk image, so that DOSBox Staging built-in DOS mouse driver is available and there is no need to use a dedicated DOS driver from the package.

First you need to download VBADOS mouse driver (ZIP archive) from [the project home page](https://git.javispedro.com/cgit/vbados.git/about/).

Uncompress and copy the directory inside your DOSBox directory as `C:\VBADOS` for example.

Go into your Windows directory and type SETUP to run Windows setup program.

Use arrow keys to navigate to Mouse section and press ENTER to continue:

![Windows setup program driver selection.](https://user-images.githubusercontent.com/48332137/205484554-ca3609e2-dc00-44c8-8833-df0a9419453a.png)

Scroll to the bottom of the the list with arrow keys, select Other and press ENTER:

![Windows driver bundle directory selection.](https://user-images.githubusercontent.com/48332137/205484559-6ff49106-24ab-4174-ad60-36bd9f97b761.png)

Type in the directory where you uncompressed the driver bundle and press ENTER to continue:

![Windows driver bundle directory selection.](https://user-images.githubusercontent.com/48332137/205484563-b3a80d7b-cdf8-4097-bf25-94d3447035d0.png)

Pick the driver from the list using arrows keys and press ENTER to continue:

![Windows driver bundle mouse driver selection.](https://user-images.githubusercontent.com/48332137/205484567-43775890-2bb5-49c4-bedb-d574805b038b.png)

Now complete the installation and exit the Windows setup program by pressing ENTER:

![Windows setup program final confirmation.](https://user-images.githubusercontent.com/48332137/205484573-4696d3ac-5a76-42ae-bef6-2b6ecd866209.png)

Run Windows by typing `WIN`.

[[Top]]

---
# Setting up native Windows networking

Internet is full of advice how to set up native Windows 3.x networking so we won't touch it in general. This section only helps you along with the DOSBox Staging specific part.

You need to initialize and start your Windows networking subsystem first. It's not done automatically with Staging but there is a workaround for this.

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
# Localization and Windows 3.1x

## Code page mismatch

Sometimes you might want to use DOSBox Staging using a different code page than expected by your version of Windows. It might cause issues with the installer:

![Windows installer complaining about code page mismatch.](https://user-images.githubusercontent.com/48332137/206916827-042e8e97-7f7e-49f3-ada4-783ede92d8c6.png)

In such case, you can use the `KEYB` command to set the proper code page before running the installer, for example:

```
keyb us 437
```

You can find the list of supported keyboard layout and code pages in the documentation:
- [list of code pages](https://github.com/dosbox-staging/dosbox-staging/blob/main/contrib/resources/freedos-cpi/DOC/CODEPAGE.TXT)
- [list of keyboard layouts](https://github.com/dosbox-staging/dosbox-staging/blob/main/contrib/resources/freedos-keyboard/DOC/LAYOUTS.TXT)

Another possible issue (often happens in localized Windows versions, Windows for Central and Eastern Europe, and possibly others) is Windows trying to upgrade the DOS to add support for missing code page:

![Windows trying to add support for missing code page.](https://user-images.githubusercontent.com/48332137/206917358-0a6c1821-5c02-4021-9d08-979c7aafb9d3.png)

Do not allow this to proceed, it won't work correctly with DOSBox Staging built-in DOS. Click the Exit button (or whatever it is called in your localized version), afterwards remove this tool from the StartUp (might have different name in localized Windows) group:

![Removal of unnecessary tool from the StartUp group.](https://user-images.githubusercontent.com/48332137/206917477-cbac693f-5052-437b-a34c-198a274ff9d5.png)

## Driver installation overriding fonts

Graphics card driver installation often overrides Windows fonts and startup logo, leading to issues with localized Windows versions:

![Polish Windows with font issue after driver installation.](https://user-images.githubusercontent.com/48332137/206917917-fd429e0b-fae9-48d0-9cf0-128095dd9098.png)

The easiest workaround is to backup all the `*.FON`, `VGALOGO.LGO` and `VGALOGO.RLE` files from the `C:\WINDOWS\SYSTEM` directory before attempting to install the driver and restore them afterwards.

[[Top]]

---

[Top]: Windows-3.x