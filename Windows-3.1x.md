<details>
  <summary>Table of index (click to expand)</summary>

- [Introduction](#introduction)
- [Installation](#installation)
  - [Windows Updates](#windows-updates)
  - [Windows Add-ons](#windows-add-ons)
- Drivers (recommended)
  - [Display](#display)
  - [Sound](#sound)
- Drivers (optional)
  - [Gravis UltraSound](#gravis-ultraSound)
  - [MIDI](#midi)
  - [Mouse](#mouse)
- [Gaming](#gaming)
  - [CD Audio](#cd-audio)
  - [Config file](#config-file)
  - [`RUNEXIT.EXE`](#runexitexe)
  - Gaming issues
    - [Game doesn't install](#game-doesnt-install)
    - [Game doesn't run/error 21](#game-doesnt-runerror-21)
    - [No sound](#no-sound)
- Networking
  - [Native IP networking setup](#native-ip-networking-setup)
- [Printing](#printing)
  - [Printer Installation](#printer-installation)
  - [Adobe PostScript 3 printer driver](#adobe-postscript-3-printer-driver)
  - [Print from applications](#print-from-applications)
- Issues
  - [Blurry screen/fonts](#blurry-screenfonts)
  - [Code page](#code-page)
  - [Fonts](#fonts)
  - [`SHARE.EXE not loaded`](#shareexe-not-loaded) (no longer an issue from 0.82 onward)
  - [MS-DOS Prompt has green background](#ms-dos-prompt-has-green-background)

</details>

---
# Introduction

Windows 3.1x is part of a series of 16-bit operating environments produced by Microsoft for use on personal computers, released from April 6 1992 to November 8 1993. Like its predecessors, the Windows 3.1 series ran as a shell on top of MS-DOS, although it does not include the MS-DOS executive shell. Codenamed Janus, Windows 3.1 introduced the TrueType font system as a competitor to Adobe Type Manager. Its multimedia was also expanded, and screensavers were introduced, alongside new software such as Windows Media Player and Sound Recorder. File Manager and Control Panel received tweaks, while Windows 3.1 also saw the introduction of Windows Registry and add-ons. Windows 3.1 remains a 16-bit operating environment, although it can run more RAM. -- [[Wikipedia](https://en.wikipedia.org/wiki/Windows_3.1x)]

The recommended version of Windows to run with DOSBox Staging is **Windows for Workgroups 3.11** (WFW3.11 in short). This version includes all applications and drivers required for business or gaming purposes. 

**Note**: DOSBox Staging versions prior to **0.78.0** do not support networking features of Windows for Workgroups 3.11 unless booted into a disk image.

Additionally, DOSBox Staging supports FAT16 images **only**. Win9x and FAT32 images are [out of scope](https://www.dosbox-staging.org/about/#non-goals) and unsupported respectively.

[[Top]]

---
# Installation

Installing Windows 3.1 is a quick and easy task nowadays. It was definitely not the case back when the Operating System came out. There are plenty of excellent guides online to proceed with a clean installation (e.g., from [DOSBox-X] and [Dominus']). Therefore we will not reinvent the wheel and assume the reader followed the naming conventions and directories structure described in [Get Started].

The most important is to keep Windows in its own folder to not mix things up with your other existing DOS environment. It will be much easier to reinstall the OS should something go wrong (disclaimer: it will).

* Let's create the directory `win31` next to `games`, `isos`, `maps`, etc.

![staging win31 env]

* Inside that `win31` folder, let's create two additional directories: `INSTALL` and `DRIVERS`. Then extract all files from the Windows 3.1 installation floppies/CD into `INSTALL` (it's safe to overwrite any files). Follow the example provided by the [Windows 3.0 section] if you are unsure. Obviously `DRIVERS` will contain the display and sound drivers as well as any required applications for running your softwares (eg. Video For Windows, WinG, Win32S, etc).

| `win31` folder  | `DRIVERS` folder  |
| :---: | :---: |
| ![win31-folder] | ![DRIVERS-folder] |

**Note**: ~`FAKESHARE.COM`~ (no longer needed from 0.82.0 onward), `RUNEXIT.EXE` and `RUNEXITW.EXE` (detailed below in this guide) can also be moved to your [`U:` drive].

* Create a `+win31.conf` file to your DOS environment, open it with a text editor and copy/paste the following lines:

<details>
  <summary>Click to expand</summary>

```ini
[cpu]
cycles = max

[autoexec]
mount -u c
mount c /home/user/dosdata/win31
SET PATH=%PATH%;C:\WINDOWS;
C:
```
</details>

The `cycles = max` parameter is there to ensure a quick installation. Then we check the `C:` drive has _not_ been mounted already and we mount `win31` as `C:`. Remember that any other parameters will be applied based on your global config file ([dosbox-staging.conf]).

* Run `+win31.conf`:

```console
$ ./home/user/dosbin/dosbox -conf /home/user/dosdata/+win31.conf
```

* At the `C:\>` prompt, type:

```console
C:\>cd install
C:\INSTALL\>setup
```

**Note**: on some international versions, you must run `install` instead of `setup`.

![winsetup]

The default settings are just fine yet make sure the installation directory is `C:\WINDOWS`, that's the most important part. Once the installation is complete click on **Return to DOS** and quit DOSBox Staging either by typing `EXIT` at the prompt or by pressing `Ctrl+F9`.

* Edit `+win31.conf` to delete the line with `cycles = max`. Also let's enable [MIDI] (assuming a SoundFont has been set in your global config file). Any other parameters from your global config file ([dosbox-staging.conf]) will be applied.

<details>
  <summary>Click to expand</summary>

```ini
[midi]
mpu401     = intelligent
mididevice = fluidsynth

[autoexec]
mount -u c
mount c /home/user/dosdata/win31
SET PATH=%PATH%;C:\WINDOWS;
WIN
EXIT
```
</details>

* Run `+win31.conf` again to see Windows 3.1 in all its glory.

![win31-desktop]

**Pro-tip**: you can add `:` after the `WIN` command (e.g., `WIN :`). **This will not display the Windows logo on startup, speeding things up a bit.**

[[Top]]

## Windows Updates

The following official updates are recommended:

- Q85557: updated File Manager for Windows for Workgroups 3.11, fixes Year 2000 problem
- Q109561 (`WG0974.EXE`): corrects occasional problem with keyboard not responding on Windows for Workgroups 3.11 (**no longer needed from DOSBox Staging 0.81.0-alpha onward**)
- Q123087 (`WW1116.EXE`): OLE version 2.03
- Q124345 (`WW1138.EXE`): bugfixed Calculator for Windows 3.1x

[[Top]]

## Windows Add-ons

A subset of applications and games for Windows 3.1 require one or more of the following add-ons. Programs that require these add-ons, typically bundle them, but those bundled versions are often outdated. As such it is recommended to install them yourself. The latest versions compatible with Windows 3.1 are listed below.

Search for the files online, they are easy to find (also in your preferred locale/language).

- Apple QuickTime **2.1.2**: video playback software and codecs.
- Video for Windows **1.1e** (`VFW11E.ZIP` file): video playback software and codecs.
- Win32s **1.30c** (`WIN32S.ZIP` file): allows for running 32-bit applications, includes FreeCell.
- WinG API **1.0** (`WING.ZIP` file): API required by many games and some applications.

The following third-party applications may also be needed in certain cases:

- Adobe Acrobat Reader **3.01**: to read PDF files (often games include a manual in that format on the disk).
- Windows for Workgroups Accessory Files (`WFWADD.EXE` file): some legacy accessories, includes Reversi.
- Adobe Type Manager **3.02** (ATM): Adobe PostScript Type 1 Font manager
- Intel INDEO **4.1** : Audio and video codecs needed by some programs

[[Top]]

---
# Drivers (recommended)

## Display

Windows 3.1 is restricted to addressing a maximum framebuffer size of 4 MB. This means the maximum mode that can be achieved will be _1600x1200 at 16-bit colors_. Some old Windows software malfunctions when too much colors are available, it is generally a good idea to stick to at most 64K colors. For gaming it is even safer to stick to 256 colors.

These instructions rely on the **S3 Vision 964** driver. It works fine with the S3 Trio64 card emulated by DOSBox Staging and with most Windows software. It also exposes all the graphics modes up to 1600x1200 at 16-bit colors.

First ensure DOSBox Staging is configured for emulating the S3 graphics adapter. Check your global config file ([dosbox-staging.conf]):

```ini
[dosbox]
machine  = svga_s3
vmemsize = 4
```

**Note #1**: do not set `vmemsize` above `4`, or else the Windows driver will malfunction. If you have no intention of running Windows at a high resolution it's fine to ignore the `vmemsize` parameter.

**Note #2**: same steps can be performed from Windows. Yet it's recommended to proceed as per below. Otherwise there will be trouble especially on a localized version of Windows as explained in the [fonts] section.

* Download [S3 Vision 964 v1.41B5] driver.
* Uncompress and copy all files to your `DRIVERS` directory under `C:\DRIVERS\S3_964` for instance.
* If you are already under Windows 3.1, close it by pressing `Alt+F4`. 
* At the DOS `C:\>` prompt go to `C:\WINDOWS` and type `SETUP` (or `INSTALL`) to run the Windows setup program.
* Use arrow keys to navigate to `Display` section and press `ENTER` to continue:

![Winsetup main screen]

* Scroll to the bottom of the the list with the arrow keys, select `Other` and press `ENTER`:

![Winsetup driver selection]

* Type in the directory where you uncompressed the S3 driver and press `ENTER` to continue:

![Winsetup driver directory]

* Pick a mode using arrows keys and press `ENTER` (**640x480 at 256 colors is a safe bet**):

![Winsetup driver display selection]

* Complete the installation and exit the Windows setup program by pressing `ENTER`:

![Winsetup final confirmation]

* Run Windows by typing `WIN`. Notice the title bars are now sky blue:

![win31-desktop-s3]

* Windows 3.1 running at 1600x1200 in 64k colors (SF: Small Fonts, LF: Large Fonts):

![win31-hires]

[[Top]]

---
## Sound

First of all, make sure DOSBox Staging is configured for Sound Blaster 16. Check your global config file ([dosbox-staging.conf]):

```ini
[sblaster]
sbtype = sb16
```

There is an incredible amount of Sound Blaster 16 drivers available. We recommend users to get the following Windows 3.1 [Sound Blaster 16 driver] ([SB16 driver mirror]) which is 3MB and comes with the following ID: `S16-31STD-1-US (Revision 2)`. This is the basic and **recommended** SB16 driver in English. 

There is an updated multi-language version which can be installed from Windows 3.1 directly referenced as [Sound Blaster 16/32/A64/A64G/A64G2] roughly 350MB in size. Yet go with the recommended version above if you are unsure.

* Create a `SB16` folder inside the `DRIVERS` directory and copy all files to it.
* If you are already under Windows 3.1, close it by pressing `Alt+F4`. 
* At the DOS `C:\>` prompt go to `C:\DRIVERS\SB16` and type `INSTALL` to start the driver setup program.
* Press `ENTER` to continue:

![SB16 install welcome]

* This guide shows step-by-step installation in _Full Installation_ mode:

![SB16 install mode]

* Press `ENTER` (check the Windows directory is correct):

![SB16 install dir]

* DOSBox Staging' default setting for Sound Blaster is **IRQ 7** (not 5) - select the interrupt setting using arrow keys and press `ENTER`:

![SB16 install settings]

* Select `7`, press `ENTER`:

![SB16 install IRQ]

* If everything is correct, press `ENTER`:

![SB16 install good settings]

* Installer will copy the files and adjust configuration files. At some point you should be asked about a `MIDIMAP.CFG` file. If you are unsure, select `Backup` otherwise go with `Proceed`:

![SB16 install overwrite]

* Press `ENTER` at the Summary screen:

![SB16 install summary]

* No need to restart DOSBox Staging at this point. Start Windows by typing `WIN`. If all goes well you should hear the startup sound:

![Program Manager after SB16 install]

* Test the SB16 MIDI playback with the Media Player application:

![Program Manager showing Media Player]

* Try `C:\WINDOWS\CANYON.MID`:

![Media Player showing CANYON.MID]

### Final notes

The setup creates the `CONFIG.SYS` and `AUTOEXEC.BAT` files. They are not needed. Therefore it is safe to remove them (altogether with any other `*.B~K` files the installer also created). Or you can move them to another backup/storage location to keep the installation clean.


[[Top]]

---
# Drivers (optional)

## Gravis UltraSound

If you prefer Gravis Ultrasound, it is also possible to use it with Windows 3.1. Yet to prevent any detection issues, it is **best to disable the Sound Blaster** card, at least for the duration of the driver setup.

Make sure DOSBox Staging is _not_ configured for emulating any Sound Blaster card. Check your global config file ([dosbox-staging.conf]):

```ini
[sblaster]
sbtype  = none
oplmode = none
```

* Enable Gravis UltraSound emulation (disabled by default):

```ini
[gus]
gus = true
```

* Download the [Gravis UltraSound driver for Windows 3.1] (4.11).
* Uncompress and copy all the files inside your `DRIVERS` directory as `C:\DRIVERS\GUS` for instance.
* If you are already under Windows 3.1, close it by pressing `Alt+F4`. 
* At the DOS `C:\>` prompt go to the driver directory and type `INSTALL` to run the driver setup program.
* Press `ENTER` to continue:

![GUS driver install]

* Select drive (should match `ultradir` value from the `[gus]` section), press `ENTER` to continue:

![GUS install disc]

* Make sure the directory is the same as `ultradir`, press `ENTER`:

![GUS install dir]

Select `Custom Setup`, press `ENTER`:

![GUS install type]

* Press `ENTER` to continue:

![GUS card search]

* Change `gusirq` (default **5**) and `gusdma` (default **3**) according to the values of your global config file ([dosbox-staging.conf]). Then press `Test and Continue`:

![GUS install params]

* Installer performs a test. It should succeed. Press `ENTER`:

![GUS install success]

* Press `ENTER` to proceed with the final test:

![GUS installer final]

* In case of an _NMI failure_, choose `Ignore`:

![GUS install NMI failure]

* Confirm you want to ignore the warning:

![GUS install warning]

* Adjust Windows directory if needed, select `Update`:

![GUS install Windir]

* Select `No` to skip the joystick setup:

![GUS install joystick]

* Press `Update` again:

![GUS install config]

* Select `Return to DOS`:

![GUS install finish]

* Next time you run Windows, you should hear a startup sound. 
* Confirm creation of the Program Group (select `Yes`):

![GUS first Windows startup]

* The Gravis UltraSound Group is now available:

![GUS Program Manager group]

* Go to the `Control Panel`:

![GUS Program Manager Control Panel]

* Double-click `MIDI Mapper`:

![GUS Control Panel MIDI]

* Select `Ultra 1024K`:

![GUS MIDI Ultra 1024K]

* Test your setup by playing `CANYON.MID` from your Windows directory via the Media Player:

![Media Player showing CANYON.MID]

### Final notes

The installer creates a `AUTOEXEC.BAT` file at the root of `C:`. It is not necessary and can be safely removed. Yet the `@C:\ULTRASND\ULTRINIT.EXE -dj` line might be needed by DOS games. If so simply add the line to the `[autoexec]` section of your configuration file.

If you intend to use Sound Blaster and Gravis UltraSound cards at the same time, you might encounter problems with `ULTRINIT.EXE` unable to locate the card. If this happens, search for `ultrinit226a.zip`, and use the older `ULTRINIT.EXE` from that archive.

[[Top]]

---
## MIDI

For improved MIDI output, first setup a FluidSynth compatible SoundFont or enable MT-32 (refer to the [MIDI] section). Both General MIDI and MT-32 are supported. Once done, you have to configure Windows to use it instead of OPL3 MIDI synthesis. To do so, follow these simple steps.

* Open the **Control Panel**:

![MIDI Program Manager Control Panel]

* Double-click the **MIDI Mapper**:

![MIDI Control Panel MIDI Mapper]

* Select **SB16 All MIDI** (assuming Sound Blaster 16 has been previously installed):

![MIDI Mapper showing SB16 All MIDI]

* Test the setup by playing `C:\WINDOWS\CANYON.MID` with Media Player.

![Media Player showing CANYON.MID]

[[Top]]

---
## Mouse 

For the best results and the best overall compatibility with games, just use the default PS/2 mouse driver Windows sets up by default. This will give you the smoothest movement (the serial mouse options result in a much jerkier movement). It's recommended to prevent host OS level mouse acceleration to be applied on top of the Windows 3.x level acceleration with the below config setting: 

```ini
[mouse]
mouse_raw_input = on
```

You might also need to set the mouse speed to lower than the default or to the minimum setting in **Main / Control Panel / Mouse**.

Alternative mouse drivers are available, allowing for seamless mouse integration in Windows 3.1x:
- [VirtualBox mouse driver by @javispedro](https://git.javispedro.com/cgit/vbmouse.git/about/) - seems to be stable, but not much testing was done
- [VBADOS package by @javispedro](https://git.javispedro.com/cgit/vbados.git/about/) - supports mouse wheel, but the DOSBox Staging is not 100% compatible with this driver yet, in particular the mouse will stop working once the DOS command prompt window is opened; this can be mitigated by using the supplied `VBMOUSE.EXE` driver
- [VMware mouse driver by @NattyNarwhal](https://github.com/NattyNarwhal/vmwmouse) - works, but it is not recommended at this moment due to instabilities

It is also possible to use the [A4 Tech 3D Mouse driver](https://archive.org/details/a4tmousedriver) (_iWheelWorks_ software version 7.0) with either serial wheel mouse emulation or the _IntelliMouse Explorer_ PS/2 mouse emulation. The driver currently allows to use the wheel and up to 3 buttons, but - again - not much testing was done yet. The _4D Mouse_ drivers do not work at this moment.


[[Top]]

---
# Gaming

Even if there are not that many [games for Windows 3.1] compared to the gigantic MS-DOS library, some still deserve a look though like Bad Mojo, Bermuda Syndrome, Daedalus Encounter or Indiana Jones Desktop Adventures to name a few. Configuring games to run on Windows 3.1 is no difficult task. It just requires patience and some extra software. 

**This section assumes you have installed the S3 and SB16 recommended drivers as well as all extensions as described in the sections above.**

Most games will run only with a display of **640x480 at 256 colors**. Therefore let's stick to those values unless a game states otherwise.

**Note**: before going any further, it is recommended to backup your current Windows directory so that you will not have to go through the same installation process over again should something go wrong.

---
## CD Audio

A few games come with a CD Audio soundtrack (eg. Donald in Cold Shadow). You have to install a specific driver included with Windows to listen to Redbook audio.

* Launch `Control Panel`
* Open `Drivers`
* Click `Add`, and select `[MCI] CD Audio`
* Type the path to your Windows 3.1 installation disks (e.g., `C:\INSTALL`)
* You get a confirmation notice:

```
Redbook CD Audio Configuration
One CDROM drive was detected. Installation is complete
``` 
[[Top]]

## Config file

There is a way to launch a game straight on Windows start and exit to DOS as soon as that game quits. This is especially convenient if you do rely on a front-end to run your games. The following `<mygame.conf>` config file should cover most cases. As usual any other parameters will be sourced from your global config file ([dosbox-staging.conf]).

```ini
[cpu]
cputype = pentium
cycles  = 30000

[mouse]
mouse_raw_input = on

[midi]
mpu401     = intelligent
mididevice = fluidsynth

[autoexec]
mount -u c
mount c /home/user/dosdata/win31
mount d /home/user/dosdata/games -freesize 1024
imgmount e /home/user/dosdata/isos/game/<mygame>.cue -t cdrom
SET PATH=%PATH%;C:\WINDOWS;
WIN : C:\RUNEXIT.EXE D:\PATH\TO\GAME.EXE
EXIT
```

All you need is to run this config file. Windows should start and all your various drives mounted as requested. Proceed with installing your game by heading to the `File Manager` then click on your CD drive (`E:` in our example) and double-click on the installation program typically `setup.exe`. Once installation completed, close Windows. Edit your `<mygame.conf>` file to point to the game's executable. Next time you run `<mygame.conf>` Windows will start and launch the game immediately without any input from you.

### Config file explained

`cputype = pentium` will ensure most games do launch. Without this parameter some games will throw a typical `error: 21` or will not run at all.

`cycles = 35000` sets the approximate speed of a slow Pentium. Windows 3.x works best on fast 486 or slower Pentium CPUs, so 25000 to 50000 cycles is the recommended period-accurate range.

`mouse_raw_input = on` ensures that host OS level mouse acceleration is not applied on top of the Windows 3.x level mouse acceleration.

The two lines under `[midi]` ensures General MIDI is enabled and it is assumed you set a SoundFont in your global conf file (check the [MIDI] section). If you don't plan to rely on MIDI at all, you can safely remove those lines.

The `[autoexec]` section will _unmount_ any previously mounted `C:` drive (if any). Then mount your separate Windows directory as `C:` drive. Your games directory will be mounted as `D:` and any CD-ROM as the `E:` drive.

Then we have to add specific paths so that Windows knows where to look for some executables or system files. The last line is the most important as it basically tells Windows to run `C:\RUNEXIT.EXE` which will in turn launch your game's executable. 

One can also notice the `:` after the `WIN` command. **This will prevent the Windows logo to show on startup, speeding things up a bit.**

[[Top]]

## `RUNEXIT.EXE`

Steven Henk Don created an excellent tool for Windows 3.x called [`RUNEXIT.EXE`]. This utility is intended to run a single application and immediately closes down Windows after that application quits. It even accepts parameters. Therefore the following line starts Windows, which in turn starts `RUNEXIT.EXE`, which then runs `GAME.EXE` in the directory `D:\PATH\TO`. After the game exits, `RUNEXIT.EXE` shuts down Windows, returning to the DOS Prompt.

```ini
WIN : C:\RUNEXIT.EXE D:\PATH\TO\GAME.EXE
```

**Note**: even if `RUNEXIT.EXE` will work most of the time, a few games will not close Windows on quit. There is a fork allowing such games to close Windows on exit called [`RUNEXITW.EXE`].

It is recommended to download the binary and save it next to your Windows directory or to your [`U:` drive].

[[Top]]

---
## Gaming issues

### Game doesn't install (**no longer an issue from 0.82 onward**)

While running installation process for the first time, some games will complain that `SHARE.EXE is not loaded`. There is a known workaround detailed in the [`SHARE.EXE not loaded`] section below that _may or may not work_.

### Game doesn't run/error 21

Make sure to set `cputype = pentium` in your config file. Indeed without this parameter some games will throw a typical `error: 21` or simply nothing happens when you double-click the game's executable. [[Reference](https://github.com/dosbox-staging/dosbox-staging/issues/312)]

### No sound

You get an error window claiming `WaveOut failed` or something about `no digital driver available` despite having properly configured your soundcard:

![waveout failed]

**Workaround**: disable any Windows Startup sound.

* Launch `Control Panel`
* Double-click `Sound`
* Find `Windows Startup` from the list on the left
* Click on it once and select `<none>` on the right
* Close with `OK`

[[Top]]

---
# Networking

## Native IP networking setup

Here is a [basic guide] for setting up native IP networking in Windows for Workgroups 3.11. For you this basic guide will be easier as Windows for Workgroups 3.11 ships with drivers for NE2000 compatible network cards. The correct network card driver to use is `NE2000 Compatible [NDIS2/NDIS3]`.

With Windows for Workgroups 3.11 you can use 32-bit networking so it supports IP networking with Microsoft provided stack codenamed Wolverine that can be downloaded from [WinWorld].

You need to initialize and start your Windows networking subsystem first. It's not done automatically with DOSBox Staging but there is a workaround for this.

* First you need [`DEVICE.COM`] that is pulled from late DR-DOS (.ZIP).
* Make a directory for example `C:\CMDTOOLS` and extract `DEVICE.COM` there.
* Create a `.BAT` file (eg. `NETSTART.BAT`) in `C:\CMDTOOLS` and copy-paste the following lines:

```ini
@ECHO OFF  
ECHO Starting Windows networking subsystem...  
DEVICE C:\WINDOWS\IFSHLP.SYS  
C:\WINDOWS\NET START  
```

Simply run `NETSTART.BAT` to start the Windows networking subsystem and after that run Windows. Starting Windows networking subsystem automatically with `[autoexec]` or `AUTOEXEC.BAT` may cause problems with games like **Crusader: No Remorse** for instance.

[[Top]]

---
# Printing

DOSBox Staging has no support for emulating a printer, or even for emulating a parallel printer port. As such you cannot print directly from Windows 3.1 to a real printer.

But here is a workaround. Let's use the ability of Windows 3.1 to print to a file, which can then be opened on the host with an application that can handle PostScript files, for printing or saving as PDF.

**Note**: This guide uses the `QMS ColorScript 100`, which is a 300dpi colour PostScript Level 2 printer supporting typical A4 and US Letter output formats. Other PostScript printer driver options should also work but have not been tested.

## Printer Installation

### During Windows installation

* During Windows `SETUP`, when asked to setup a printer, you can select the `QMS ColorScript 100` and click `Install`.

![print krnl386000]

* When asked about the port, select the `FILE:` option, and click `Install`.

![print krnl386001]

**Note**: Windows may default to US Letter paper size, a different default paper size can be set after installation.

### After Windows installation

Alternatively a printer can be configured after Windows is installed by launching `Control Panel`. 

* Double-click `Printers` icon. In the list of printers, select the `QMS ColorScript 100` and click the `Install...` button.

![print install]

* If prompted for a Windows setup disk, type in the location where you unpacked the Windows 3.1 installation disks (eg. `C:\INSTALL`).

* Make sure the newly installed printer is highlighted, and press the `Connect...` button. From the `Ports` list, select `FILE:` and press `OK`.

![print port setup]

* Optionally, press the `Setup...` button to change the default paper size.

![print paper select]

* Close any dialog boxes by pressing `OK` until you get back to the `Control Panel`.

## Adobe PostScript 3 printer driver

Adobe provided PostScript 3 support in 1997 with PostScript Printer Driver AdobePS 3.1.2 for Windows 3.1 on their website for download. PostScript is still used as a high-end printing solution on macOS, Windows and more generally on Unix.

This driver is superior to Windows 3.1x generic PostScript Level 2 driver by offering impeccable pathway to PDF via `LanguageLevel 3` support and offers a wide selection of features and capabilities when used with Adobe Acrobat 9.0 PPD:

![adobeps3printmenu]

Download: [PostScript Printer Driver AdobePS 3.1.2 for Windows 3.1]

Download: [Adobe Acrobat 9.0 PPD]

[PostScript - Wikipedia](https://en.wikipedia.org/wiki/PostScript)

[PostScript Printer Description (PPD) - Wikipedia](https://en.wikipedia.org/wiki/PostScript_Printer_Description)

Adobe Acrobat 9.0 PPD should also work with any DOS applications that have PostScript driver with PPD support. It will always dial in the maximum `LanguageLevel`, feature set and capabilities supported by the DOS applications PostScript driver.

Refer to included `README.WRI` for information and instructions, run `SETUP.EXE` installer, restart Windows and select Install with the PPD selected in PostScript Printers Control Panel and it will be added as an installed printer to your Printers Control Panel.

Remember to configure printer port as `FILE:` so print to file is always provided even if the application doesn't support it. Select `Help` on the print pane to see help on the various options available and select `Contents` in Adobe Printer Driver 3.1 Help to see the help contents:

![adobeps3printerconf]
![adobeps3printerdone]
![adobeps3printerport]
![adobeps3printerhelp]

## Print from applications

When you print in a Windows application, it will open a `Print` dialog box where you can change printer. Under `Setup...` you can optionally change the paper size. Once you are all set, click `OK` to continue.

![print application]

A `Print To File` box will now open asking for an `Output File Name:`. Enter path and filename (if a path is not specified, the file will be saved in `C:\WINDOWS`). It is recommended to use the file extension `.ps` as it will be saved as a PostScript file.

![print krnl386004]

You can now open the file on the host and either print it, or convert it to PDF. This is easy on GNU/Linux given that the necessary tools are typically already installed. On Windows it will be necessary to install something like [GSview].

For macOS hosts, starting with macOS Ventura (13) PostScript support was removed from the Preview application. With this edition it is still possible to drag a PostScript file to the printer icon, but this support was also removed in macOS Sonoma (14) for printers without native PostScript support. With macOS versions 14 and newer, it is necessary to install `ghostscript` via Homebrew or MacPorts to get the `ps2pdf` CLI utility to allow converting a PostScript file to PDF.

Do note that if your printer has native PostScript support, then any conversion steps aren't needed, and you can still continue printing raw PostScript to it as before on macOS.

[[Top]]

---
# Issues

## Blurry screen/fonts

Should you end up with a blurry screen or no crisp fonts in Windows, try with `output = opengl` instead of `openglnb` in your global config file.

## Code page

Sometimes you might want to use DOSBox Staging using a different code page than expected by your version of Windows. It might cause issues with the installer:

![codepage mismatch]

In such case, you can use the `KEYB` command to set the proper code page before running the installer, for example:

```
keyb us 437
```

You can find the list of supported keyboard layout and code pages in the documentation:
- [list of code pages]
- [list of keyboard layouts]

Another possible issue (often happens in localized Windows versions, Windows for Central and Eastern Europe, and possibly others) is Windows trying to upgrade DOS to add support for missing code page. **Do not allow this to proceed**, it won't work correctly with DOSBox Staging built-in DOS.

![codepage windows missing support]

Click the `Exit` button (or whatever it is called in your localized version), afterwards remove this tool from the StartUp Group (might have different name in localized Windows):

![codepage remove tool startup]

[[Top]]

## Fonts

Display driver installation often overrides the default Windows fonts and startup logo, leading to issues on localized Windows versions:

![driver override Polish font issue]

**Workaround**: make sure to never install display driver during Windows installation, stick to the default which is `VGA`. Once Windows has been installed it's best to add the display driver via DOS as explained in this guide. Last backup any `*.FON`, `VGALOGO.LGO` and `VGALOGO.RLE` files from your `C:\WINDOWS\SYSTEM` directory before attempting to install the driver. Restore those files afterwards.

[[Top]]

## `SHARE.EXE not loaded` (**no longer an issue from 0.82 onward**)

Windows programs that rely on `SHARE.EXE` or the later Windows 3.x driver `VSHARE.386` will crash on starting with an error message that `SHARE.EXE` has not been loaded. This affects mostly office programs, e.g. Microsoft Office, Works, Publisher, Lotus Office, etc. -- [[Source#1](https://www.vogons.org/viewtopic.php?t=9405)] [[Source#2](https://www.vogons.org/viewtopic.php?t=46233)] 

![share not loaded]

One workaround is to rely on the small utility [`FAKESHAR.COM`] which, as the name implies, fakes that `SHARE.EXE` is running. Yet this could lead to _data loss_ with the affected office programs in Windows. For gaming this should be fine though.

Load `FAKESHAR.COM` before starting Windows, this way:

```ini
[autoexec]
SET PATH=%PATH%;C:\WINDOWS;
C:\FAKESHAR.COM
WIN :
EXIT
```

For completeness sake, there is another tool known as [`NOSHARE.COM`] which achieves the same goal. (**no longer an issue from 0.82 onward**)

[[Top]]

## MS-DOS Prompt has green background

You must set `DOSPRMPT.PIF` with the PIF Editor to Video Memory: High Graphics as shown here:

![windows 3.x pif editor]

[[Top]]

---
[Top]: Windows-3.1x
[`DEVICE.COM`]: https://anttipeltola.eu/misc/files/DEVICE.COM.zip
[Dominus']: https://www.vogons.org/viewtopic.php?t=9405
[dosbox-staging.conf]: Config-file-examples#global-config-file
[DOSBox-X]: https://dosbox-x.com/wiki/Guide%3AInstalling-Windows-3.1x
[DRIVERS-folder]: https://user-images.githubusercontent.com/8100500/227719305-1733d2c2-b957-4d11-bbcb-df771452e2c9.PNG
[`FAKESHAR.COM`]: https://github.com/dosbox-staging/dosbox-staging/files/11068869/FAKESHAR.zip
[fonts]: #fonts
[games for Windows 3.1]: https://en.wikipedia.org/wiki/List_of_Windows_3.x_games
[Get Started]: Getting-started
[GSview]: http://pages.cs.wisc.edu/~ghost/
[Indiana Jones and His Desktop Adventures]: Games-issues#indiana-jones-and-his-desktop-adventures-win31
[MIDI]: https://github.com/dosbox-staging/dosbox-staging/wiki/MIDI
[`NOSHARE.COM`]: https://github.com/dosbox-staging/dosbox-staging/files/11068934/NOSHARE.ZIP (**no longer needed from 0.82 onward**)
[`RUNEXIT.EXE`]: https://www.shdon.com/software/tools#runexit
[`RUNEXITW.EXE`]: https://github.com/maximilien-noal/RUNEXITW
[`SHARE.EXE not loaded`]: #shareexe-not-loaded (**no longer needed from 0.82 onward**)
[share not loaded]: https://user-images.githubusercontent.com/8100500/227718315-e85c6be3-ff91-45ed-b4af-47f3f18ace0d.png (**no longer needed from 0.82 onward**)
[staging win31 env]: https://user-images.githubusercontent.com/8100500/226598448-eca2c834-28b6-4ca3-85d0-47153d053d6c.PNG
[`U:` drive]: Add-Utilities#u-drive
[waveout failed]: https://user-images.githubusercontent.com/8100500/226847037-eab5ba2d-f453-42f2-b8e8-d59ed425aeab.png
[win31-desktop]: https://user-images.githubusercontent.com/8100500/226615658-a4260fc5-49bd-49cd-b31d-4388efffa474.png
[win31-folder]: https://user-images.githubusercontent.com/8100500/227718968-a34ccc9e-5fa8-4f2e-aee9-a59dd85b3c8a.PNG
[Windows 3.0 section]: Windows-3.0#windows-30-installation
[winsetup]: https://user-images.githubusercontent.com/8100500/226612109-666a3911-21d0-4afd-928e-b9eba312a240.gif

[S3 Vision 964 v1.41B5]: https://github.com/dosbox-staging/dosbox-staging/files/11050083/s3-964-141B5.ZIP
[S3 Trio 64V+]: https://github.com/dosbox-staging/dosbox-staging/files/11099841/S3_Trio64V%2B_Binary-775-785__Win_3.1_English_v._1.70.04_-_PROD.zip
[win31-hires]: https://user-images.githubusercontent.com/8100500/226593344-21cbb3c0-ca3d-4850-8629-07edb3b9554b.png
[Winsetup main screen]: https://user-images.githubusercontent.com/48332137/205486047-ef18080b-edb0-4b57-afc1-fae9db409d97.png
[Winsetup driver selection]: https://user-images.githubusercontent.com/48332137/205486062-31c32a75-9304-470c-82ad-830a3c740823.png
[Winsetup driver directory]: https://user-images.githubusercontent.com/48332137/205486068-452beae5-968c-4e67-9f12-05d3aca27862.png
[Winsetup driver display selection]: https://user-images.githubusercontent.com/48332137/205486077-80145c5e-940f-472d-8103-8025f523fdaa.png
[Winsetup final confirmation]: https://user-images.githubusercontent.com/48332137/205486084-9221937e-017b-475b-a38f-5c33b83b780a.png
[win31-desktop-s3]: https://user-images.githubusercontent.com/8100500/226614621-7fc536de-c2d9-44f3-9066-5c9652bee09c.png

[Sound Blaster 16 driver]: https://github.com/dosbox-staging/dosbox-staging/files/11039394/SB16W3X.ZIP
[SB16 driver mirror]: http://www.sierrahelp.com/Utilities/Emulators/DOSBox/3x_InstallSB.html
[Sound Blaster 16/32/A64/A64G/A64G2]: http://www.win3x.org/win3board/ext/win3x/download.php?id=2242
[SB16 install welcome]: https://user-images.githubusercontent.com/48332137/207125569-a5f48fd5-bb64-4849-86fd-5e56040519bb.png
[SB16 install mode]: https://user-images.githubusercontent.com/48332137/207125937-4aa8fcaf-3008-4b13-b593-3c8640dd5eca.png
[SB16 install dir]: https://user-images.githubusercontent.com/48332137/207126366-adcb3712-13c9-44f0-ae37-1844c1fe5db9.png
[SB16 install settings]: https://user-images.githubusercontent.com/48332137/207126502-c6e53408-cb81-4157-b8cd-b51c0dd60792.png
[SB16 install IRQ]: https://user-images.githubusercontent.com/48332137/207126824-f6ddd3cf-e0fb-4d2c-84f3-d1b0a863d8a2.png
[SB16 install good settings]: https://user-images.githubusercontent.com/48332137/207127122-11b2e86d-c59b-4ae2-acd8-7b2f4233174d.png
[SB16 install overwrite]: https://user-images.githubusercontent.com/48332137/207127384-2ebf3d86-12ee-4de4-8e34-661ca852b605.png
[SB16 install summary]: https://user-images.githubusercontent.com/48332137/207127653-b1b2d9f8-fa89-40cf-8c78-249e05c7c9d2.png
[Program Manager after SB16 install]: https://user-images.githubusercontent.com/48332137/207128829-a1a7edaa-8e6f-4b38-8c90-91e45b585b2c.png
[Program Manager showing Media Player]: https://user-images.githubusercontent.com/48332137/207128651-ad861db3-7b36-4396-a688-00da2a9c2757.png
[Media Player showing CANYON.MID]: https://user-images.githubusercontent.com/48332137/207129015-f02ddb75-2097-4062-a175-76b982c05e6b.png

[Gravis UltraSound driver for Windows 3.1]: https://github.com/dosbox-staging/dosbox-staging/files/11050341/Gravis.UltraSound.GF1.DOS.Win31.Drivers.4.11.zip
[GUS driver install]: https://user-images.githubusercontent.com/48332137/207701193-3a02cf9b-58ae-4bd6-ab67-f8f00434206a.png
[GUS install disc]: https://user-images.githubusercontent.com/48332137/207701436-8c3d7532-a293-4971-92cb-b4f9d12b94ef.png
[GUS install dir]: https://user-images.githubusercontent.com/48332137/207701508-fa2db5a9-7244-408d-b864-7b74ff1d3426.png
[GUS install type]: https://user-images.githubusercontent.com/48332137/207701938-908e76b8-12f2-4b3d-a7d8-6f71916fea51.png
[GUS card search]: https://user-images.githubusercontent.com/48332137/207702077-6db3f711-ab39-4fba-b40f-c099f949145b.png
[GUS install params]: https://user-images.githubusercontent.com/48332137/207702269-cc8ab1d9-8638-4fbf-898d-37c9e17e93ce.png
[GUS install success]: https://user-images.githubusercontent.com/48332137/207702746-364ad757-a2a7-4a62-bc11-5c58d3f58724.png
[GUS installer final]: https://user-images.githubusercontent.com/48332137/207702932-64f05b38-1e6f-47f3-b03e-205ce346f5a5.png
[GUS install NMI failure]: https://user-images.githubusercontent.com/48332137/207703028-f0d0bf82-81c4-49f1-b9b4-88ee591ae488.png
[GUS install warning]: https://user-images.githubusercontent.com/48332137/207703184-0791c20c-8033-406c-85ac-f8b8a3fa1077.png
[GUS install Windir]: https://user-images.githubusercontent.com/48332137/207703278-01b5ec7b-a211-49d5-9569-c98ee90ff6c1.png
[GUS install joystick]: https://user-images.githubusercontent.com/48332137/207703513-b9231b0c-0729-4be8-9316-78401947fbfe.png
[GUS install config]: https://user-images.githubusercontent.com/48332137/207703657-9c68c469-c72e-44c8-9e9b-e0f8bf4b32b7.png
[GUS install finish]: https://user-images.githubusercontent.com/48332137/207703784-07e0b6aa-ebc5-45fc-af04-8b570df0dcc7.png
[GUS first Windows startup]: https://user-images.githubusercontent.com/48332137/207704013-fcc0185e-6c9c-412a-85e0-571f24be4b29.png
[GUS Program Manager group]: https://user-images.githubusercontent.com/48332137/207704142-2bb09208-461c-437c-a6bc-b7c199e1ca8b.png
[GUS Program Manager Control Panel]: https://user-images.githubusercontent.com/48332137/207704352-09dbc397-a331-4f43-a5c4-f7fd630c831d.png
[GUS Control Panel MIDI]: https://user-images.githubusercontent.com/48332137/207704511-be53d08a-0735-4023-8c84-fa581e357026.png
[GUS MIDI Ultra 1024K]: https://user-images.githubusercontent.com/48332137/207704522-786ef0a7-c16d-4198-bb57-460cf5026e95.png

[MIDI Program Manager Control Panel]: https://user-images.githubusercontent.com/48332137/207129568-e7464bf6-0042-441e-b17c-3c7c2bc8c685.png
[MIDI Control Panel MIDI Mapper]: https://user-images.githubusercontent.com/48332137/207129639-04a22bc0-9729-401f-9cc9-90398356a645.png
[MIDI Mapper showing SB16 All MIDI]: https://user-images.githubusercontent.com/48332137/207129760-bdeb9fa8-72c9-4f71-9884-34f06be69a33.png

[VMware mouse driver by @NattyNarwhal]: https://github.com/NattyNarwhal/vmwmouse
[VBADOS package by @javispedro]: https://git.javispedro.com/cgit/vbados.git/about/
[VBADOS winsetup driver]: https://user-images.githubusercontent.com/48332137/205484554-ca3609e2-dc00-44c8-8833-df0a9419453a.png
[VBADOS winsetup list]: https://user-images.githubusercontent.com/48332137/205484559-6ff49106-24ab-4174-ad60-36bd9f97b761.png
[VBADOS winsetup dir]: https://user-images.githubusercontent.com/48332137/205484563-b3a80d7b-cdf8-4097-bf25-94d3447035d0.png
[VBADOS winsetup driver select]: https://user-images.githubusercontent.com/48332137/205484567-43775890-2bb5-49c4-bedb-d574805b038b.png
[VBADOS winsetup final]: https://user-images.githubusercontent.com/48332137/205484573-4696d3ac-5a76-42ae-bef6-2b6ecd866209.png

[basic guide]: https://christianliebel.com/2016/06/connecting-internet-windows-workgroups-3-11/
[WinWorld]: https://winworldpc.com/product/microsoft-tcp-ip-32/tcpip-32-3-11b

[print krnl386000]: https://user-images.githubusercontent.com/17701098/227494161-978a60a1-9615-4989-8542-a49f854731de.png
[print krnl386001]: https://user-images.githubusercontent.com/17701098/227494964-b7f538a1-006b-4db4-af65-e44fa10fc242.png
[print install]: https://user-images.githubusercontent.com/17701098/227498151-fef37341-0a34-4d0e-b662-9691115ac7a3.png
[print port setup]: https://user-images.githubusercontent.com/17701098/227498679-8a20e6ec-91a1-4a54-9fbf-be537d5e9ab5.png
[print paper select]: https://user-images.githubusercontent.com/17701098/227501055-3790abc4-6cee-4434-bf61-88b009901678.png
[print application]: https://user-images.githubusercontent.com/17701098/227497008-4adf727b-4d11-4082-a2ff-b6e8b6cd04ff.png
[print krnl386004]: https://user-images.githubusercontent.com/17701098/227497817-2796d349-32df-4915-9936-4cba7252aa0a.png
[adobeps3printmenu]: https://github.com/dosbox-staging/dosbox-staging/assets/48192273/3dfd103f-0413-4ab2-949e-d101f6312a86.png
[adobeps3printerconf]: https://github.com/dosbox-staging/dosbox-staging/assets/48192273/0e6a1b52-ed31-440a-b1e8-e3b7ea14bac6.png
[adobeps3printerdone]: https://github.com/dosbox-staging/dosbox-staging/assets/48192273/03403e37-e7b0-422b-83bc-a8b0926f1606.png
[adobeps3printerport]: https://github.com/dosbox-staging/dosbox-staging/assets/48192273/b58ff123-3e19-4e76-b795-56f81842736f.png
[adobeps3printerhelp]: https://github.com/dosbox-staging/dosbox-staging/assets/48192273/aa3ee041-897b-43a7-9831-fe678e40ddb5.png

[PostScript Printer Driver AdobePS 3.1.2 for Windows 3.1]: https://github.com/dosbox-staging/dosbox-staging/files/11134473/adbps312.zip
[Adobe Acrobat 9.0 PPD]: https://github.com/dosbox-staging/dosbox-staging/files/13848590/ADPDF9.zip

[codepage mismatch]: https://user-images.githubusercontent.com/48332137/206916827-042e8e97-7f7e-49f3-ada4-783ede92d8c6.png
[list of code pages]: https://github.com/dosbox-staging/dosbox-staging/blob/main/contrib/resources/freedos-cpi/DOC/CODEPAGE.TXT
[list of keyboard layouts]: https://github.com/dosbox-staging/dosbox-staging/blob/main/contrib/resources/freedos-keyboard/DOC/LAYOUTS.TXT
[codepage windows missing support]: https://user-images.githubusercontent.com/48332137/206917358-0a6c1821-5c02-4021-9d08-979c7aafb9d3.png
[codepage remove tool startup]: https://user-images.githubusercontent.com/48332137/206917477-cbac693f-5052-437b-a34c-198a274ff9d5.png
[driver override Polish font issue]: https://user-images.githubusercontent.com/48332137/206917917-fd429e0b-fae9-48d0-9cf0-128095dd9098.png
[windows 3.x pif editor]: https://github.com/user-attachments/assets/f8b63d36-fadf-4612-9b94-7c02ce77f6d4
