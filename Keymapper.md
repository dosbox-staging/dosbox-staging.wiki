<details>
  <summary>Table of index (click to expand)</summary>

- [Introduction](#introduction)
- [Layouts](#layouts)
  - [Xbox](#xbox)
  - [PlayStation](#playStation)
- [Bindings](#bindings)
  - [Find buttons references](#find-buttons-references)
  - [Controller bindings](#controller-bindings)
- [Configuration](#configuration)
- [Preconfigured _mapperfiles_](#preconfigured-mapperfiles)
  - [Example](#example)

</details>

---
# Introduction

Keymapper can be very useful for assigning buttons of a controller to specific keys. A common use-case is to play some keyboard-only game with a controller. That way if you are using a frontend and/or play from a couch Keymapper allows you to have a console-like experience. Start your favorite game, have fun and then close it without typing any command whatsoever or even touching a keyboard.

<p align="center">
  <img src="https://user-images.githubusercontent.com/3967/97871969-8d797c80-1d15-11eb-9536-9c5bd6a0cf5c.png">
</p>

The main issue with Keymapper is that it can be daunting at first. DOSBox Staging's [documentation] (refer to section 7) explains how it works. In addition, this page is intended to assist users to setup their [DOS] games to work with a controller like Xbox 360/One/X/S or PlayStation DualShock/Sense. This page also details how to completely bypass any joystick calibration process as well.

DOSBox Staging now bundles preconfigured _mapperfiles_ for many games and archives containing those files are also provided in the [section](#preconfigured-mapperfiles) below. Just edit your game's config to point to the _mapperfile_ and you are all set.

**Note: feel free to participate by sharing your _mapperfiles_ for other controllers or by improving the existing ones.**

[[Top]]

---
# Layouts

The below layouts are shared as references to ensure consistency across configurations.

### Xbox

![Xbox controller][360 controller]

### PlayStation
![DualShock3 Layout][DualShock3]

[[Top]]

---
# Bindings

Keymapper is used to bind specific keys (or combination of keys) to buttons of a controller. To keep track of the bindings a _mapperfile_ is created. Even if it's possible to assign everything from the Keymapper GUI (`Ctrl+F1` or `Cmd+F1` on macOS) some users will find it easier and quickier to edit _mapperfiles_ directly. 

You can open such file with any text editor. Format is straightforward as it's simply a matter of assigning a key (left column) to a button (far right column). For instance if you'd like to bind the **Back/Select/View** button of your first Xbox controller to the **Esc** key edit the following line in your _mapperfile_ this way:

```ini
key_esc "key 41" "stick_0 button 6"
```

It's possible to define combination of buttons to act as if two keys are being pressed together. In the example below, the combination **Select+Start** will act as if **Ctrl+F9** are pressed making DOSBox Staging to close immediately (`hand_shutdown` event).

1. Define a Modifier first. **Select** in our case. Modifiers are keys having to be pressed while pressing another to trigger an event.
```ini
mod_3 "stick_0 button 6"
```
2. Then let's bind **Start** to be pressed altogether with **Select** to trigger the `hand_shutdown` event:
```ini
hand_shutdown "key 66 mod1" "stick_0 button 7 mod3"
```

## Find buttons references

To be able to properly edit the _mapperfiles_ users will have to find the buttons/axes references assigned by their OS to their controller. On GNU/Linux the `jstest` utility will come in very handy. The below example shows a system using a Xbox wireless (BlueTooth) controller with the [xpadneo] driver.

```console
$ jstest /dev/input/js0
Driver version is 2.1.0.
Joystick (Xbox Wireless Controller) has 9 axes (X, Y, Z, Rx, Ry, Rz, Hat0X, Hat0Y, (null))
and 15 buttons (BtnA, BtnB, BtnX, BtnY, BtnTL, BtnTR, BtnSelect, BtnStart, BtnMode, BtnThumbL, BtnThumbR, (null), (null), (null), (null)).
Testing ... (interrupt to exit)
Axes:  0:   936  1:     0  2:-32767  3:     0  4:     0  5:-32767  6:     0  7:     0  8:     0 Buttons:  0:off  1:off  2:off  3:off  4:off  5:off
6:off  7:off  8:off  9:off 10:off 11:off 12:off 13:off 14:off
```

If user presses the **Select/View** button a line will be appended showing it's bound to **button 6**.

```console
$ jstest /dev/input/js0
Driver version is 2.1.0.
Joystick (Xbox Wireless Controller) has 9 axes (X, Y, Z, Rx, Ry, Rz, Hat0X, Hat0Y, (null))
and 15 buttons (BtnA, BtnB, BtnX, BtnY, BtnTL, BtnTR, BtnSelect, BtnStart, BtnMode, BtnThumbL, BtnThumbR, (null), (null), (null), (null)).
Testing ... (interrupt to exit)
Axes:  0:   936  1:     0  2:-32767  3:     0  4:     0  5:-32767  6:     0  7:     0  8:     0 Buttons:  0:off  1:off  2:off  3:off  4:off  5:off
6:off  7:off  8:off  9:off 10:off 11:off 12:off 13:off 14:off
Axes:  0:   936  1:     0  2:-32767  3:     0  4:     0  5:-32767  6:     0  7:     0  8:     0 Buttons:  0:off  1:off  2:off  3:off  4:off  5:off
**6:on**  7:off  8:off  9:off 10:off 11:off 12:off 13:off 14:off
```

## Controller bindings

Provided as reference and to help users using same OS/controller to edit their _mapperfiles_. If you're using the same controller you shouldn't have to go through running the `jstest` utility mentioned above. It's also useful for making sure users are talking about the same buttons/names.

**Please understand the following bindings listed here are subject to change depending on your OS/driver/controller versions.**

<details>
  <summary>Xbox bindings (click to expand)</summary>

| Button  | ![dpad_up][xbox_dpad_up] | ![dpad_down][xbox_dpad_down] | ![dpad_left][xbox_dpad_left] | ![dpad_right][xbox_dpad_right] |
|     :---:    |     :---:      |     :---:      |     :---:      |     :---:      |
| Name    | D-pad Up | D-pad Down | D-pad Left | D-pad Right |
| Binding | `stick_0 hat 0 1` | `stick_0 hat 0 4` | `stick_0 hat 0 8` | `stick_0 hat 0 2` |


| Button  | ![left_stick_up][xbox_left_stick_up] | ![left_stick][xbox_left_stick_down] | ![left_stick][xbox_left_stick_left] | ![left_stick][xbox_left_stick_right] | 
|     :---:    |     :---:      |     :---:      |     :---:      |     :---:      |
| Name    | Left Stick Up | Left Stick Down | Left Stick Left | Left Stick Right |
| Binding | `stick_0 axis 1 0` | `stick_0 axis 1 1` | `stick_0 axis 0 0` | `stick_0 axis 0 1` |

| Button  | ![right_stick][xbox_right_stick] | ![right_stick][xbox_right_stick] | ![right_stick][xbox_right_stick] | ![right_stick][xbox_right_stick] |
|     :---:    |     :---:      |     :---:      |     :---:      |     :---:      |
| Name    |  Right Stick Up | Right Stick Down | Right Stick Left | Right Stick Right |
| Binding | `stick_0 axis 4 0` | `stick_0 axis 4 1` | `stick_0 axis 3 0` | `stick_0 axis 3 1` |

| Button  | ![select][xbox_select] | ![start][xbox_start] | ![guide][xbox_guide] |
|     :---:    |     :---:      |     :---:      |     :---:      |
| Name    | Back/Select/View |  Start/Menu | Guide/Xbox |
| Binding | `stick_0 button 5` | `stick_0 button 6` | `stick_0 button 7` |

| Button  | ![a][xbox_a] | ![b][xbox_b] | ![x][xbox_x] | ![y][xbox_y] |
|     :---:    |     :---:      |     :---:      |     :---:      |     :---:      |
| Name    | A | B | X | Y |
| Binding | `stick_0 button 0` | `stick_0 button 1` | `stick_0 button 2` | `stick_0 button 3` |

| Button  | ![l1][xbox_l1] | ![r1][xbox_r1] | ![l2][xbox_l2] | ![r2][xbox_r2] |  
|     :---:    |     :---:      |     :---:      |     :---:      |     :---:      |
| Name    | L1/Left Bumper | R1/Right Bumper | L2/Left Trigger | R2/Right Trigger |
| Binding | `stick_0 button 4` | `stick_0 button 5` | `stick_0 axis 2 2` | `stick_0 axis 5 2` |

| Button  | ![l3][xbox_l3] | ![r3][xbox_r3] |
|     :---:    |     :---:      |     :---:      |
| Name    | L3/Left Stick button |  R3/Right Stick button |
| Binding | `stick_0 button 9` | `stick_0 button 10` |

</details>

[[Top]]

---
# Configuration

Provided user does have a _mapperfile_ ready or willing to try one of the many _mapperfiles_ bundled with DOSBox Staging (check under the `resources` directory) the next step is to edit a couple of config files. Objective here is to make DOS to believe user presses keys where in fact those are coming from a controller. **No longer need to go through any joystick calibration process whatsoever!**

To ensure this DOSBox Staging does have a very useful parameter. It allows to _hide_ your controller from DOS. That way your games see no joystick plugged yet users are still able to use their controller. From the game's standpoint it's like user presses keys on a keyboard.

1. Make sure your game is configured to use _**no**_ joystick at all. **Select _keyboard only_ whenever you can.**
2. Edit your global config file (`dosbox-staging.conf`) or `<game>.conf` to ensure you _hide_ your controller:
```ini
[joystick]
joysticktype = hidden
```
3. Point to a preconfigured _mapperfile_:
```ini
[sdl]
mapperfile = xbox/<game>.map
capture_mouse = nomouse
```

**Note #1:** you can point to any absolute path as well. Just go with `mapperfile = /path/to/<game>.map` instead.

**Note #2:** mouse is completely disabled on point 3 above. This to be sure there's no issue with the (left) analog stick of some controllers which acts as mouse in some cases. Problem is - as of typing - using the analog stick as mouse could have unexpected results (eg. mouse cursor going haywire). A majority of games don't require any mouse whatsoever yet if a game still requires mouse for in-game menus (eg. Actua Soccer) there's no choice but to remove the above line (`capture_mouse = nomouse`). Then be careful _not to touch the analog stick_ while in the game. The _mapperfiles_ provided take care of this case by assigning keys to D-Pad only and nothing to left analog stick.

[[Top]]

---
# Preconfigured _mapperfiles_

DOSBox Staging comes with preconfigured _mapperfiles_ under the `resources` directory. The same files can be obtained from the archives below. All you have to do is to edit your game's config file accordingly. Even if you don't have the same controller those files could be handy to check which keys are used by a game. Therefore no need to refer to the game's manual.

* **GNU/Linux + Xbox controller**: [xbox_maps.zip]

**Note #1:** preconfigured _mapperfiles_ all come with the **Select+Start** combo bound to **Ctrl+F9**. By pressing those two buttons altogether users will close DOSBox Staging immediately. This is useful in case of crashes or simply when there's no "Quit Game" as a menu option!

**Note #2:** preconfigured _mapperfiles_ all come with **Select/View** bound to **Esc** and **Start/Menu** bound to **Enter**. Also **L3 or R3** are usually bound to the letter "y" whenever possible. This is useful for games asking for a confirmation to quit (eg. Hexen).

## Example

Let's play some DOOM with a controller. Given the preconfigured _mapperfile_ is bundled with DOSBox Staging as `doom.map` (found in the `resources` directory) simply ensure the following parameters are set.

**Note**: to organize your files it's best to follow the convention described in [Config file examples] and [FAQ] sections of this Wiki however it's not a requirement.

1. Global config file (`dosbox-staging.conf`):
```ini
[joystick]
joysticktype = hidden
```

2. `doom.conf`:
```ini
[sdl]
mapperfile = xbox/doom.map
capture_mouse = nomouse
```

You will now be able to enjoy DOOM with a Xbox controller! **Back/Select/View** will bring the main menu, **Start/Menu** will select any menu item. In game, the **left analog stick** controls the DOOM Guy, **A** to fire weapon, **B** to open doors/push buttons, **bumpers** to strafe left/right, **left trigger/L2** to bring the overhead map and **right trigger/R2** to run. Select any weapon by using **D-Pad** and **right analog stick** directions. When you quit the game **L3** will come in handy as it's bound to "y" allowing DOOM to close properly.

[[Top]]

---

[360 controller]: https://user-images.githubusercontent.com/8100500/192973272-2610be94-f176-4fd9-81a4-8a4b776495e9.png
[Config file examples]: Config-file-examples#introduction
[DOS]: https://en.wikipedia.org/wiki/DOS
[documentation]: https://github.com/dosbox-staging/dosbox-staging/blob/main/README
[DualShock3]: https://user-images.githubusercontent.com/8100500/192993662-ac5f5478-bc18-4170-b0e8-8b9010e3a9bf.png
[FAQ]: Frequently-Asked-Questions#configuration
[Top]: Keymapper
[xpadneo]: https://github.com/atar-axis/xpadneo
[xbox_maps.zip]: https://github.com/dosbox-staging/dosbox-staging/files/9673389/xobx_maps.zip
[xbox_dpad_up]: https://user-images.githubusercontent.com/8100500/192224045-7fec67e0-b611-4282-b201-030a654defe7.png
[xbox_dpad_down]: https://user-images.githubusercontent.com/8100500/192224686-8a44d03b-af63-44b7-8f63-da27d3ab808d.png
[xbox_dpad_left]: https://user-images.githubusercontent.com/8100500/192224705-697ceda1-204d-4099-a765-e9e95b2140c3.png
[xbox_dpad_right]: https://user-images.githubusercontent.com/8100500/192224734-75b8d392-a9e6-49f7-abce-774358fa9ec8.png
[xbox_left_stick_up]: https://user-images.githubusercontent.com/8100500/193023087-9528dabd-58ed-4102-82e0-296fbe967c3c.png
[xbox_left_stick_down]: https://user-images.githubusercontent.com/8100500/193024087-1b2e752f-ec59-4700-8139-ed36ca0c7cf2.png
[xbox_left_stick_left]: https://user-images.githubusercontent.com/8100500/193024019-45a2fd44-4641-41c4-809d-0d03ce4ed1a2.png
[xbox_left_stick_right]: https://user-images.githubusercontent.com/8100500/193024076-a6ca6d3d-ac10-4b97-aa74-6796a71c129a.png
[xbox_right_stick]: https://user-images.githubusercontent.com/8100500/192224803-942fd79e-8ba4-4fc3-832f-1a6723347f6e.png
[xbox_l3]: https://user-images.githubusercontent.com/8100500/192224910-8d8d860b-2a74-4cfa-9480-975a34576310.png
[xbox_r3]: https://user-images.githubusercontent.com/8100500/192224947-f761d47d-cf37-4ffd-baa3-a38a4c72c608.png
[xbox_select]: https://user-images.githubusercontent.com/8100500/193026078-f0bf0d80-d38f-472a-a6da-9ea579778f03.png
[xbox_start]: https://user-images.githubusercontent.com/8100500/193025934-a46d7bf1-ccbe-42bc-8c5b-725e7b3582f6.png
[xbox_share]: https://user-images.githubusercontent.com/8100500/193026188-c29b0d2f-8e10-448b-930d-be2add24d936.png
[xbox_back]: https://user-images.githubusercontent.com/8100500/193026439-29816c7a-8fce-4d78-8961-0db496327a7c.png
[xbox_guide]: https://user-images.githubusercontent.com/8100500/193026549-2c4f89b8-a58c-4356-80c2-40e7f2a3e361.png
[xbox_a]: https://user-images.githubusercontent.com/8100500/193026744-1c5f514a-a230-4a73-8f54-2d9889d893d1.png
[xbox_b]: https://user-images.githubusercontent.com/8100500/193026753-b09c47fe-4f8a-4493-9b5a-b3514f142bf5.png
[xbox_x]: https://user-images.githubusercontent.com/8100500/193026757-cc529ed1-bf3f-494c-be6e-d4bb32a0c47e.png
[xbox_y]: https://user-images.githubusercontent.com/8100500/193026818-1d96284c-6e0d-4eea-8d05-e396c65e9f12.png
[xbox_l1]: https://user-images.githubusercontent.com/8100500/193027012-f15554fd-de59-491c-a9e9-a1655911c64d.png
[xbox_r1]: https://user-images.githubusercontent.com/8100500/193027020-5bc183d8-880a-4757-8b04-550ae5f86578.png
[xbox_l2]: https://user-images.githubusercontent.com/8100500/193027031-2b89c3de-3092-4326-b65d-c82b29051f8e.png
[xbox_r2]: https://user-images.githubusercontent.com/8100500/193027036-894b6619-5305-499d-be5b-93e1bc9cf6c2.png