Below are some config files examples. Those are "full" and include all sections, this might not be the smartest way as config files can be used in a "layered" fashion. Please refer to [Config file FAQ](Config-file-FAQ) section from this wiki to learn more.


# Al-Qadim: The Genie's Curse
* this conf will work just fine with a Raspberry Pi3 (most likely with any Pi's)
* assuming this folder for games to be installed `/home/pi/roms/pc/games`
* assuming game files have been copied under `/home/pi/roms/pc/games/ALQADIM`
* notice this game makes use of [Gravis Ultrasound](Gravis-Ultrasound-(GUS))
* therefore Sound Blaster has been disabled `sbtype  = none` and the GUS driver folder has to be mounted
* notice the CD image has to be mounted via the `imgmount` command for the game to properly run
<details>
  <summary>Click to expand!</summary>

```
[sdl]
fullscreen       = true
fullresolution   = desktop
windowresolution = desktop
output           = texture
texture_renderer = auto
capture_mouse    = seamless middlerelease
sensitivity      = 100
waitonerror      = true
priority         = higher,normal
mapperfile       = mapper-SVN.map

[dosbox]
language = 
machine  = svga_s3
captures = capture
memsize  = 16

[render]
frameskip = 0
aspect    = true
scaler = none

[cpu]
core = dynamic
cputype   = auto
cycles = max 95% limit 34000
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
sbtype  = none
sbbase  = 220
irq     = 7
dma     = 1
hdma    = 5
sbmixer = true
oplmode = auto
oplemu  = default
oplrate = 44100

[gus]
gus      = true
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
serial1 = disabled
serial2 = disabled
serial3 = disabled
serial4 = disabled

[dos]
xms            = true
ems            = false
umb            = true
keyboardlayout = auto

[ipx]
ipx = false

[autoexec]
mount u /home/pi/RetroPie/roms/pc/utils
imgmount d /home/pi/RetroPie/roms/pc/games/alqadim/alqadim.img -t iso
mount c /home/pi/RetroPie/roms/pc/games
C:
CD ALQADIM
CALL GENIE.BAT
EXIT
```
</details>

# Wolfenstein 3D
* this conf will work just fine with a Raspberry Pi3 (most likely with any Pi's)
* assuming this folder for games to be installed `/home/pi/roms/pc/games`
* assuming Wolfenstein files have been copied under `/home/pi/roms/pc/games/WOLF3D`
* notice the AUTOTYPE command to bypass setup screen in the `[autoexec]` section at the bottom
<details>
  <summary>Click to expand!</summary>

```
[sdl]
fullscreen       = true
fullresolution   = desktop
windowresolution = desktop
output           = texture
texture_renderer = auto
capture_mouse    = seamless middlerelease
sensitivity      = 100
waitonerror      = true
priority         = higher,normal
mapperfile       = mapper-SVN.map

[dosbox]
language = 
machine  = svga_s3
captures = capture
memsize  = 16

[render]
frameskip = 0
aspect    = true
scaler = none

[cpu]
core = dynamic
cputype   = auto
cycles = max 95% limit 34000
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
ultradir = C:\ULTRASND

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
serial1 = disabled
serial2 = disabled
serial3 = disabled
serial4 = disabled

[dos]
xms            = true
ems            = false
umb            = true
keyboardlayout = auto

[ipx]
ipx = false

[autoexec]
mount c /home/pi/roms/pc/games
C:
CD WOLF3D
AUTOTYPE -w 2 enter
WOLF3D.EXE
EXIT
```
</details>

# Wing Commander 2
* this conf will work just fine with a Raspberry Pi3
* assuming this folder for games to be installed `/home/pi/roms/pc/games`
* assuming game files have been copied under `/home/pi/roms/pc/games/WINGC2`
* notice the `cycles = fixed 4000` in the `[cpu]` section to ensure normal game speed.
<details>
  <summary>Click to expand!</summary>

```
[sdl]
fullscreen       = true
fullresolution   = desktop
windowresolution = desktop
output           = texture
texture_renderer = auto
capture_mouse    = seamless middlerelease
sensitivity      = 100
waitonerror      = true
priority         = higher,normal
mapperfile       = mapper-SVN.map

[dosbox]
language = 
machine  = svga_s3
captures = capture
memsize  = 16

[render]
frameskip = 0
aspect    = true
scaler = none

[cpu]
core = dynamic
cputype   = auto
cycles = fixed 4000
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
ultradir = C:\ULTRASND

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
serial1 = disabled
serial2 = disabled
serial3 = disabled
serial4 = disabled

[dos]
xms            = true
ems            = true
umb            = true
keyboardlayout = auto

[ipx]
ipx = false

[autoexec]
mount c /home/pi/roms/pc/games
C:
CD WINGC2
CALL WC2.BAT
EXIT
```
</details>