- [Introduction](#introduction)
- [Default config file](#default-config-file)
<details>
  <summary>List of game-specific config files</summary>

  - [Al-Qadim: The Genie's Curse](#al-qadim-the-genies-curse)
  - [Another World/Out of This World](#another-world)
  - [Doom](#doom)
  - [Dune 2](#dune-2)
  - [Mad Dog II](#mad-dog-ii)
  - [One Must Fall 2097](#one-must-fall-2097)
  - [Pył](#py%C5%82)
  - [Rise of the Triad: Dark War](#rise-of-the-triad-dark-war)
  - [Under a Killing Moon](#under-a-killing-moon)
  - [Wing Commander 2](#wing-commander-2)
  - [Wolfenstein 3D](#wolfenstein-3d)
  - [Worms](#worms-cd)

</details>

---
# Introduction

The below config files follow the convention detailed in the [FAQ](https://github.com/dosbox-staging/dosbox-staging/wiki/FAQ#configuration) section. The idea is to take advantage of the layered approach to keep files easy to read. Also not to have to edit multiple files in various locations in case of issue.

* First, you _**must have one default config file**_. 
* Second, have _**one config file per game**_ (ie. `<game_name>.conf`) in order to override some values.
* Last, add few lines in the `[autoexec]` section at the bottom of `<game_name>.conf` to tell DOSBox Staging how to launch the game.

To run a game (or a program), simply type in the following command:

```
$ ./dosbox -userconf -conf <game_name>.conf
```

[[Top](Config-file-examples)]

---

# Default config file

It's generated automatically if you launch DOSBox Staging without any parameter and if no such file already exists in the below path. If there's none then it's fine to create one and copy/paste the below examples straight into it. The default config file should be named after either `dosbox-staging.conf` (release build) or `dosbox-staging-git.conf` (debug build). 

Depending on your system, the file can be found at the following locations:

- **Linux**:  `~/.config/dosbox/`
- **macOS**: `~/Library/Preferences/DOSBox/`
- **Windows**: `C:\Users\<username>\AppData\Local\DOSBox\`

**Note**: GNU/Linux users can customize the parent (`.config/`) location by setting the `XDG_CONFIG_HOME` environment variable.

If you're updating DOSBox Staging to the latest release, it would be required to also update the `dosbox-staging.conf`. This will ensure you have all new parameters added. Your _existing settings will be retained_ however extraneous comments will be dropped. At the DOSBox `C:\>` prompt, simply run: 
```
C:\>config -wc
```

### Default config file for various systems
<details>
  <summary>Raspberry Pi (Click to expand)</summary>
 
``` ini
[sdl]
fullscreen       = true
display          = 0
fullresolution   = desktop
windowresolution = default
vsync            = true
vsync_skip       = 9000
output           = texturenb
texture_renderer = opengles2
capture_mouse    = onstart middlerelease
sensitivity      = 100
raw_mouse_input  = false
waitonerror      = true
priority         = auto,auto
mapperfile       = mapper-sdl2-git.map
screensaver      = auto

[dosbox]
language          = 
machine           = svga_s3
captures          = capture
memsize           = 16
vmemsize          = auto
vesa_modes        = compatible
startup_verbosity = quiet

[render]
frameskip          = 0
aspect             = true
monochrome_palette = white
scaler             = none
glshader           = none

[cpu]
core      = dynamic
cputype   = auto
cycles    = auto
cycleup   = 10
cycledown = 20

[mixer]
nosound   = false
rate      = 48000
latency   = 15
negotiate = true

[midi]
mpu401     = none
midiconfig = 
mididevice = none

[fluidsynth]
soundfont = /path to/soundfont.sf2

[mt32]
model  = auto
romdir =

[sblaster]
sbtype  = sb16
sbbase  = 220
irq     = 7
dma     = 1
hdma    = 5
sbmixer = true
oplmode = auto
oplemu  = default

[gus]
gus      = false
gusbase  = 240
gusirq   = 5
gusdma   = 3
ultradir = U:\ULTRASND

[innovation]
sidmodel   = none
sidclock   = default
sidport    = 280
6581filter = 50
8580filter = 50

[speaker]
pcspeaker      = false
pcrate         = 18939
zero_offset    = auto
tandy          = off
tandyrate      = 44100
disney         = false
ps1audio       = false

[joystick]
joysticktype  = auto
timed         = false
autofire      = false
swap34        = false
buttonwrap    = false
circularinput = false
deadzone      = 10

[serial]
serial1       = disabled
serial2       = disabled
serial3       = disabled
serial4       = disabled
phonebookfile = phonebook-git.txt

[dos]
xms            = true
ems            = false
umb            = true
ver            = 5.0
keyboardlayout = auto

[ipx]
ipx = false

[autoexec]
# Lines in this section will be run at startup.
# You can put your MOUNT lines here.
```
</details>

<details>
  <summary>MacOS / Windows</summary>
The default configuration file shipped with DOSBox Staging should cover most applications/gaming scenario.
</details>

[[Top](Config-file-examples)]

---
# Game specific config files

## Al-Qadim: The Genie's Curse
* ensure to have a [default config file](#default-config-file)
* create a dedicated `alqadim.conf` and copy/paste the below
* game has been installed on `/home/pi/roms/pc/games/ALQADIM`
* game does make proper use of [General MIDI](MIDI)
* ensure to set a valid soundfont in `dosbox-staging.conf`

<details>
  <summary>Click to expand!</summary>

``` ini
[midi]
mpu401     = intelligent
mididevice = fluidsynth

[autoexec]
imgmount d /home/pi/roms/pc/isos/alqadim/alqadim.img -t cdrom
mount c /home/pi/roms/pc/games
C:
CD ALQADIM
CALL GENIE.BAT
EXIT
```
</details>

[[Top](Config-file-examples)]

---
## Another World
* ensure to have a [default config file](#default-config-file)
* create a dedicated `another.conf` and copy/paste the below
* game has been installed on `/home/pi/roms/pc/games/ANOTHER`

<details>
  <summary>Click to expand!</summary>

``` ini
[sdl]
capture_mouse = nomouse

[cpu]
cycles = 5000

[mixer]
rate = 22050

[sblaster]
sbtype = sbpro1

[dos]
xms = false

[autoexec]
mount c /home/pi/roms/pc/games
C:
CD ANOTHER
CALL GO.BAT
EXIT
```
</details>

[[Top](Config-file-examples)]

---
## Doom
* ensure to have a [default config file](#default-config-file)
* create a dedicated `doom.conf` and copy/paste the below
* game has been installed on `/home/pi/roms/pc/games/DOOM`
* game does make proper use of [General MIDI](MIDI)
* ensure to set a valid soundfont in `dosbox-staging.conf`

<details>
  <summary>Click to expand!</summary>

``` ini
[sdl]
capture_mouse = nomouse

[midi]
mpu401     = intelligent
mididevice = fluidsynth

[autoexec]
mount c /home/pi/roms/pc/games
C:
CD DOOM
DOOM.EXE
EXIT
```
</details>

[[Top](Config-file-examples)]

---
## Dune 2
* ensure to have a [default config file](#default-config-file)
* create a dedicated `dune2.conf` and copy/paste the below
* game has been installed on `/home/pi/roms/pc/games/DUNE2`
* game does make proper use of [MT-32](MIDI)
* ensure you do have a valid set of MT-32 roms in `dosbox-staging.conf`

<details>
  <summary>Click to expand!</summary>

``` ini
[cpu]
cycles = 15000

[midi]
mpu401     = intelligent
mididevice = mt32

[mt32]
model  = mt32

[joystick]
joysticktype  = none

[autoexec]
mount c /home/pi/roms/pc/games
C:
CD DUNE2
DUNE2.EXE
EXIT
```
</details>

[[Top](Config-file-examples)]

---
## Mad Dog II
* ensure to have a [default config file](#default-config-file)
* create a dedicated `maddog2.conf` and copy/paste the below
* game has been installed on `/home/pi/roms/pc/games/maddog2`

<details>
  <summary>Click to expand!</summary>

``` ini
[cpu]
cycles = 8000

[mixer]
rate = 22050

[sblaster]
sbtype = sbpro1

[autoexec]
imgmount d /home/pi/roms/pc/isos/maddog2/maddog2.iso -t cdrom
mount c /home/pi/roms/pc/games
C:
CD MADDOG2
CALL MADDOG2.BAT
EXIT
```
</details>

[[Top](Config-file-examples)]

---
## One Must Fall 2097
* ensure to have a [default config file](#default-config-file)
* create a dedicated `omf2097.conf` and copy/paste the below
* game has been installed on `/home/pi/roms/pc/games/OMF`
* game does support [Gravis Ultrasound](Gravis-Ultrasound-(GUS)#gus-native-games) natively

<details>
  <summary>Click to expand!</summary>

``` ini
[sblaster]
sbtype  = none
oplmode = none

[gus]
gus = true

[autoexec]
mount c /home/pi/roms/pc/games
C:
CD OMF
OMF.EXE
EXIT
```
</details>

[[Top](Config-file-examples)]

---
## Pył
* ensure to have a [default config file](#default-config-file)
* create a dedicated `pyl.conf` and copy/paste the below
* game has been installed on `/home/pi/roms/pc/games/PYL`

<details>
  <summary>Click to expand!</summary>

``` ini
[dosbox]
memsize = 48

[cpu]
cycles  = 100000

[dos]
xms = true
ems = false
umb = false

[autoexec]
mount c /home/pi/roms/pc/games
C:
CD PYL
PYLDEMO.EXE -V6
```
</details>

<details>
  <summary>Supported flags. Click to expand!</summary>

``` ini
Sound options: 
 -AUTO : autodetection (default)
 -NOSOUND : no sound
 -SB -SB20 -SBPRO -SB16 : sound card type
 -A210 -A220 -A230 -A240 -A50 -A260 -A280 : sound card port address
 -I2 -I3 -I4 -I5 -I6 -I7 -I8 -I9 -I10: sound card irq
 -D0 -D1 -D3 : sound card low dma channel
 -H5 -H6 -H7 : sound card hi dma channel
Graphic options: 
 -V0 : auto detect graphics (default)
 -V1 : 3DFX Voodoo 640x480 16bpp
 -V2 : VESA 2.0 linear buffer 640x480 16bpp
 -V3 : VESA 1.2 banked buffer 640x480 16bpp
 -V4 : Null driver 640x480 16bpp
 -V5 : VESA 2.0 linear buffer 320x200 16bpp
 -V6 : VESA 1.2 banked buffer 320x200 16bpp
Game options: 
 -L levelname    : start game with this level
 -LN levelnumber : start game with this level
 -S slotnumber   : load game from this savegame slot
 -LAN language   : language version
                     polish (default)
                     english
 -SAVE           : save demo file [for current level]
 -PLAY           : load and use demo file [for current level]
 -RECORD path    : create screenshots from each frame
                   [or press X in game for sigle frame]
```
</details>

[[Top](Config-file-examples)]

---
## Rise of the Triad: Dark War
* ensure to have a [default config file](#default-config-file)
* create a dedicated `rott.conf` and copy/paste the below
* game has been installed on `/home/pi/roms/pc/games/ROTT`
* game does support [Gravis Ultrasound](Gravis-Ultrasound-(GUS)#ultramid-games) via UltraMID

<details>
  <summary>Click to expand!</summary>

``` ini
[sblaster]
sbtype  = none
oplmode = none

[gus]
gus = true
ultradir = u:\ultrasnd

[autoexec]
mount c /home/pi/roms/pc/games
mount u /home/pi/roms/pc/utils
C:
CD ROTT
ROTT.EXE
EXIT
```
</details>

[[Top](Config-file-examples)]

---
## Under a Killing Moon
* ensure to have a [default config file](#default-config-file)
* create a dedicated `uakm.conf` and copy/paste the below
* game has been installed on `/home/pi/roms/pc/games/UAKM`
* game does make proper use of [General MIDI](MIDI)
* ensure to set a valid soundfont in `dosbox-staging.conf`
* game does support multiple CD-ROM drives

<details>
  <summary>Click to expand!</summary>

``` ini
[midi]
mpu401     = intelligent
mididevice = fluidsynth

[joystick]
joysticktype  = none

[autoexec]
imgmount d /home/pi/roms/pc/isos/uakm/uakm1.cue -t cdrom
imgmount e /home/pi/roms/pc/isos/uakm/uakm2.cue -t cdrom
imgmount f /home/pi/roms/pc/isos/uakm/uakm3.cue -t cdrom
imgmount g /home/pi/roms/pc/isos/uakm/uakm4.cue -t cdrom
mount c /home/pi/roms/pc/games
C:
CD UAKM
MOON.EXE
EXIT
```
</details>

[[Top](Config-file-examples)]

---
## Wing Commander 2
* ensure to have a [default config file](#default-config-file)
* create a dedicated `wingc2.conf` and copy/paste the below
* game has been installed on `/home/pi/roms/pc/games/WINGC2`
* game does make proper use of [MT-32](MIDI)
* ensure you do have a valid set of MT-32 roms in `dosbox-staging.conf`
* notice the `cycles = 4000` to ensure proper game speed.

<details>
  <summary>Click to expand!</summary>

``` ini
[cpu]
cycles = 4000

[midi]
mpu401     = intelligent
mididevice = mt32

[mt32]
model  = mt32

[dos]
xms    = true
ems    = true
umb    = true

[autoexec]
mount c /home/pi/roms/pc/games
C:
CD WINGC2
CALL WC2.BAT
EXIT
```
</details>

[[Top](Config-file-examples)]

---
## Wolfenstein 3D
* ensure to have a [default config file](#default-config-file)
* create a dedicated `wolf3d.conf` and copy/paste the below
* game has been installed on `/home/pi/roms/pc/games/WOLF3D`
* `cycles = auto` could actually cause the game to run slower than expected. Let's rely on fixed cycles instead.
* notice the [`AUTOTYPE`](https://github.com/dosbox-staging/dosbox-staging/wiki/AUTOTYPE-Howto) command to bypass setup screen automatically.

<details>
  <summary>Click to expand!</summary>

``` ini
[sdl]
capture_mouse = nomouse

[cpu]
cycles = 30000

[autoexec]
mount c /home/pi/roms/pc/games
C:
CD WOLF3D
AUTOTYPE -w 2 enter
WOLF3D.EXE
EXIT
```
</details>

[[Top](Config-file-examples)]

---
## Worms (CD)
* ensure to have a [default config file](#default-config-file)
* create a dedicated `worms.conf` and copy/paste the below
* game has been installed on `/home/pi/roms/pc/games/WORMS`
* `cycles = auto` could actually cause the game to run slower than expected. Let's rely on fixed cycles instead.
* also to prevent sound issue it's best to rely on SoundBlaster (default).

<details>
  <summary>Click to expand!</summary>

``` ini
[cpu]
core = normal
cycles = 15000

[autoexec]
imgmount d /home/pi/roms/pc/isos/worms/worms.cue -t cdrom
mount c /home/pi/roms/pc/games
C:
CD WORMS
WORMS.EXE
EXIT
```
</details>

[[Top](Config-file-examples)]

---