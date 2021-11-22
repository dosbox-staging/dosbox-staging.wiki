<details>
  <summary>Table of index (click to expand)</summary>

- [Introduction](#introduction)
- [Problems and solutions for UniVBE issues](#problems-and-solutions-for-univbe-issues)
- [Installation](#installation)

</details>

# Introduction

[UniVBE] (short for Universal VESA BIOS Extensions) is a software driver that allows DOS applications written to the VESA BIOS standard to run on almost any display device made in the 1990s for PC's. The [UniVBE] driver was written by SciTech Software and is also available in their product called SciTech Display Doctor.

# Problems and solutions for UniVBE issues

Users could experience issue (ranging from choppy framerate to crash) should the [UniVBE] driver shipped with the game is either broken or bugged. Games like [Mortal Kombat Trilogy] do suffer from such issue and you'll have to either completely deactivate the [UniVBE] driver or rely on a specifically tuned version.

There's another alternative where you load the [UniVBE] **before** running any applications or games. This will prevent the [UniVBE] driver bundled with the application from loading.

# Installation

The recommended [UniVBE] version is **5.3a** for DOS. Newer versions might break some features (like text mode passthrough) and starting with **5.3a**, those releases were available as freeware from [SciTech's own FTP] (including the [registration codes]). Mirror of all files also available at [Vogons Vintage Driver Library].

Once you have the installation package as well as registration codes, unzip files in a directory (for instance to your [`C:` drive]) and run `INSTALL.EXE` from the DOS prompt. Follow the instructions and once done run `REGISTER.EXE` to properly register your version so that it's no longer a trial.

**Important note**: the registration process will create a file named after `IO.IDX` at the root of your DOS `C:` drive. Therefore be sure to mount the `C:` drive _first_ before running the driver.

# Usage

Fecommended usage is only to load UniVBE 5.3a if the game supplied UniVBE produces problematic behaviour described in Problems and solutions.

One can load the UniVBE just by going into directory you installed it into and typing `UNIVBE` or doing a `.BAT` batch file like this:

```
C:\SDD\UNIVBE.EXE
MYGAME.EXE
C:\SDD\UNIVBE.EXE -U
```

In this batch file we load from UniVBE from `C:\SDD\`, run the game and unload UniVBE once the game has terminated.

## Still having issue?
Unfortunately some games will have issue even with the driver properly loaded. You can experience screen flickering or even crashes. The solution in that case is **to unload** the driver before your application's executable. To do that add a line to your **local config file** (eg. `mygame.conf`):

```
[autoexec]
mount c /home/pi/pc/games
mount u /home/pi/pc/utils
U:\SDD53A\UNIVBE.EXE -U
C:
CD MYGAME
FUN.EXE
EXIT
```

Remember that **everytime you change the properties of the emulated video card** (like the VRAM size controlled by the `vmemsize` setting of the `[dosbox]` section) you will have to **update the driver**. To do so simply run this executable from the installation folder:

```
U:\SDD53>UVCONFIG.EXE
```

[[Top]]

---

[`dosbox-staging.conf`]: Config-file-examples#global-config-file
[Mortal Kombat Trilogy]: Games-issues#mortal-kombat-trilogy
[registration codes]: https://web.archive.org/web/20080725050405/http://www.scitechsoft.com/ftp/sdd/regcodes.txt
[SciTech's own FTP]: https://web.archive.org/web/20080907115303/http://scitechsoft.com/ftp/sdd/
[Vogons Vintage Driver Library]: http://www.vogonsdrivers.com/getfile.php?fileid=346
[Top]: UniVBE
[`U:` drive]: Add-Utilities#u-drive
[UniVBE]: https://en.wikipedia.org/wiki/UniVBE