- [Introduction](#introduction)
- [Default config file](#default-config-file)
- [Game specific config files](#game-specific-config-files)
  - [Al-Qadim: The Genie's Curse](#al-qadim-the-genies-curse)
  - [MDK](#mdk)
  - [Rise of the Triad](#rise-of-the-triad-rott)
  - [Under a Killing Moon](#under-a-killing-moon)
  - [Wing Commander 2](#wing-commander-2)
  - [Wolfenstein 3D](#wolfenstein-3d)


---
# Introduction

The below config files follow the convention detailed on the [Config file FAQ](Config-file-FAQ) section of this wiki. The idea is to take advantage of the layered approach to keep files easy to read. Also to not have to edit multiple files in various locations in case of issue.

* First, you _**must have one default config file**_. 
* Second, have _**one config file per game**_ (ie. `<game_name>.conf`) in order to override some values.
* Last, add few lines in the `[autoexec]` section at the bottom to tell DOSBox Staging how to launch the game.

To run a game (or a program), simply type in the following command:

```
$ ./dosbox-staging -userconf -conf <game_name>.conf
```

---

# Default config file

The file is located under `~/.config/dosbox/` (Linux), `~/Library/Preferences/DOSBox/` (macOS) or `C:\Users\<username>\AppData\Local\DOSBox\` (Windows). It should be named after either `dosbox-staging.conf` or `dosbox-staging-git.conf`. 

It can be generated automatically if you launch DOSBox Staging without any parameter and if no such file already exists in that path. If there's none it's fine to create one and copy/paste the below into it.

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
language          = 
machine           = vesa_nolfb
captures          = capture
memsize           = 16
startup_verbosity = low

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
mpu401     = none
mididevice = none
midiconfig = 128:0

[fluidsynth]
soundfont     = /path to/soundfont.sf2
fluid_rate    = 44100
synth_threads = 2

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
ultradir = u:\ultrasnd

[speaker]
pcspeaker      = false
pcrate         = 44100
pc_zero_offset = auto
tandy          = off
tandyrate      = 44100
disney         = false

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

---
# Game specific config files

## Al-Qadim: The Genie's Curse
* create a dedicated `alqadim.conf` and copy/paste the below
* game has been installed on `/home/pi/roms/pc/games/ALQADIM`
* game makes use of [Gravis Ultrasound](Gravis-Ultrasound-(GUS))...
* ...thus Sound Blaster has been disabled and the GUS driver folder has to be mounted

<details>
  <summary>Click to expand!</summary>

```
[sblaster]
sbtype  = none
oplmode = none

[gus]
gus      = true
ultradir = u:\ultrasnd

[autoexec]
imgmount d /home/pi/roms/pc/games/alqadim/alqadim.img -t cdrom
mount c /home/pi/roms/pc/games
mount u /home/pi/roms/pc/utils
C:
CD ALQADIM
CALL GENIE.BAT
EXIT
```
</details>

## MDK
* create a dedicated `mdk.conf` and copy/paste the below
* game has been installed on `/home/pi/roms/pc/games/MDK`
* game makes proper use of [Gravis Ultrasound](Gravis-Ultrasound-(GUS))...
* ...thus Sound Blaster has been disabled

<details>
  <summary>Click to expand! (Raspberry 4)</summary>

```
[dosbox]
machine = svga_s3

[cpu]
cycles  = 150000

[sblaster]
sbtype  = none
oplmode = none

[gus]
gus      = true
ultradir = u:\ultrasnd

[autoexec]
imgmount d /home/pi/RetroPie/roms/pc/isos/mdk/MDK.iso -t cdrom
mount c /home/pi/RetroPie/roms/pc/games
mount u /home/pi/RetroPie/roms/pc/utils
C:
CD MDK
MDK.EXE
EXIT
```
</details>

## Rise of the Triad (ROTT)
* create a dedicated `rott.conf` and copy/paste the below
* game has been installed on `/home/pi/roms/pc/games/ROTT`
* game makes proper use of [Gravis Ultrasound](Gravis-Ultrasound-(GUS))...
* ...thus Sound Blaster has been disabled

<details>
  <summary>Click to expand!</summary>

```
[sblaster]
sbtype  = none
oplmode = none

[gus]
gus = true

[autoexec]
mount c /home/pi/RetroPie/roms/pc/games
C:
CD ROTT
ROTT.EXE
EXIT
```
</details>

## Under a Killing Moon
* create a dedicated `uakm.conf` and copy/paste the below
* game has been installed on `/home/pi/roms/pc/games/uakm`
* game does make proper use of [General MIDI](MIDI)
* ensure to set a valid soundfont in `dosbox-staging-git.conf`
* game does support multiple CD-ROM drives

<details>
  <summary>Click to expand!</summary>

```
[midi]
mpu401     = intelligent
mididevice = fluidsynth
midiconfig = 128:0

[joystick]
joysticktype  = none

[autoexec]
imgmount d /home/pi/RetroPie/roms/pc/isos/uakm/uakm1.cue -t cdrom
imgmount e /home/pi/RetroPie/roms/pc/isos/uakm/uakm2.cue -t cdrom
imgmount f /home/pi/RetroPie/roms/pc/isos/uakm/uakm3.cue -t cdrom
imgmount g /home/pi/RetroPie/roms/pc/isos/uakm/uakm4.cue -t cdrom
mount c /home/pi/RetroPie/roms/pc/games
C:
CD UAKM
MOON.EXE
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