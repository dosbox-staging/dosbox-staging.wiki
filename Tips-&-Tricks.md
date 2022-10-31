<details>
  <summary>Table of index (click to expand)</summary>

- [Bring your own CD-DA](#Bring-your-own-CD-DA)
- [Corridor 7's CD Music Configuration and CD Check](#Corridor-7s-CD-Music-Configuration-and-CD-Check)
- [Don't Play the DOS Ports of MK and SF2: Use Fightcade](#dont-play-the-dos-ports-of-mk-and-sf2-use-fightcade)
- [Patching Games](#patching-games)
- [Raspberry Pi](#raspberry-pi)
- [Shortcuts](#shortcuts)
- [Using `Bchunk` to Create WAV Audio Files from a CUE/BIN pair](#Using-Bchunk-to-Create-WAV-Audio-Files-from-a-CUEBIN-pair)
- [Using Touch for Patchers That Require Specific Timestamps](#Using-Touch-for-Patchers-That-Require-Specific-Timestamps)

</details>

---
# Bring your own CD-DA

Thanks to **@kcgen** for implementing this feature and for the great documentation!

DOSBox Staging bundles a handy script to simplify the task of generating DOSBox mountable CD-DA content from **public domain** or **[Creative Commons]**-licensed YouTube chapters. This might be for listening with a DOS CD-DA player or perhaps using remastered/remixed tracks that can be swapped in for a games' original CD-DA tracks.

This script can be found under `./contrib/scripts/` directory (not part of `resources`). Check for `yt-chapters-to-cdda.sh`.

Hereafter a fun little example for [Screamer]. Simply follow this easy step-by-step guide to use our own CD-DA tracks with that game.

**Disclaimer: _please ensure you're not breaking any national copyright laws or_ [YouTube's TOS]. Canada permits time-shifting copyrighted YouTube content to local files for personal use under [bill C-11], similar to how recording radio stations to media is also permitted for personal use.**

* First, let's install some dependencies (GNU/Linux):
```console
# sudo apt-get install bchunk ffmpeg parallel
# pip3 install yt-dlp
```

* Grab a copy of Screamer in the typical `.bin`/`.cue` pair format ([GOG.com](https://www.gog.com/en/game/screamer) has it):

```
Screamer.bin
Screamer.cue
```

* Now we will have to split that CD image into `.iso` (data) and `.wav` (audio tracks). This is where the little utility [`bchunk`](#Using-Bchunk-to-Create-WAV-Audio-Files-from-a-CUEBIN-pair) proves itself useful. Type in:

```console
# bchunk -w Screamer.bin Screamer.cue track
```

This will produce the following set of files:

```
track01.iso
track02.wav
track03.wav
track04.wav
track05.wav
track06.wav
track07.wav
track08.wav
```

* To keep things tidy let's put these in a directory called `original` for safe-keeping:

```console
mkdir original
mv track0* original/
```
 
* While we're at it, let's compress the `.wav`s to `.flac`s and generate a `.cue` for them:

```console
# parallel flac --delete-input-file -8 {} ::: original/*.wav
# /usr/src/dosbox-staging/contrib/scripts/tracks-to-cues.sh original/
```

The `original/` directory should now contain:

```
cdrom.cue
track01.iso
track02.flac
track03.flac
track04.flac
track05.flac
track06.flac
track07.flac
track08.flac
```

We can mount that new CD image using the [`IMGMOUNT`] command from DOS prompt:

```console
C:\>imgmount d original/cdrom.cue -t cdrom
```

* Now let's try using custom audio tracks from this [80s Synthwave Mix]. If you open that YouTube video in your browser, you'll notice that each song is a chapter inside the video. So we'll use the `chapters-to-tracks.sh` script. To achieve that simply pass the URL to the script:

```console
# /usr/src/dosbox-staging/contrib/scripts/chapters-to-tracks.sh "https://www.youtube.com/watch?v=0QKQlf8r7ls" 
```

This creates a directory named after the video name, with each track (as an `.opus`) inside. We now have a directory and `.opus` tracks.

* Let's rename the directory to something more manageable:

```console
# mv "Back_To_The_80_s_Marvel83_Edition_Best_of_Synthwave_And_Retro_Electro_Music_Mix" synthwave 
```

* Lets copy our Screamer `.iso` into this `synthwave` directory (note: the `-l` flag creates a **hard-link**, no extra disk space is used):

```console
# cp -l original/track01.iso synthwave/
```

* We can now generate the `.cue` for this just like we did with `original`:

```console
# /usr/src/dosbox-staging/contrib/scripts/tracks-to-cues.sh synthwave
```

Here's what `synthwave/` contains:

```
cdrom.cue
track01.iso
01-Marvel83_-_Synthetic_Nights.opus
02-Marvel83_-_Lost_Highway.opus
03-Marvel83_-_Roller_Coaster.opus
04-Marvel83_-_In_Between.opus
05-Marvel83_-_Venice_Beach.opus
06-Marvel83_-_Laguna_Hills.opus
07-Marvel83_-_West_Side_Story.opus
08-Marvel83_-_Flowers_of_Edinburgh.opus
09-Marvel83_-_Every_Evening.opus
10-Marvel83_-_Genesis.opus
11-Marvel83_-_NYC_Sunrise.opus
12-Marvel83_-_Closer_To_The_Sky.opus
13-Marvel83_-_East_Side_Highway.opus
14-Marvel83_-_2049.opus
15-Marvel83_-_Westlake_High_85.opus
```

Let's try it in Screamer! Edit your Screamer's config file that way (**Note**: line starting with `#` will be ignored):

```ini
[autoexec]
#imgmount d original/cdrom.cue -t cdrom
imgmount d synthwave/cdrom.cue -t cdrom
mount c .
c:
cd screamer
screamer.bat
``` 

Enjoy your own CD-DA tracks with the game! Click on the below image for a video demonstration:

[![Screamer Video](https://user-images.githubusercontent.com/8100500/198983224-84bf0fb0-9d80-43ee-b28c-4405b3ca7dd4.jpg)](https://user-images.githubusercontent.com/1557255/198817224-d627629a-b423-4ec8-8980-c9ae43c9e318.mp4)

**Note**: Screamer does have an internal CD player allowing you to change tracks at will during a race. Press the `ESC` key anytime to open it.

## Extra notes
If the songs you want to try are in a playlist (URL will contain `list=...`), then you would pass that URL to the `playlist-to-tracks.sh` instead of `chapters-to-tracks.sh`. The results are the same: it creates a directory with each song as an `.opus` file.

Keep in mind that instead of passing the full URL to the scripts, you can also use _YouTube identifier_. So instead of passing `"https://www.youtube.com/watch?v=0QKQlf8r7ls"` just pass `0QKQlf8r7ls`. The same applies to playlists: instead of passing `"https://www.youtube.com/watch?list=RDA4YeAdyYq4M"` just pass `RDA4YeAdyYq4M`. 

[[Reference](https://github.com/dosbox-staging/dosbox-staging/pull/2037)] (contains further details and example)

[[Top]]

---
# Corridor 7's CD Music Configuration and CD Check

1) Using a commandline program called `Inno-Extract`, extract the two files **Corridor7.cue** and **Corridor7.bin** from your Corridor 7 GOG offline installer with the following commands:

* `inno-extract -I Corridor7.cue "\path\to\corridor7-GOG-offline-installer-here"`

* `inno-extract -I Corridor7.bin "\path\to\corridor7-GOG-offline-installer-here"`

* The `-I` switch only extracts the file specified after it and not everything contained in the GOG offline installer.

* [Inno-Extract Download Links for Windows and Linux](https://constexpr.org/innoextract/#download)
* [Inno-Extract Man Page](https://constexpr.org/innoextract/innoextract.1)

2) Once you have extracted the CUE - BIN file pair, imgmount **Corridor7.cue** in Dosbox Staging:

* `imgmount d "\path\to\Corridor7.cue" -t iso`

* Also make sure that both **Corridor7.cue** and **Corridor7.bin** are in the same directory when the cue file is imgmounted.

3) Change to your D drive and run **install.bat**.

4) At the Install screen that appears, go down to `Change Install Type` and select `Full Install (6 megs)`.

* Leave `Installing to Drive` and `Installing to Path` at their defaults.

5) Press **F10** to install the game.  Keep **Corridor7.cue** imgmounted as well.

6) After the game is successfully installed, change drive and directory to `c:\corr7cd` and run `setup.exe`.

7) In Setup, open `Music Configuration` and select `CD Music`.  Also configure your sound and controls to your liking.  

8) Press **F10** to save all changes you make in this Setup program. You will now find yourself back at the DOS prompt.

9) Back in DOS in the same folder as the game's `setup.exe`, run **CORR7.BAT**, _instead of_ CORR7CD.EXE by itself. 

* **Important**: Do not run CORR7CD.EXE by itself, or the CD Audio will not play at all. In addition, the in-game HUD will look wrong.

10) At Corridor 7's main menu, go to `Adjust Audio` --> `CD Music Volume` and adjust to your liking.

```
(Courtesy of the Corridor 7 file "README.1ST")

CD Controls will then be available from the "Adjust Audio"
menu off the games Main Menu screen.  They operate like
standard "PLAY" "SKIP" and "STOP" buttons on a CD player.

The CD controls can also be accessed by "Hot Keys" from
inside the game (these come in handy if your sound cards
mixing functions aren't supported - you do not have access
to the "Adjust Audio" menu).  They are as follows:

ALT-P : Play.
ALT-F : Skip (advances to the next track).
ALT-S : Stop.
```

* Be aware that the CD music only starts once you are playing the game. You will not hear the CD music in the main menu unless you return to the main menu by pressing escape while you are in-game.

* Lastly, on future playthroughs of Corridor 7 and **before** you start playing the game, make sure that the game's CUE File is properly imgmounted as the D drive. If you do not do this beforehand, when **CORR7.BAT** is run, the game will check if the CD is in the D drive. If the game does not detect the disc, it will then display the error message `Corridor 7 CD Not Found in Drive or MSCDEX Not Installed`. 

* A batch file that imgmounts **Corridor7.cue** then runs **CORR7.BAT** is the easiest way to prevent the above situation from happening. For example:

```ini
z:
imgmount d "path\to\Corridor7.cue" -t iso
c:
cd CORR7CD
CORR7.BAT
```

[[Top]]

---
# Don't Play the DOS Ports of MK and SF2: Use Fightcade

Thanks to **@MasterO2** for sharing!

## Install Fightcade

1) Download, install [Fightcade], and create a Fightcade account.

2) Create a [Discord] account and join the [Fightcade Discord Channel]. If you want some Fighting Game Discord channels to join, use this link as well:

* [SuperCombo Wiki (fka Shoryuken Wiki) Fighting Game Discord Channel List](https://wiki.supercombo.gg/w/SuperCombo_Wiki:Community_portal/Discords/Game)

3) In your Fightcade installation, find and open the file below:
```
Fightcade\emulator\fbneo\fcadefbneo.exe
```

`FcadeFBNeo.exe` is your offline mode where you can play single-player mode for these games, as well as setup joysticks, controllers, etc.

**Note**: before opening Fightcade 2 or `fcadefbneo.exe`, make sure your joystick or gamepad is connected to your PC's USB port and is recognized by Windows. If you do not do this first, you will not be able to configure your peripherals. You can also play fighting games with your keyboard, though that is not recommended.

4) After `fcadefbneo.exe` is open and running, press `F6` and point the program to your ROMs folder by pressing `ROMs Dirs`.  

5) After configuring your ROMs directory, under `Options`, tick the `Show Available` checkbox.  If your roms appear in the list, games will run correctly.  If they do not, find the correct rom versions that will. Once you have made sure your roms are working and your controls are set up to your liking by pressing `F5`, close FBNeo.  

**Please note that Dosbox Staging and Fightcade cannot and will not provide those ROMs for legal reasons, so you must do that yourself**.
**Do not ask about where to find ROMs in the Dosbox Staging Discord channel either**.

6) Open Fightcade 2 and log into your Fightcade account. Fightcade 2 has much better netcode than Fightcade 1, which is why you will be using FC2 for this purpose.

7) Search for the game you want to play by using its romname and make sure that the room you join is for **Fightcade 2** (FC2).  Romnames are listed below in *italics*.

For example:

* *sf2ce* = Street Fighter 2 Championship Edition
* *ssf2t* = Super Street Fighter 2 Turbo
* *mk* = Mortal Kombat 1
* *mk2* = Mortal Kombat 2
* *umk3* = Ultimate Mortal Kombat 3

## In case of issues

* When playing online with Fightcade 2, use a **wired** connection to your router, and **not** Wi-fi, because Wi-fi is subject to interference, and thus has high jitter.  As a result, you will have a much more stable and consistent gameplay experience using a wired connection than with Wi-fi.  Powerline Ethernet Adapters are also viable if your house / apartment / flat etc does not allow you to wire Ethernet cables to your router.

* If you cannot connect to your opponent, make sure that **TCP port 7000 and UDP ports 6000-6009 on your router** are port forwarded correctly. Consult your router's documentation on port forwarding, or [that page](https://portforward.com/router.htm) for instance.

* If your anti-virus and/or firewall complains about either Fightcade 1 or Fightcade 2, add them to your anti-virus' and/or firewall's exceptions list. Specifically, these files in your Fightcade installation:

* Fightcade\Fightcade1.exe 

* Fightcade\Fightcade2.exe

* Fightcade\emulator\ggpofba\ggpofba-ng.exe

* Fightcade\emulator\fbneo\fcadefbneo.exe

* If you want to use Fightcade 1, `Fightcade\emulator\ggpofba\ggpofba-ng.exe` is Fightcade 1's offline mode and you will follow the same instructions to configure it as with Fightcade 2.

[[Top]]

---
# Patching Games

## Final Doom: TNT - Evilution, Map 31 Yellow Key Card Bug - Official Fix from TeamTNT

For those who do not know, here is some background on the [Final Doom: TNT - Evilution, Map 31 Yellow Key Card Bug](https://doomwiki.org/wiki/MAP31:_Pharaoh_(TNT:_Evilution)#Bugs).

Note: GOG addressed the TNT Map 31 Yellow Key Card bug in its own release of Doom 2 and Final Doom, so this fix is only applicable to the physical CD and Steam releases of Final Doom - TNT: Evilution.

1) Go to [Team TNT's official site](http://teamtntmemorial.doomgate.de/bugfixes.htm) and download the `tnt31fix.zip` file. This file can also be found on [IDGames](https://www.doomworld.com/idgames/themes/TeamTNT/finaldoom/tnt31fix) or http://verygame.free.fr/DooM/wad/tnt31fix.zip.

2) Extract `tnt31.wad` into your physical CD's installation or Steam's Final Doom installation where your original `tnt.wad` file is located.

3) Open Dosbox Staging and change directory into wherever you mounted your TNT folder. For Steam users, the file location is the `base` folder. 

* [File Locations for Steam's Final Doom Release](https://steamdb.info/depot/2291/)

4) Run the command, `doom2 -file tnt31.wad`, and press Enter. To avoid typing this on every startup, create a bat file that includes this command. For Steam users, in your Steam installation, use a text editor (notepad, notepad++, etc) to add `-file tnt31.wad` to where it says doom2 or doom2.exe on the relevant line of your already existing `tnt.bat` file.

5) On every startup that you run the above command, Doom II will display the message `This version of Doom has been modified.` Ignore the message and press Enter on your keyboard to play the game as normal.

## Final Doom: TNT - Evilution, Map 31 Yellow Key Card Bug - Unofficial Fix

For those who do not know, here is some background on the [Final Doom: TNT - Evilution, Map 31 Yellow Key Card Bug](https://doomwiki.org/wiki/MAP31:_Pharaoh_(TNT:_Evilution)#Bugs).

Note: GOG addressed the TNT Map 31 Yellow Key Card bug in its own release of Doom 2 and Final Doom, so this fix is only applicable to the physical CD and Steam releases of Final Doom - TNT: Evilution.

1. Download http://downloads.zdaemon.org/iwadpatcher-1.2-bin.zip and extract its contents.

2. Open the iwadpatcher1.2-bin folder, hold down the shift key, and right click within the folder.

3. Select "Open command window here" in the right click menu that just appeared.

4. At the command prompt that appears, type the following command and press enter:

* `iwadpatcher -Oanynamehere.wad -VTNT_19ANTH TNT.WAD`

* Make sure that your unpatched TNT.WAD is present within this directory first or the file will not patch. 
* Do not put any spaces between the -O and -V switches, since those are the instructions from the included readme.txt file. 

5. Delete the original unpatched TNT.WAD, and rename your new file created by the -O switch to TNT.WAD.  

6. Place your new TNT.WAD file into your physical CD installation, Steam installation, or [your source port of choice](https://github.com/dosbox-staging/dosbox-staging/wiki/Sourceport-Links-for-Classic-DOS-First-Person-Shooters#doom-1-ultimate-doom-doom-2-final-doom-heretic-hexen-1-strife-hacx-chex-quest-1--2), such as GZdoom or Chocolate Doom.  

Direct Download Links for Iwad Patcher 1.2:

http://downloads.zdaemon.org/iwadpatcher-1.2-bin.zip

https://doomgate.de/files/duub/iwadpatcher12.zip

https://github.com/petervas/iwadpatcher/issues/2#issuecomment-952201930

### Hexen - Deathkings of the Dark Citadel - Official DOS Patch

https://doomwiki.org/wiki/Deathkings_music

The DOSBox method uses the official patch released by Raven Software in 1996: 

https://www.doomworld.com/idgames/idstuff/hexen/dkpatch

Note: If you have the **GOG editions** of Hexen: Beyond Heretic and Hexen: Deathkings of the Dark Citadel,
you will **not** have to follow these instructions, because the GOG editions of both games are already patched appropriately.
The Physical CD and Steam releases are not patched, so these instructions apply to them only. For Steam users, the file location is the Deathkings `base` folder, so mount your Deathkings `base` folder in Dosbox, then run the patch in that mounted folder.

* [File Locations for Steam's Hexen: Deathkings of the Dark Citadel Release](https://steamdb.info/depot/2371/)

The instructions below assume that you installed Hexen: Beyond Heretic 1.1 in Dosbox to `c:\hexen`, because that is
where Hexen: Deathkings of the Dark Citadel's installer assumes Hexen: Beyond Heretic has been installed. Deathkings also requires Hexen 1.1 to be installed, and the Deathkings' physical CD itself contains a patch to upgrade Hexen: Beyond Heretic from 1.0 to 1.1 for those who need it.

```
(Courtesy of https://doomwiki.org/wiki/Deathkings_music)

1) Install Hexen: Deathkings of the Dark Citadel itself using DOSBox. The default folder will be C:\HEXENDK
but you can change this to whatever you want.

2) Outside of DOSBox, go to https://www.doomworld.com/idgames/idstuff/hexen/dkpatch and download dkpatch.zip
from one of the given links on the right side of the page.

3) Extract both PATCH.EXE and PATCH.RTP from dkpatch.zip into your newly created Deathkings directory. 
If you used the default Deathkings location, you will now have C:\HEXENDK\PATCH.EXE and C:\HEXENDK\PATCH.RTP in this directory. 
If you used another location, place these two files in the Deathkings install folder you previously designated.

4) Back in DOSBox, go to the Deathkings directory the installer created, type the word "patch" without quotes or capital letters, and press enter.

5) The patcher will run and update HEXDD.WAD to version 1.1 and you will now be able to play Hexen's CD music correctly within DOSBox. 
(Now would also be a good time to back up HEXDD.WAD if you have not already done so)

6) To mount Hexen's CUE file within DosBox for proper CD Music playback, use:

imgmount d path\to\hexencuefile.cue -t iso

7) While still in DOSBox, go to your c:\hexen folder and open setup.exe. In the setup menu that appears, select "Choose Music Sound Card"
and then the option "CD Audio". Press Enter to accept the changes. If this option is not set, Hexen will not play
the mounted CD audio files.

8) Back at setup.exe's main menu, press Escape. When it asks "Quitting to DOS - Save Settings?", select "Yes" and press Enter. 
If you select "Save Parameters and Run Hexen" instead of pressing Escape, setup.exe will launch the base Hexen game
and not Deathkings of the Dark Citadel.

9) Now return to your c:\hexendk folder and run hexendk.exe to play Deathkings of the Dark Citadel.

To reiterate: Within DOSBox, you must mount the CD audio, set the "CD Audio" option under "Choose Music Sound Card" in setup.exe,
and then run 'Deathkings of the Dark Citadel.' If these steps are not followed, Hexen's CD audio will not play. 
```

If you happen to run into a timestamp issue involving updating Hexen: Beyond Heretic 1.0 to 1.1 where the game refuses to patch, 
read [this](https://github.com/dosbox-staging/dosbox-staging/wiki/Tips-&-Tricks#using-touch-for-patchers-that-require-specific-timestamps), then install Deathkings using the above instructions.

Also, for Dosbox purposes, both Hexen: Beyond Heretic and Hexen: Deathkings of the Dark Citadel are `cycles = max` games, so adjust that setting accordingly.

## Hexen - Deathkings of the Dark Citadel - Unofficial Non-DOS Patch

https://doomwiki.org/wiki/Deathkings_music

This is an **unofficial** way of patching HEXDD.WAD that does not require DOSBox and can be run within Windows 7 or higher. 

Note: If you have the **GOG editions** of Hexen: Beyond Heretic and Hexen: Deathkings of the Dark Citadel,
you will **not** have to follow these instructions, because the GOG editions are already patched appropriately.
The Physical CD and Steam releases are not patched, so these instructions apply to them only.

```
(Also Courtesy of https://doomwiki.org/wiki/Deathkings_music)

1) Download http://downloads.zdaemon.org/iwadpatcher-1.2-bin.zip and extract its contents.

2) Open the iwadpatcher1.2-bin folder, hold down the shift key, and right click within the folder.

3) Select "Open command window here" in the right click menu that just appeared.

4) At the command prompt that appears, type the following command and press enter:

iwadpatcher -Oanynamehere.wad -VHEXDD_11 HEXDD.WAD

Make sure that your unpatched HEXDD.WAD is present within this directory first or the file will not patch. 
Also, do not put any spaces between the -O and -V switches, since those are the instructions
from the included readme.txt file. 

5) After you have patched your original HEXDD.WAD, delete it and rename your new file
created by the -O switch to HEXDD.WAD.

6) Place HEXDD.WAD in either your DOSBox Deathkings installation directory
or the directory of a source port of choice.
```

Iwad Patcher 1.2 - Direct Download Links:

* http://downloads.zdaemon.org/iwadpatcher-1.2-bin.zip
* https://doomgate.de/files/duub/iwadpatcher12.zip
* https://github.com/petervas/iwadpatcher/issues/2#issuecomment-952201930

Omniscient: Another Program that Can Unofficially Patch Doom, Heretic, Hexen 1, and Strife IWADs etc without Using the Command Line:

* [Omniscient - Official Site](https://drinkybird.net/doom/omniscient)
* [Omniscient - Official Doomworld Thread](https://www.doomworld.com/forum/topic/126465-omniscient-super-simple-iwad-patcher/)

Drag your Doom Engine-based IWAD onto the running Omniscient program's window and patch accordingly.

[[Top]]

---
# Raspberry Pi
It's worth mentioning that prior to **DOSBox Staging 0.78** it was required to set a fixed amount of cycles either globally (via `dosbox-staging.conf`) or per game/application. Starting with release **0.78** a major performance boost allows for proper use of `cycles = auto`. This setting is now recommended and should work in most scenario. In case your game speed remains slow/fast then you have no choice but to set a fixed amount of cycles instead. Check for some [config file examples].

## Pi3B+
With DOSBox Staging on a **Pi3B+** with no overclock (stock) it's possible to get up to **34000 cycles**. Meaning a rough equivalent of a 486DX2 according to [that page](https://www.dosbox.com/wiki/Performance). Below a `cpu` setting working with majority of games. Feel free to look at the [DOSbox' documentation](https://www.dosbox.com/wiki/Configuration:CPU) for further details.

``` ini
[cpu]
cycles = max 95% limit 34000
```

Again should a game be running **too fast** or **too slow** you'll have to rely on a `fixed` count of cycles. Good example with Wing Commander (1 and 2):
``` ini
[cpu]
cycles = 4000
```

## Pi4
**Note**: with DOSBox Staging **0.78** and above, performance on this device has been greatly improved. Therefore the below is no longer valid. It is left there for the record.

With DOSBox Staging **prior** to release **0.78** on a Pi4 with no overclock (stock) it was only possible to get up to **35000 cycles**. Roughly the same as a Pi3 above. For most demanding games you could have relatively decent results by setting:
``` ini
[cpu]
cycles = 35000
```

[[Top]]

---
# Shortcuts

Shortcuts is one way to run DOS programs without having to type commands on each launch.

For that simply create a shortcut, as you would normally do in your particular operating system, with its **target** set as:

```
"<pathToDosboxExe>" "<pathToProgramExe>" -fullscreen -exit
```

If the program needs **disk images** (like .iso, .cue, .img, .gog) use this target instead:

```
"<pathToDosboxExe>" -c "mount c <pathToGameDir>" -c "imgmount d <pathsToDiskImages> -t cdrom" <gameExeName> -fullscreen -exit
```

You can **change disk** with: Control + F4

[[Top]]

---
# Using `Bchunk` to Create WAV Audio Files from a CUE/BIN pair

[Bchunk - Windows Release](https://github.com/extramaster/bchunk/releases/tag/v1.2.1_repub.1)

**Note: The above release must be run from the Windows commandline, such as CMD or Powershell.**

Linux users can simply install the `bchunk` package using their respective distros' package manager(s) or the Bash prompt. `Bchunk` itself is then run at the Bash prompt.

```
Usage: bchunk [-v] [-r] [-p (PSX)] [-w (wav)] [-s (swapaudio)] <image.bin> <image.cue> <basename>

Example: bchunk foo.bin foo.cue foo

  -v  Verbose mode
  -r  Raw mode for MODE2/2352: write all 2352 bytes from offset 0 (VCD/MPEG)
  -p  PSX mode for MODE2/2352: write 2336 bytes from offset 24
      (default MODE2/2352 mode writes 2048 bytes from offset 24)
  -w  Output audio files in WAV format
  -s  swapaudio: swap byte order in audio tracks
```
  
Example:

`bchunk -w quake1.bin quake1.cue track` creates WAV files with filenames **track02.wav** through **track11.wav**
from the Quake 1 CUE - BIN file pair.  This command also creates an iso file called **track01.iso**, containing the game's non-audio data files. 

**Important**: If your newly created WAV files sound like static noise after the command has been run, delete them. You will then have to add the `-s` switch to the above command and then re-run `bchunk` to get proper WAV files. 

For further information on how to use the `bchunk` command, go [here](https://linux.die.net/man/1/bchunk).

To read the same documentation at the Bash prompt, run `man bchunk` accordingly.

[[Top]]

---
# Using `Touch` for Patchers That Require Specific Timestamps

## Hexen: Beyond Heretic 1.0 to 1.1

https://www.vogons.org/viewtopic.php?p=176300#p176300

```
(Courtesy of Vogons user Rogo):

There actually is a solution without using unlicensed copies of the game(s). 
Raymond's initial idea was the right way to go. 
The patcher looks for the date 10-15-95. Using touch, the command would look like:

touch -d '15 October 1995' /path/to/hexen/*.*

The patcher still gives me an error using this method, 
but the hexen.exe and hexen.wad files were both patched successfully.
```

For further information on how to use the `touch` command's `-d` switch, go [here](https://www.man7.org/linux/man-pages/man1/touch.1.html#DATE_STRING).

To read the same documentation at the Bash prompt, run `man touch` or `info touch` accordingly.

Windows users will need to read [this](https://www.winhelponline.com/blog/change-accessed-modified-created-file-date-timestamp-windows/) and change all three timestamps, (Created, Modified, and Accessed), to the above date.

[[Top]]

---
[80s Synthwave Mix]: https://www.youtube.com/watch?v=0QKQlf8r7ls
[bill C-11]: https://openparliament.ca/bills/41-1/C-11/?singlepage=1
[config file examples]: Config-file-examples
[Creative Commons]: https://creativecommons.org/licenses/?lang=en
[Discord]: https://www.discord.com
[Fightcade]: https://www.fightcade.com
[Fightcade Discord Channel]: https://discord.gg/EyERRSg
[`IMGMOUNT`]: DOS-commands#imgmount
[Screamer]: https://en.wikipedia.org/wiki/Screamer_(video_game)
[Shoryuken Wiki: Fighting Game Discord Channel List]: https://srk.shib.live/w/Shoryuken_Wiki:Community_portal/Discords/Game
[Top]: Tips-&-Tricks
[YouTube's TOS]: https://www.youtube.com/static?template=terms