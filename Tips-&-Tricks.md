- [Raspberry Pi](#raspberry-pi)
- [Shortcuts](#shortcuts)
- [UniVBE and SciTech Display Doctor](#shortcuts)

---
# Raspberry Pi
It's worth mentioning that prior to DOSBox Staging 0.78 it was required to set a fixed amount of cycles either globally (via `dosbox-staging.conf`) or per game/application. Starting with release 0.78 a major performance boost allows for proper use of `cycles = auto`. This setting is now recommended and should work in most scenario. In case your game speed remains slow/fast then you have no choice but to set a fixed amount of cycles instead. Check that [section](https://github.com/dosbox-staging/dosbox-staging/wiki/Config-file-examples) for examples.

## Pi3B+
With DOSBox Staging on a **Pi3B+** with no overclock (stock) it's possible to get up to **34000 cycles**. Meaning a rough equivalent of a 486DX2 according to [that page](https://www.dosbox.com/wiki/Performance). Below a `cpu` setting working with majority of games. Feel free to look at the [DOSbox' documentation](https://www.dosbox.com/wiki/Configuration:CPU) for further details.

``` ini
[cpu]
cycles = max 95% limit 34000
```

Again should a game be running **too fast** or **too slow** you'll have to rely on a `fixed` count of cycles. Good example with Wing Commander (1 and 2):
``` ini
[cpu]
cycles = fixed 4000
```

## Pi4
Note: with DOSBox Staging 0.78 and above, performance on this device has been greatly improved. Therefore the below is no longer valid. It is left there for the record.

With DOSBox Staging **prior** to release 0.78 on a Pi4 with no overclock (stock) it was only possible to get up to **35000 cycles**. Roughly the same as a Pi3 above. For most demanding games you could have relatively decent results by setting:
``` ini
[cpu]
cycles = 35000
```

[[Top](Tips-&-Tricks)]

---
# Shortcuts

thanks to @es20490446e for sharing!

DOSBox and DOSBox Staging in general allow for a large variety of setups in order to run DOS programs without having to type the same commands all the time. Using _shortcuts_ from your Operating System could be a solution.

For instance try to create a shortcut with a **target** set as:

```
"<pathToDosboxExe>" "<pathToProgramExe>" -fullscreen -exit
```

Should your game or application do rely on CD/disk image(s) (`.iso`, `.cue` or `.img`), try this instead - mind the quotes:

```
"<pathToDosboxExe>" -c "mount c <pathToProgramDir>" -c "imgmount d <pathToDiskImage#1> <pathToDiskImage#2...> -t cdrom" <pathToProgramExe> -fullscreen -exit
```

[[Top](Tips-&-Tricks)]

---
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

## Still have issues?
Unfortunately some games will still have issue even with the driver properly loaded. You can experience screen flickering or even crashes. The solution in that case is **to unload** the driver before your application's executable. To do that add a line to your **local config file**. Example with Duke Nukem 3D - `duke3d.conf`:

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

[[Top](Tips-&-Tricks)]

---