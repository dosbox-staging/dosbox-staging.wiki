<details>
  <summary>Table of index (click to expand)</summary>

- [Mapping left trigger on Sony DualShock 4](#mapping-left-trigger-on-sony-dualshock-4)
- [Mouse](#mouse)

</details>

---
# Mapping left trigger on Sony DualShock 4
Whenever you map the trigger buttons of DualShock 4 to `SHIFT` (for instance to look up/down while up/down is pressed simultaneously), the game might behave as if `SHIFT` is held down all the time. This could make pause menu and alike unusable or preventing other keys to work as expected. [[Reference](https://github.com/dosbox-staging/dosbox-staging/issues/943)].

**Workaround**: edit your mapper file and change the trailing `0` in `axis 4 0` to a `1` like so:

```
key_lshift "stick_0 axis 4 1" 
```

[[Top]]

---
# Mouse

DOSBox strives to emulate the original hardware as closely as possible, which can result in replicating erratic mouse behaviour present in some programs. As these issues are caused by suboptimally coded mouse handlers in the programs' code, usually there's not much to do about them at the emulator level. However, in some cases there are workarounds that can make the mouse behaviour more tolerable, plus it's good to keep track of these programs so we won't waste time on investigating mouse issues that are unfixable without patching the original code.

---
### Azrael's Tear

The mouse pointer jumps two pixels at a time when moved vertically. There is no workaround for this, but luckily it doesn't affect the gameplay at all.

---
### Bedlam

The mouse pointer movement becomes very laggy and "sticky" when using a cycles setting higher than about 10000. Using a low cycles value slows down the game considerably, but at least the mouse becomes usable (the game behaves exactly like this on real hardware; it's just not coded very well).

```ini
[cpu]
cycles = fixed 10000
```

---
### Eric the Unready

The mouse movement is about twice as sensitive horizontally than vertically. The workaround is to reduce the horizontal sensitivity:

```ini
[sdl]
sensitivity = 50, 100
```

---
### FastTracker II

The mouse needs to be moved with a certain minimum speed for the movement to be registered rightwards or downwards. You need to stay above this threshold to maintain a smooth continuous movement, otherwise you'll get a "stuck" mouse pointer or a weird "start/stop" behaviour once the speed falls below the threshold.

The issue is not present when moving the pointer leftwards or upwards.

---
### Knights of Xentar

The mouse movement is about twice as sensitive horizontally than vertically. The workaround is to reduce the horizontal sensitivity:

```ini
[sdl]
sensitivity = 50, 100
```

---
### Might & Magic 4-5, World of Xeen

The mouse pointer has a tendency to disappear in some menu screens in the upper half of the screen on fast machines. The solution is to use a low fixed cycles setting. Try 20000 and keep lowering it until the cursor is visible most of the time.

```ini
[cpu]
cycles = fixed 20000
```

---
### Settlers & Settlers II

_The Settlers_ and _The Settlers II: Veni, Vidi, Vici_ can now be played by two human players on a _single_ computer, each controlling the game with their own mouse. Thanks to the [`MOUSECTL.COM`] tool part of DOSBox Staging. Here's how to properly configure your environment.

### The Settlers

First if you don't have `serial1 = mouse` set in your [Global config file], run:

```console
C:\>SERIAL.COM 1 MOUSE
```

Next we have to tell DOSBox Staging which mouse should be bound to which interface using [`MOUSECTL.COM`]. To do this interactively, type the following (note: providing name from command line is also possible):

```console
C:\>MOUSECTL.COM DOS COM1 -map
```

Until the game is started, you have to use the mouse mapped to DOS interface to operate the menu, the second one can only be used while in-game. Secondary mouse has to be configured in-game: **OPTIONS** -> **RIGHT SIDE**. _Standard IRQ for COM1 port is 4_.

With default serial mouse settings (where DOSBox Staging tries to detect what protocol the application expects) the secondary mouse has to be configured as _Mouse Systems mouse_ - game's internal Microsoft serial mouse driver uses non-standard port settings, which confuses the emulator autodetection code. Microsoft mouse setting can be used if explicitly configured. For example by running the following _before_ starting the game:

```console
C:\>SERIAL.COM 1 MOUSE model:2button 
```

### The Settlers II: Veni, Vidi, Vici

Use same mapping process as above - yet the serial mouse _cannot_ be a Mouse Systems mouse, Settlers II does not support it anymore. There is no need to configure secondary mouse in-game.

_Default serial mouse settings work correctly._

**Note**: Make sure the game is fully patched - The Settlers II: Veni, Vidi, Vici version **1.02** does not detect secondary mouse (it is unclear if this can be worked around). The Settlers II: Gold version 1.51 (GOG release) works correctly.

---
### Shannara

The mouse movement is about twice as sensitive horizontally than vertically. The workaround is to reduce the horizontal sensitivity:

```ini
[sdl]
sensitivity = 50, 100
```

---
### Ultima Underworld I & II

The mouse needs to be moved with a certain minimum speed for the movement to be registered. You need to stay above this threshold to maintain a smooth continuous movement, otherwise you'll get a "stuck" mouse pointer or a weird "start/stop" behaviour once the speed falls below the threshold.

It is possible to completely get rid of this behaviour by raising the mouse sensitivity to 200. This makes the pointer a bit too fast, which can be offset by setting the mouse speed to "slow" at the OS level, and possibly turning off mouse acceleration as well. 

```ini
[sdl]
sensitivity = 200
```

[[Top]]

---

[Global config file]: Config-file-examples#global-config-file
[`MOUSECTL.COM`]: DOS-commands#mousectl
[Top]: Control-issues