# UniVBE and SciTech Display Doctor

thanks to @GranMinigun and @Grounded0 for their invaluable help.

_[UniVBE](https://en.wikipedia.org/wiki/UniVBE) (short for Universal VESA BIOS Extensions) is a software driver that allows DOS applications written to the VESA BIOS standard to run on almost any display device made in the last 20 years or so. The [UniVBE](https://en.wikipedia.org/wiki/UniVBE) driver was written by SciTech Software and is also available in their product called SciTech Display Doctor._

_The primary benefit is increased compatibility and performance with **DOS games**. Many video cards have sub-par implementations of the VESA standards, or no support at all. [UniVBE](https://en.wikipedia.org/wiki/UniVBE) replaces the card's built-in support. Many DOS games include a version of UniVBE because VESA issues were so widespread._ [[Wikipedia](https://en.wikipedia.org/wiki/UniVBE)]

Users could experience issue(s) should the [UniVBE](https://en.wikipedia.org/wiki/UniVBE) shipped with the game is either broken or bugged. Games like [Mortal Kombat Trilogy](Games-issues#mortal-kombat-trilogy) do suffer from such issue and you'll have to either completely deactivate the [UniVBE](https://en.wikipedia.org/wiki/UniVBE) driver or rely on a specifically tuned version. There's another alternative where you load the [UniVBE](https://en.wikipedia.org/wiki/UniVBE) **all the time** and before running any applications or games. This will prevent the [UniVBE](https://en.wikipedia.org/wiki/UniVBE) driver bundled with the application from loading.

## Installation
The recommended [UniVBE](https://en.wikipedia.org/wiki/UniVBE) version is **5.3a** for DOS. Newer versions might break some features (like text mode passthrough) and starting with **5.3a**, those releases were available as freeware from [SciTech's own FTP](https://web.archive.org/web/20080907115303/http://scitechsoft.com/ftp/sdd/) (including the [registration codes](https://web.archive.org/web/20080725050405/http://www.scitechsoft.com/ftp/sdd/regcodes.txt)).

Once you have the installation package as well as registration codes, unzip files in a directory (for instance on your `U:` drive) and run `INSTALL.EXE` from the DOS prompt. Follow the instructions and once done run `REGISTER.EXE` to properly register your version so that it's no longer a trial.

**Important note**: the registration process will create a file named after `IO.IDX` at the root of your DOS `C:` drive. Therefore be sure to mount the `C:` drive first before running the driver should you have it installed into another drive (like `U:`).

## Usage
The current approach is to always load the driver before any other executable. You can do that by adding the following lines to your **global configuration file** (`dosbox-staging.conf`) and under the `[autoexec]` section, eg.:
```
[autoexec]
mount c /home/pi/pc/games
mount u /home/pi/pc/utils
U:\SDD53A\UNIVBE.EXE
```

Now every time you run a program the driver will be loaded first and you no longer have to care about it. 

## Still having issue?
Unfortunately some games will have issue even with the driver properly loaded. You can experience screen flickering or even crashes. The solution in that case is **to unload** the driver before your application's executable. To do that add a line to your **local config file**. Example with Duke Nukem 3D - `duke3d.conf`:

```
[autoexec]
mount c /home/pi/pc/games
mount u /home/pi/pc/utils
U:\SDD53A\UNIVBE.EXE -U
C:
CD DUKE3D
DUKE3D.EXE
EXIT
```

Have a look to the [list of games](UniVBE-compatibility-list) known to present issue(s) with UniVBE loaded.

Keep in mind that **everytime you change the properties of the emulated video card** (like the VRAM size controlled by the `vmemsize` setting of the `[dosbox]` section) you will have to **update the driver**. To do so simply run this executable from the installation folder:

```
C:\>UVCONFIG.EXE
```

[[Top](UniVBE)]

---