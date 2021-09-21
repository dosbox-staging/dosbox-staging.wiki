- [Introduction](#introduction)
- [Global config file](#global-config-file)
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

* First, you _**must have one global config file**_. 
* Second, have _**one config file per game**_ (ie. `<game_name>.conf`) in order to override some values.
* Last, add few lines in the `[autoexec]` section at the bottom of `<game_name>.conf` to tell DOSBox Staging how to launch the game.

To run a game (or a program), simply type in the following command:

```
$ ./dosbox -userconf -conf <game_name>.conf
```

Starting with DOSBox Staging **0.78** the `-userconf` parameter is now considered default and should not be specified. You just need to type:
```
$ ./dosbox -conf <game_name>.conf
```

[[Top](Config-file-examples)]

---

# Global config file

It's generated automatically if you launch DOSBox Staging without any parameter and if no such file already exists in the below path. If there's none then it's fine to create one and copy/paste the below examples straight into it. The global config file should be named after either `dosbox-staging.conf` (release build) or `dosbox-staging-git.conf` (debug build). 

Depending on your system, the file can be found at the following locations:

- **Linux**:  `~/.config/dosbox/`
- **macOS**: `~/Library/Preferences/DOSBox/`
- **Windows**: `C:\Users\<username>\AppData\Local\DOSBox\`

**Note**: GNU/Linux users can customize the parent (`.config/`) location by setting the `XDG_CONFIG_HOME` environment variable.

If you're updating DOSBox Staging to the latest release, it would be required to also update `dosbox-staging.conf`. This will ensure you have all new parameters added. Your _existing settings will be retained_ however extraneous comments will be dropped. At the DOSBox `C:\>` prompt, simply type: 
```
C:\>config -wc
```

### Global config files for various systems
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
The default configuration file shipped with DOSBox Staging should cover most applications/gaming scenario for these OS.

```
[sdl]
#       fullscreen: Start directly in fullscreen.
#                   Run INTRO and see Special Keys for window control hotkeys.
#          display: Number of display to use; values depend on OS and user settings.
#   fullresolution: What resolution to use for fullscreen: 'original', 'desktop'
#                   or a fixed size (e.g. 1024x768).
# windowresolution: Set window size when running in windowed mode:
#                     default:   Select the best option based on your
#                                environment and other settings.
#                     small, medium, or large (or s, m, l):
#                                Size the window relative to the desktop.
#                     <custom>:  Scale the window to the given dimensions in
#                                WxH format. For example: 1024x768.
#                                Scaling is not performed for output=surface.
#            vsync: Synchronize with display refresh rate if supported. This can
#                   reduce flickering and tearing, but may also impact performance.
#       vsync_skip: Number of microseconds to allow rendering to block before skipping the next frame.
#           output: What video system to use for output.
#                   Possible values: surface, texture, texturenb, texturepp, opengl, openglnb, openglpp.
# texture_renderer: Choose a renderer driver when using a texture output mode.
#                   Use texture_renderer=auto for an automatic choice.
#                   Possible values: auto, opengl, opengles2, software.
#    capture_mouse: Choose a mouse control method:
#                      onclick:        Capture the mouse when clicking inside the window.
#                      onstart:        Capture the mouse immediately on start.
#                      seamless:       Never cature the mouse; let it move seamlessly.
#                      nomouse:        Hide the mouse and don't send input to the game.
#                   Choose how middle-clicks are handled (second parameter):
#                      middlegame:     Middle-clicks are sent to the game.
#                      middlerelease:  Middle-click will release the captured mouse.
#                   Defaults (if not present or incorrect): seamless middlerelease
#                   Possible values: seamless, onclick, onstart, nomouse.
#      sensitivity: Mouse sensitivity. The optional second parameter specifies vertical sensitivity (e.g. 100,-50).
#  raw_mouse_input: Enable this setting to bypass your operating system's mouse
#                   acceleration and sensitivity settings. This works in
#                   fullscreen or when the mouse is captured in window mode.
#      waitonerror: Wait before closing the console if dosbox has an error.
#         priority: Priority levels for dosbox. Second entry behind the comma is for when dosbox is not focused/minimized.
#                   pause is only valid for the second entry. auto disables priority levels and uses OS defaults
#                   Possible values: auto, lowest, lower, normal, higher, highest, pause.
#       mapperfile: File used to load/save the key/event mappings from.
#                   Resetmapper only works with the default value.
#      screensaver: Use 'allow' or 'block' to override the SDL_VIDEO_ALLOW_SCREENSAVER
#                   environment variable (which usually blocks the OS screensaver
#                   while the emulator is running).
#                   Possible values: auto, allow, block.

fullscreen       = false
display          = 0
fullresolution   = desktop
windowresolution = default
vsync            = false
vsync_skip       = 7000
output           = opengl
texture_renderer = auto
capture_mouse    = seamless middlerelease
sensitivity      = 100
raw_mouse_input  = false
waitonerror      = true
priority         = auto,auto
mapperfile       = mapper-sdl2-0.78.0.map
screensaver      = auto

[dosbox]
#          language: Select another language file.
#           machine: The type of machine DOSBox tries to emulate.
#                    Possible values: hercules, cga, cga_mono, tandy, pcjr, ega, vgaonly, svga_s3, svga_et3000, svga_et4000, svga_paradise, vesa_nolfb, vesa_oldvbe.
#          captures: Directory where things like wave, midi, screenshot get captured.
#           memsize: Amount of memory DOSBox has in megabytes.
#                    This value is best left at its default to avoid problems with some games,
#                    though few games might require a higher value.
#                    There is generally no speed advantage when raising this value.
#          vmemsize: Video memory in MiB (1-8) or KiB (256 to 8192). 'auto' uses the default per video adapter.
#                    Possible values: auto, 1, 2, 4, 8, 256, 512, 1024, 2048, 4096, 8192.
#        vesa_modes: Controls the selection of VESA 1.2 and 2.0 modes offered:
#                      compatible   A tailored selection that maximizes game compatibility.
#                                   This is recommended along with 4 or 8 MB of video memory.
#                      all          Offers all modes for a given video memory size, however
#                                   some games may not use them properly (flickering) or may need
#                                   more system memory (mem = ) to use them.
#                    Possible values: compatible, all.
# startup_verbosity: Controls verbosity prior to displaying the program:
#                    Verbosity   | Splash | Welcome | Early stdout
#                    high        |  yes   |   yes   |    yes
#                    medium      |  no    |   yes   |    yes
#                    low         |  no    |   no    |    yes
#                    quiet       |  no    |   no    |    no
#                    splash_only |  yes   |   no    |    no
#                    auto        | 'low' if exec or dir is passed, otherwise 'high'
#                    Possible values: high, medium, low, splash_only, quiet, auto.

language          = 
machine           = svga_s3
captures          = capture
memsize           = 16
vmemsize          = auto
vesa_modes        = compatible
startup_verbosity = auto

[render]
#          frameskip: How many frames DOSBox skips before drawing one.
#             aspect: Scales the vertical resolution to produce a 4:3 display aspect
#                     ratio, matching that of the original standard-definition monitors
#                     for which the majority of DOS games were designed. This setting
#                     only affects video modes that use non-square pixels, such as
#                     320x200 or 640x400; where as square-pixel modes, such as 640x480
#                     and 800x600, will be displayed as-is.
# monochrome_palette: Select default palette for monochrome display.
#                     Works only when emulating hercules or cga_mono.
#                     You can also cycle through available colours using F11.
#                     Possible values: white, paperwhite, green, amber.
#             scaler: Scaler used to enlarge/enhance low resolution modes.
#                     If 'forced' is appended, then the scaler will be used even if
#                     the result might not be desired.
#                     Note that some scalers may use black borders to fit the image
#                     within your configured display resolution. If this is
#                     undesirable, try either a different scaler or enabling
#                     fullresolution output.
#                     Possible values: none, normal2x, normal3x, advmame2x, advmame3x, advinterp2x, advinterp3x, hq2x, hq3x, 2xsai, super2xsai, supereagle, tv2x, tv3x, rgb2x, rgb3x, scan2x, scan3x.
#           glshader: Either 'none' or a GLSL shader name. Works only with
#                     OpenGL output.  Can be either an absolute path, a file
#                     in the 'glshaders' subdirectory of the DOSBox
#                     configuration directory, or one of the built-in shaders:
#                     advinterp2x, advinterp3x, advmame2x, advmame3x,
#                     crt-easymode-flat, crt-fakelottes-flat, rgb2x, rgb3x,
#                     scan2x, scan3x, tv2x, tv3x, sharp (default).

frameskip          = 0
aspect             = true
monochrome_palette = white
scaler             = none
glshader           = default

[cpu]
#      core: CPU Core used in emulation. auto will switch to dynamic if available and
#            appropriate.
#            Possible values: auto, dynamic, normal, simple.
#   cputype: CPU Type used in emulation. auto is the fastest choice.
#            Possible values: auto, 386, 386_slow, 486_slow, pentium_slow, 386_prefetch.
#    cycles: Number of instructions DOSBox tries to emulate each millisecond.
#            Setting this value too high results in sound dropouts and lags.
#            Cycles can be set in 3 ways:
#              'auto'          tries to guess what a game needs.
#                              It usually works, but can fail for certain games.
#              'fixed #number' will set a fixed number of cycles. This is what you usually
#                              need if 'auto' fails (Example: fixed 4000).
#              'max'           will allocate as much cycles as your computer is able to
#                              handle.
#            Possible values: auto, fixed, max.
#   cycleup: Number of cycles added or subtracted with speed control hotkeys.
#            Run INTRO and see Special Keys for list of hotkeys.
# cycledown: Setting it lower than 100 will be a percentage.

core      = auto
cputype   = auto
cycles    = auto
cycleup   = 10
cycledown = 20

[mixer]
#   nosound: Enable silent mode, sound is still emulated though.
#      rate: Mixer sample rate, setting any device's rate higher than this will probably lower their sound quality.
#            Possible values: 44100, 48000, 32000, 22050, 16000, 11025, 8000, 49716.
#   latency: Desired audio latency in milliseconds. Range is 1-100.
# negotiate: Allow system audio driver to negotiate optimal rate and latency
#            as close to the specified values as possible.

nosound   = false
rate      = 48000
latency   = 15
negotiate = true

[midi]
# mididevice: Device that will receive the MIDI data (from the emulated MIDI
#             interface - MPU-401). Choose one of the following:
#             'fluidsynth', to use the built-in MIDI synthesizer. See the
#                    [fluidsynth] section for detailed configuration.
#             'mt32', to use the built-in Roland MT-32 synthesizer.
#                    See the [mt32] section for detailed configuration.
#             'auto', to use the first working external MIDI player. This
#                    might be a software synthesizer or physical device.
#             Possible values: auto, oss, alsa, fluidsynth, mt32, none.
# midiconfig: Configuration options for the selected MIDI interface.
#             This is usually the id or name of the MIDI synthesizer you want
#             to use (find the id/name with DOS command 'mixer /listmidi').
#             - This option has no effect when using the built-in synthesizers
#               (mididevice = fluidsynth or mt32).
#             - When using ALSA, use Linux command 'aconnect -l' to list open
#               MIDI ports, and select one (for example 'midiconfig=14:0'
#               for sequencer client 14, port 0).
#             - If you're using a physical Roland MT-32 with revision 0 PCB,
#               the hardware may require a delay in order to prevent its
#               buffer from overflowing. In that case, add 'delaysysex',
#               for example: 'midiconfig=2 delaysysex'.
#             See the README/Manual for more details.
#     mpu401: Type of MPU-401 to emulate.
#             Possible values: intelligent, uart, none.

mididevice = auto
midiconfig = 
mpu401     = intelligent

[fluidsynth]
# soundfont: Path to a SoundFont file in .sf2 format. You can use an
#            absolute or relative path, or the name of an .sf2 inside
#            the 'soundfonts' directory within your DOSBox configuration
#            directory.
#            An optional percentage will scale the SoundFont's volume.
#            For example: 'soundfont.sf2 50' will attenuate it by 50 percent.
#            The scaling percentage can range from 1 to 500.

soundfont = default.sf2

[mt32]
#  model: Model of synthesizer to use.
#         'auto' picks the first model with available ROMs, in order as listed.
#         'cm32l' and 'mt32' pick the first model of their type, in the order listed.
#         'mt32_old' and 'mt32_new' are aliases for 1.07 and 2.04, respectively.
#         Possible values: auto, cm32l, cm32l_102, cm32l_100, mt32, mt32_old, mt32_107, mt32_106, mt32_105, mt32_104, mt32_bluer, mt32_new, mt32_204.
# romdir: The directory containing ROMs for one or more models.
#         The directory can be absolute or relative, or leave it blank to
#         use the 'mt32-roms' directory in your DOSBox configuration
#         directory. Other common system locations will be checked as well.
#         ROM files inside this directory may include any of the following:
#           - MT32_CONTROL.ROM and MT32_PCM.ROM, for the 'mt32' model.
#           - CM32L_CONTROL.ROM and CM32L_PCM.ROM, for the 'cm32l' model.
#           - Unzipped MAME MT-32 and CM-32L ROMs, for the versioned models.
#         

model  = auto
romdir = 

[sblaster]
#  sbtype: Type of Sound Blaster to emulate. 'gb' is Game Blaster.
#          Possible values: sb1, sb2, sbpro1, sbpro2, sb16, gb, none.
#  sbbase: The IO address of the Sound Blaster.
#          Possible values: 220, 240, 260, 280, 2a0, 2c0, 2e0, 300.
#     irq: The IRQ number of the Sound Blaster.
#          Possible values: 7, 5, 3, 9, 10, 11, 12.
#     dma: The DMA number of the Sound Blaster.
#          Possible values: 1, 5, 0, 3, 6, 7.
#    hdma: The High DMA number of the Sound Blaster.
#          Possible values: 1, 5, 0, 3, 6, 7.
# sbmixer: Allow the Sound Blaster mixer to modify the DOSBox mixer.
# oplmode: Type of OPL emulation. On 'auto' the mode is determined by 'sbtype'.
#          All OPL modes are AdLib-compatible, except for 'cms'.
#          Possible values: auto, cms, opl2, dualopl2, opl3, opl3gold, none.
#  oplemu: Provider for the OPL emulation. 'compat' provides better quality,
#          'nuked' is the default and most accurate (but the most CPU-intensive).
#          Possible values: default, compat, fast, mame, nuked.

sbtype  = sb16
sbbase  = 220
irq     = 7
dma     = 1
hdma    = 5
sbmixer = true
oplmode = auto
oplemu  = default

[gus]
#      gus: Enable Gravis UltraSound emulation.
#  gusbase: The IO base address of the Gravis UltraSound.
#           Possible values: 240, 220, 260, 280, 2a0, 2c0, 2e0, 300.
#   gusirq: The IRQ number of the Gravis UltraSound.
#           Possible values: 5, 3, 7, 9, 10, 11, 12.
#   gusdma: The DMA channel of the Gravis UltraSound.
#           Possible values: 3, 0, 1, 5, 6, 7.
# ultradir: Path to UltraSound directory. In this directory
#           there should be a MIDI directory that contains
#           the patch files for GUS playback. Patch sets used
#           with Timidity should work fine.

gus      = false
gusbase  = 240
gusirq   = 5
gusdma   = 3
ultradir = C:\ULTRASND

[innovation]
#   sidmodel: Model of chip to emulate in the Innovation SSI-2001 card:
#              - auto:  Selects the 6581 chip.
#              - 6581:  The original chip, known for its bassy and rich character.
#              - 8580:  A later revision that more closely matched the SID specification.
#                       It fixed the 6581's DC bias and is less prone to distortion.
#                       The 8580 is an option on reproduction cards, like the DuoSID.
#              - none:  Disables the card.
#             Possible values: auto, 6581, 8580, none.
#   sidclock: The SID chip's clock frequency, which is jumperable on reproduction cards.
#              - default: uses 0.895 MHz, per the original SSI-2001 card.
#              - c64ntsc: uses 1.023 MHz, per NTSC Commodore PCs and the DuoSID.
#              - c64pal:  uses 0.985 MHz, per PAL Commodore PCs and the DuoSID.
#              - hardsid: uses 1.000 MHz, available on the DuoSID.
#             Possible values: default, c64ntsc, c64pal, hardsid.
#    sidport: The IO port address of the Innovation SSI-2001.
#             Possible values: 240, 260, 280, 2a0, 2c0.
# 6581filter: The SID's analog filtering meant that each chip was physically unique.
#             Adjusts the 6581's filtering strength as a percent from 0 to 100.
# 8580filter: Adjusts the 8580's filtering strength as a percent from 0 to 100.

sidmodel   = none
sidclock   = default
sidport    = 280
6581filter = 50
8580filter = 50

[speaker]
#   pcspeaker: Enable PC-Speaker emulation.
#      pcrate: Sample rate of the PC-Speaker sound generation.
# zero_offset: Neutralizes and prevents the PC speaker's DC-offset from harming other sources.
#              'auto' enables this for non-Windows systems and disables it on Windows.
#              If your OS performs its own DC-offset correction, then set this to 'false'.
#              Possible values: auto, true, false.
#       tandy: Enable Tandy Sound System emulation. For 'auto', emulation is present only if machine is set to 'tandy'.
#              Possible values: auto, on, off.
#   tandyrate: Sample rate of the Tandy 3-Voice generation.
#              Possible values: 44100, 48000, 32000, 22050, 16000, 11025, 8000, 49716.
#      disney: Enable Disney Sound Source emulation. (Covox Voice Master and Speech Thing compatible).
#    ps1audio: Enable IBM PS/1 Audio emulation.

pcspeaker   = true
pcrate      = 18939
zero_offset = auto
tandy       = auto
tandyrate   = 44100
disney      = true
ps1audio    = false

[joystick]
#  joysticktype: Type of joystick to emulate: auto (default),
#                auto    : Detect and use any joystick(s), if possible.,
#                2axis   : Support up to two joysticks.
#                4axis   : Support the first joystick only.
#                4axis_2 : support the second joystick only.
#                fcs     : support a Thrustmaster-type joystick.
#                ch      : support a CH Flightstick-type joystick.
#                none    : Prevent DOS from seeing the joystick(s), but enable them for mapping.
#                disabled: Fully disable joysticks: won't be polled, mapped, or visible in DOS.
#                (Remember to reset DOSBox's mapperfile if you saved it earlier)
#                Possible values: auto, 2axis, 4axis, 4axis_2, fcs, ch, none, disabled.
#         timed: enable timed intervals for axis. Experiment with this option, if your joystick drifts (away).
#      autofire: continuously fires as long as you keep the button pressed.
#        swap34: swap the 3rd and the 4th axis. Can be useful for certain joysticks.
#    buttonwrap: enable button wrapping at the number of emulated buttons.
# circularinput: enable translation of circular input to square output.
#                Try enabling this if your left analog stick can only move in a circle.
#      deadzone: the percentage of motion to ignore. 100 turns the stick into a digital one.

joysticktype  = auto
timed         = true
autofire      = false
swap34        = false
buttonwrap    = false
circularinput = false
deadzone      = 10

[serial]
#       serial1: set type of device connected to com port.
#                Can be disabled, dummy, modem, nullmodem, directserial.
#                Additional parameters must be in the same line in the form of
#                parameter:value. Parameter for all types is irq (optional).
#                for directserial: realport (required), rxdelay (optional).
#                                 (realport:COM1 realport:ttyS0).
#                for modem: listenport (optional).
#                for nullmodem: server, rxdelay, txdelay, telnet, usedtr,
#                               transparent, port, inhsocket (all optional).
#                Example: serial1=modem listenport:5000
#                Possible values: dummy, disabled, modem, nullmodem, directserial.
#       serial2: see serial1
#                Possible values: dummy, disabled, modem, nullmodem, directserial.
#       serial3: see serial1
#                Possible values: dummy, disabled, modem, nullmodem, directserial.
#       serial4: see serial1
#                Possible values: dummy, disabled, modem, nullmodem, directserial.
# phonebookfile: File used to map fake phone numbers to addresses.

serial1       = dummy
serial2       = dummy
serial3       = disabled
serial4       = disabled
phonebookfile = phonebook.txt

[dos]
#            xms: Enable XMS support.
#            ems: Enable EMS support. The default (=true) provides the best
#                 compatibility but certain applications may run better with
#                 other choices, or require EMS support to be disabled (=false)
#                 to work at all.
#                 Possible values: true, emsboard, emm386, false.
#            umb: Enable UMB support.
#            ver: Set DOS version (5.0 by default). Specify as major.minor format.
#                 A single number is treated as the major version.
#                 Common settings are 3.3, 5.0, 6.22, and 7.1.
# keyboardlayout: Language code of the keyboard layout (or none).

xms            = true
ems            = true
umb            = true
ver            = 5.0
keyboardlayout = auto

[ipx]
# ipx: Enable ipx over UDP/IP emulation.

ipx = false

[autoexec]
# Lines in this section will be run at startup.
# You can put your MOUNT lines here.
```
</details>

[[Top](Config-file-examples)]

---
# Game specific config files

## Al-Qadim: The Genie's Curse
* ensure to have a [global config file](#global-config-file)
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
* ensure to have a [global config file](#global-config-file)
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
* ensure to have a [global config file](#global-config-file)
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
* ensure to have a [global config file](#global-config-file)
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
* ensure to have a [global config file](#global-config-file)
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
* ensure to have a [global config file](#global-config-file)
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
* ensure to have a [global config file](#global-config-file)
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
* ensure to have a [global config file](#global-config-file)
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
* ensure to have a [global config file](#global-config-file)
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
* ensure to have a [global config file](#global-config-file)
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
ems    = true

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
* ensure to have a [global config file](#global-config-file)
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
* ensure to have a [global config file](#global-config-file)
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