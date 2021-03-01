- [64-bit builds](#64-bit-builds)
- [Game is running too fast/slow](#game-is-running-too-fastslow)
  - [Raspberry Pi4](#raspberry-pi4)
- [Setup reports "not enough space"](#setup-reports-not-enough-space)
- [Screen flickering](#screen-flickering)
- [Specific](#specific)
  - [Carmageddon](#carmageddon)
  - [Chessmaster 3000](#chessmaster-3000)
  - [Hi-Octane](#hi-octane)
  - [MDK](#mdk)
  - [Need for Speed SE](#need-for-speed-se)
  - [Theme Park (CD version)](#theme-park-cd-version)

---
# 64-bit builds
If you cannot run the 64-bit builds of DOSBox Staging and got the following error message:

```
The code execution cannot proceed because VCRUNTIME140_1.dll was not found. 
Reinstalling the program may fix this problem.
```

You need to install the latest Microsoft Visual C++ Redistributable for Visual Studio (**vc_redist.x64.exe**) from [that link]( https://support.microsoft.com/en-us/help/2977003/the-latest-supported-visual-c-downloads ).

---
# Game is running too fast/slow
Please refer to [CPU Cycles](CPU-Cycles-Howto) howto **first**. 

Other options to check for are the ones related to the soundcard. For instance, try with those settings **instead of** the usual _**Sound Blaster 16**_ defaults. The below work great with Another World/Out of this World.
``` ini
[mixer]
rate = 22050

[midi]
mpu401 = none
mididevice = none

[sblaster]
sbtype = sbpro1
```

### Raspberry Pi4
If your games are running slow and/or FMVs are playing like a "slideshow", ensure to set a **fixed amount of cycles** in the `.conf` file of the game. Refer to [this ticket](https://github.com/dosbox-staging/dosbox-staging/issues/420#issuecomment-652393243) for some examples.

---

# Screen flickering

If the whole screen or part of it (like the HUD) is flickering then you'll have to change the `machine=` setting from the `[dosbox]` section of the conf file for `machine = vesa_nolfb`. This issue does appear mostly on Build engine games (Blood, Duke Nukem 3D, etc) but not only. 

If flickering still goes on, for instance on Blood 1.10+ then use `machine = svga_paradise` instead.

### References:
* https://sourceforge.net/p/dosbox/bugs/530/
* https://github.com/dosbox-staging/dosbox-staging/issues/366

---
# Setup reports "not enough space"
A larger C drive is required to install full/complete version of games like Fallout, M.A.X, KKND, etc. Configure DOSBox Staging with a hard-drive of at least 1GB to proceed. To do that ensure to pass the `-freesize` parameter to DOSBox Staging (mind the quotes!):
```
$ dosbox -c "mount C /home/dosbox/games -freesize 1024" -c "C:"
```

---

# Specific

### Carmageddon

Vertical stripes/lines will appear on-screen. This is a known problem with the 64-bit version of DOSBox ([quote](https://www.vogons.org/viewtopic.php?p=188733#p188733): "on non-x86 we emulate the fpu using doubles which are 64 bit."). DOSBox's devs [claim](https://www.vogons.org/viewtopic.php?t=24873) that the solution is to use a 32-bit DOSBox build.

### Chessmaster 3000

Game launches and exits just after a few seconds with a `Critical Error! Hardware configuration has changed, please reinstall` message. It looks to be due to a "corrupted" version of the game. You'll have to pick another version if you ever get that error message. For reference [ticket](https://github.com/dosbox-staging/dosbox-staging/issues/902) with more details.

### Hi-Octane

Freeze will occur right after the intro when General MIDI is selected as music card. Due to a game bug with the driver. A fix is available [here](https://www.vogons.org/viewtopic.php?t=33173#p276524).

### MDK

Game will not properly run if it detects the device processor running DOSBox Staging as "too slow". The game required quite a decent machine to be playable back in the days like Pentium 133 or greater (manual recommends Pentium 60 as a minimum). Get a faster device or ensure there are enough cpu cycles being set. Check the [config file section](https://github.com/dosbox-staging/dosbox-staging/wiki/Config-file-examples#mdk).

### Need for Speed SE

FMV video glitch. Read this [post](http://www.os2museum.com/wp/need-for-speed-se-video-glitch/) for an interesting explanation. Also [this ticket](https://github.com/joncampbell123/dosbox-x/issues/1363).

### Theme Park (CD version)

Game was a bit of a pain to get properly working sound. The best way is to start from a clean install. Then I've found out the default `sb16` driver/soundcard must be picked up on the setup/install screen to have music + sfx (be sure it's enabled in your DOSBox Staging config file).
