<details>
  <summary>Table of index (click to expand)</summary>

- [Introduction](#introduction)
- [Configuration](#configuration)
  - [The Settlers](#settlers1)
  - [The Settlers II](#settlers2)

</details>

# Introduction

There are two known DOS games that can utilize a dual-mouse setup for split screen two player gaming on a single PC - they are both described below. If you know any more, let us know, so that we can put a configuration guide here.

First some remarks. Since dual mouse gaming is very uncommon, the operating systems does not have a good support for such configurations. Therefore, don't use mouse mapping described here unless really needed. And note the following:

- do not unplug the physical mouse which is mapped to emulated interface; there is no reconnect detection, you will have to quit the game and repeat the mapping process
- when a mouse is mapped to the emulated interface, re-scanning for newly connected mice is not performed
- if a physical mouse is mapped to the emulated interface, only it's first 3 buttons can be used
- seamless mouse integration won't work correctly if a mouse is mapped; there is no way to fix this, as modern operating systems use all the mice available in the system combined for the cursor movement

# Configuration

**NOTE: this functionality is only available in 0.80.0-alpha development snapshots!**

Set the following options in the configuration file:

```ini
[mouse]
dos_mouse_driver = true
com_mouse_model  = wheel+msm

[serial]
serial1          = mouse
```

Instead of setting `serial1 = mouse` you can execute the command:

```
serial 1 mouse
```

Now you have to tell DOSBox which physical mouse should be used for which emulated interface, using the mapping tool. Execute:

```
mousectl dos com1 -map
```

and follow the instructions shown on screen.

From now on, you have to use the mouse mapped to DOS driver to control the game menu - mouse mapped to COM1 port is only operable once the game play has started.

Since one mouse is going to be controlled by the DOSBox virtual driver, and the other one by the game's internal driver, they will feel different regarding speed and acceleration, even if the same model is used. To help mitigate this, DOSBox Staging allows for separate sensitivity settings for each mouse, i. e. command:

```
mousectl com1 -s 150
```

sets the COM1 port mouse sensitivity to 150%, while leaving the DOS driver mouse sensitivity intact.

Moreover, due to standard serial mouse communication speed, their sampling rate is limited to about 40 Hz - this might be noticeable as less smooth movement. DOSBox Staging allows to change this, for example command:

```
mousectl -r 200
```

enforces sampling rate at least 200 Hz for all the mice, changing emulated COM port timing to allow such performance.

## The Settlers

Secondary mouse has to be configured in game: OPTIONS -> RIGHT SIDE. Standard IRQ for COM1 port is 4.

<img src="https://user-images.githubusercontent.com/48332137/198618445-8272d423-a512-422e-afab-77bbfc07c41a.png" width="640">

With default serial mouse settings (where DOSBox Staging tries to detect what protocol the application expects) the secondary mouse has to be configured as Mouse Systems mouse - game's internal Microsoft serial mouse driver uses non-standard port settings, which confuses the emulator autodetection mechanism. Microsoft mouse setting can be used if compatible model is explicitly configured, for example using `com_mouse_model = wheel` setting.

<img src="https://user-images.githubusercontent.com/48332137/198618520-101bd49b-e9f4-476e-b6cc-be73f41421d9.png" width="640">

## The Settlers II

There is no need to configure secondary mouse in-game.

Serial mouse cannot be a Mouse Systems mouse, Settlers II does not support it anymore - but the default settings (autodetection between wheel mouse or Mouse Systems mouse) works correctly.

Make sure the game is fully patched - _The Settlers II: Veni, Vidi, Vici_ version 1.02 does not detect the secondary mouse (it is unclear if it can be fixed in DOSBox). _The Settlers II: Gold_ version 1.51 (GOG release) works correctly.

<img src="https://user-images.githubusercontent.com/48332137/198618666-fbe2b93a-30f8-4597-8ff5-5211d88e8319.png" width="640">


