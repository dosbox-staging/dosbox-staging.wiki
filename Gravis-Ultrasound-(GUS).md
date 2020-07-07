# Installation
dosbox-staging comes with **Gravis Ultrasound** (also known as GUS) support, but you need a little effort to set it up. It's worth it definitely as the difference with a SoundBlaster 16 is impressive (check that for yourself with a game like Rise of the Triad, it's night and day).
1. You must first find the GUS driver for dosbox-staging. As it's not 100% sure about the legality of the files no link can be shared from this wiki. 
2. If you get the file archive it should typically be containing a "ULTRASND" folder with various files and folders within.
3. Simply copy that "ULTRASND" folder where you could easily find it (eg. next to your "games" folder).
4. Edit the `.conf` of the game and get to the `[gus]` section. Modify it this way:
```
[gus]
gus      = true
gusrate  = 44100
gusbase  = 240
gusirq   = 5
gusdma   = 3
ultradir = C:\ULTRASND
```
5. All left to do is to **configure the game with GUS as the soundcard for music and/or digital effects**. You can do that usually via `setup.exe` or `install.exe` located in your game's directory.

Note: it's ok to move the "ULTRASND" directory to another location. Just remember to "mount" it whenever you launch the game and to edit the `ultradir` path from `.conf` accordingly.

---

## DOS games with GUS support
Click [here](https://www.mobygames.com/attribute/sheet/attributeId,20/) to get a list from MobyGames.

---

## Human Machines Interface/HMI setup
Check this [section](https://github.com/dosbox-staging/dosbox-staging/wiki/Sound-issues#hmi-setup-with-gus).