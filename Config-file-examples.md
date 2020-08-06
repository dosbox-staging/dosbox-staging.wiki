- [Introduction](#introduction)
- [Default config file](#default-config-file)
- [Game specific config files](#game-specific-config-files)
  - [Al-Qadim: The Genie's Curse](#al-qadim-the-genies-curse)
  - [Rise of the Triad](#rise-of-the-triad-rott)
  - [Wing Commander 2](#wing-commander-2)
  - [Wolfenstein 3D](#wolfenstein-3d)


---
# Introduction

The below config files follow the convention detailed on the [Config file FAQ](Config-file-FAQ) section of this wiki. The idea is to take advantage of the layered approach to keep files easy to read. Also to not have to edit multiple files in various locations in case of issue.

* You _**must have a default config file**_ first. 
* Then create _**one config file per game**_ (ie. `<game_name>.conf`) to override some values.
* Last add few lines in the `[autoexec]` section at the bottom to tell dosbox-staging how to launch the game.

To run a game (or a program), simply type in the following command:

```
$ ./dosbox-staging -userconf -conf <game_name>.conf
```

---

# Default config file

The file is located under `~/.config/dosbox/` (Linux), `~/Library/Preferences/DOSBox/` (macOS) or `C:\Users\<username>\AppData\Local\DOSBox\` (Windows). It should be named after either `dosbox-staging.conf` or `dosbox-staging-git.conf`. It can be generated automatically if you launch dosbox-staging without any parameter and if no such file already exists in that path. If there's none it's fine to create one and copy/paste the below into it.

<details>
  <summary>Click to expand! (Raspberry Pi)</summary>

```
[sdl]
fullscreen       = true
display          = 0
fullresolution   = desktop
windowresolution = original
output           = texturenb
texture_renderer = opengles2
capture_mouse    = onstart middlerelease
sensitivity      = 100
waitonerror      = true
priority         = higher,normal
mapperfile       = mapper-sdl2-git.map

[dosbox]
language = 
machine  = vesa_nolfb
captures = capture
memsize  = 16

[render]
frameskip = 0
aspect    = true
scaler    = none
glshader  = none

[cpu]
core      = dynamic
cputype   = auto
cycles    = auto
cycleup   = 10
cycledown = 20

[mixer]
nosound   = false
rate      = 44100
blocksize = 1024
prebuffer = 25

[midi]
mpu401     = intelligent
mididevice = alsa
midiconfig = 128:0

[sblaster]
sbtype  = sb16
sbbase  = 220
irq     = 7
dma     = 1
hdma    = 5
sbmixer = true
oplmode = auto
oplemu  = default
oplrate = 44100

[gus]
gus      = false
gusrate  = 44100
gusbase  = 240
gusirq   = 5
gusdma   = 3
ultradir = U:\ULTRASND

[speaker]
pcspeaker = false
pcrate    = 44100
tandy     = off
tandyrate = 44100
disney    = false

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
keyboardlayout = auto

[ipx]
ipx = false

[autoexec]
# Lines in this section will be run at startup.
# You can put your MOUNT lines here.
```
</details>

---
# Game specific config files

## Al-Qadim: The Genie's Curse
* create a dedicated `alqadim.conf` and copy/paste the below
* game has been installed on `/home/pi/roms/pc/games/ALQADIM`
* game makes use of [Gravis Ultrasound](Gravis-Ultrasound-(GUS))...
* ...thus Sound Blaster has been disabled and the GUS driver folder has to be mounted
* notice the CD image is being mounted with the `imgmount` command.

<details>
  <summary>Click to expand!</summary>

```
[sblaster]
sbtype  = none

[gus]
gus      = true
gusrate  = 44100
gusbase  = 240
gusirq   = 5
gusdma   = 3
ultradir = U:\ULTRASND

[autoexec]
mount u /home/pi/roms/pc/utils
imgmount d /home/pi/roms/pc/games/alqadim/alqadim.img -t iso
mount c /home/pi/roms/pc/games
C:
CD ALQADIM
CALL GENIE.BAT
EXIT
```
</details>

## Rise of the Triad (ROTT)
* create a dedicated `rott.conf` and copy/paste the below
* game has been installed on `/home/pi/roms/pc/games/ROTT`
* game makes use of [Gravis Ultrasound](Gravis-Ultrasound-(GUS))...
* ...thus Sound Blaster has been disabled and the GUS driver folder has to be mounted

<details>
  <summary>Click to expand!</summary>

```
[sblaster]
sbtype  = none

[gus]
gus      = true
gusrate  = 44100
gusbase  = 240
gusirq   = 5
gusdma   = 3
ultradir = U:\ULTRASND

[autoexec]
mount u /home/pi/RetroPie/roms/pc/utils
mount c /home/pi/RetroPie/roms/pc/games
C:
CD ROTT
ROTT.EXE
EXIT
```
</details>

## Wing Commander 2
* create a dedicated `wingc2.conf` and copy/paste the below
* game has been installed on `/home/pi/roms/pc/games/WINGC2`
* notice the `cycles = fixed 4000` to ensure normal game speed.

<details>
  <summary>Click to expand!</summary>

```
[cpu]
cycles = fixed 4000

[dos]
xms            = true
ems            = true
umb            = true

[autoexec]
mount c /home/pi/RetroPie/roms/pc/games
C:
CD WINGC2
CALL WC2.BAT
EXIT
```
</details>

## Wolfenstein 3D
* create a dedicated `wolf3d.conf` and copy/paste the below
* game has been installed on `/home/pi/roms/pc/games/WOLF3D`
* notice the [`AUTOTYPE`](https://github.com/dosbox-staging/dosbox-staging/wiki/AUTOTYPE-Howto) command to bypass setup screen automatically.

<details>
  <summary>Click to expand!</summary>

```
[autoexec]
mount c /home/pi/roms/pc/games
C:
CD WOLF3D
AUTOTYPE -w 2 enter
WOLF3D.EXE
EXIT
```
</details>