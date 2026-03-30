> [!NOTE]
> **This content has been moved to the manual.** See [Key mapper](https://dosbox-staging.github.io/docs/documentation/input/keymapper/) in the DOSBox Staging documentation for the maintained version.

<details>
  <summary>Table of contents (click to expand)</summary>

- [Introduction](#introduction)
- [Layouts](#layouts)
  - [Xbox](#xbox)
  - [PlayStation](#playStation)
- [Bindings](#bindings)
  - [Template](#template)
  - [Simple bindings](#simple-bindings)
  - [Button combinations](#button-combinations)
  - [Finding button references](#finding-button-references)
  - [Controller bindings](#controller-bindings)
- [Configuration](#configuration)
- [Preconfigured _mapperfiles_](#preconfigured-mapperfiles)
  - [Example](#example)

</details>

---
# Introduction

Keymapper is a tool allowing you to bind keyboard keys to a game controller. A common use-case is to play some keyboard-only game with just a controller. But you can make use of that tool with any game. That way if you are using a frontend and/or play from a couch Keymapper allows for a more **console-like experience**. Start your favorite game, have fun all this without typing any command whatsoever or even touching a keyboard. **No more joystick calibration** process as well.

<p align="center">
  <img src="https://user-images.githubusercontent.com/3967/97871969-8d797c80-1d15-11eb-9536-9c5bd6a0cf5c.png">
</p>

The main issue with Keymapper is that it can be daunting at first. DOSBox Staging's [documentation] explains in details how it works (check section 7). Yet some users may find it quicker/easier to rely on another method detailed hereafter. This page is intended to assist users to setup their games to work with controllers like Xbox 360/One/X/S or PlayStation DualShock/Sense.

DOSBox Staging now bundles preconfigured _mapperfiles_ for many games that can be used as-is. Edit your game's config file to point to the relevant _mapperfile_ and you are all set.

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

Keymapper is used to bind specific keys (or a combination of keys) to buttons of a controller. To keep track of the binding (or mapping) a _mapperfile_ is created. Even if it's possible to assign everything from the Keymapper GUI some users will find it easier and quickier to edit _mapperfiles_ directly. Keep in mind that _only keys_ can be bound to a controller. _**Mouse events/buttons can NOT be mapped**_.

## Template

First you need to generate a template _mapperfile_. Open Keymapper GUI while running DOSBox Staging by pressing **Ctrl+F1** (**Cmd+F1** on MacOS) and click on the `Save` button. By default the template will be saved beside the global config file ([`dosbox-staging.conf`]). Users may store that _mapperfile_ at any other location by changing the `mapperfile =` parameter from the global config file. For instance:

```ini
[sdl]
mapperfile = /path/to/mapper.map
```

## Simple bindings

You can open a _mapperfile_ with any text editor. Format is straightforward as it's simply a matter of assigning a key (left column) to a button (far right column). For instance to bind the **Select** button of the (first) Xbox controller to the `esc` key find and edit the line:

```ini
key_esc "key 41" "stick_0 button 6"
```

## Button combinations

It's possible to define combination of buttons to act as if two keys are being pressed together. In the example below, the combination **Select+Start** will act as if `Ctrl+F9` are pressed making DOSBox Staging to close immediately (`hand_shutdown` event).

1. Define a Modifier first. **Select** in our case. Modifiers are keys having to be pressed while pressing another to trigger an event.
```ini
mod_3 "stick_0 button 6"
```
2. Then let's bind **Start** to be pressed altogether with **Select** to trigger the `hand_shutdown` event:
```ini
hand_shutdown "key 66 mod1" "stick_0 button 7 mod3"
```

Keymapper allows you to map multiple keys to one button on the same controller. This is useful if you wish to use one button in the menus and in-game even though you would use different keys on the keyboard. For instance you may decide to bind `enter` and the `y` keys to the **Start** button of a controller. Pressing **Start** in-game will then allow you to select items in menus and to answer **Yes** whenever asked if you really want to quit the game. Be careful while doing so as _binding too many keys to the same button could lead to unexpected results!_

## Finding button references

In order to properly edit the _mapperfiles_ users will have to find the buttons/axes references assigned by their OS to their controller. On GNU/Linux the `jstest` utility will come in very handy. The below example shows a system using a Xbox wireless (BlueTooth) controller with the [xpadneo] driver.

If user presses the **Select** button a new line is appended showing it corresponds to **button 6**.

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

Provided as reference and to help users using same OS/controller to edit their _mapperfiles_. If you are using the same controller you shouldn't have to go through running the `jstest` utility mentioned above. Also useful to ensure users are all talking about the same buttons/names.

**Please understand the following bindings listed here are subject to change depending on your OS/driver/controller versions.**

<details>
  <summary>Xbox bindings (click to expand)</summary>

| Button  | ![xbox_dpad_up] | ![xbox_dpad_down] | ![xbox_dpad_left] | ![xbox_dpad_right] |
|     :---:    |     :---:      |     :---:      |     :---:      |     :---:      |
| Name    | D-pad Up | D-pad Down | D-pad Left | D-pad Right |
| Binding | `stick_0 hat 0 1` | `stick_0 hat 0 4` | `stick_0 hat 0 8` | `stick_0 hat 0 2` |


| Button  | ![xbox_left_stick_up] | ![xbox_left_stick_down] | ![xbox_left_stick_left] | ![xbox_left_stick_right] | 
|     :---:    |     :---:      |     :---:      |     :---:      |     :---:      |
| Name    | Left Stick Up | Left Stick Down | Left Stick Left | Left Stick Right |
| Binding | `stick_0 axis 1 0` | `stick_0 axis 1 1` | `stick_0 axis 0 0` | `stick_0 axis 0 1` |

| Button  | ![xbox_right_stick_up] | ![xbox_right_stick_down] | ![xbox_right_stick_left] | ![xbox_right_stick_right] |
|     :---:    |     :---:      |     :---:      |     :---:      |     :---:      |
| Name    |  Right Stick Up | Right Stick Down | Right Stick Left | Right Stick Right |
| Binding | `stick_0 axis 4 0` | `stick_0 axis 4 1` | `stick_0 axis 3 0` | `stick_0 axis 3 1` |

| Button  | ![xbox_select] | ![xbox_start] | ![xbox_guide] |
|     :---:    |     :---:      |     :---:      |     :---:      |
| Name    | Back/Select/View |  Start/Menu | Guide/Xbox |
| Binding | `stick_0 button 6` | `stick_0 button 7` | `stick_0 button 8` |

| Button  | ![xbox_a] | ![xbox_b] | ![xbox_x] | ![xbox_y] |
|     :---:    |     :---:      |     :---:      |     :---:      |     :---:      |
| Name    | A | B | X | Y |
| Binding | `stick_0 button 0` | `stick_0 button 1` | `stick_0 button 2` | `stick_0 button 3` |

| Button  | ![xbox_l1] | ![xbox_r1] | ![xbox_l2] | ![xbox_r2] |  
|     :---:    |     :---:      |     :---:      |     :---:      |     :---:      |
| Name    | L1/Left Bumper | R1/Right Bumper | L2/Left Trigger | R2/Right Trigger |
| Binding | `stick_0 button 4` | `stick_0 button 5` | `stick_0 axis 2 2` | `stick_0 axis 5 2` |

| Button  | ![xbox_l3] | ![xbox_r3] |
|     :---:    |     :---:      |     :---:      |
| Name    | L3/Left Stick button |  R3/Right Stick button |
| Binding | `stick_0 button 9` | `stick_0 button 10` |

</details>

[[Top]]

---
# Configuration

Provided user does have a _mapperfile_ ready or willing to try one of the many _mapperfiles_ bundled with DOSBox Staging (check under the `resources` directory) the next step is to edit a couple of config files. Objective here is to make DOS to believe user presses keys where in fact those come from a controller. **No longer need to go through any joystick calibration process whatsoever!**

To ensure this DOSBox Staging does have a very useful parameter. It allows to _hide_ your controller from DOS. That way games see no joystick plugged in yet users are still able to use their controller. From the game's standpoint it's like user presses keys on a keyboard.

**Note**: to organize your files it's best to follow the convention described in [Config file examples] and [FAQ] sections of this Wiki however it's not a requirement.

1. Make sure your game is configured to use _**no**_ joystick at all. **Select _keyboard only_ whenever you can.**
2. Edit your global config file ([`dosbox-staging.conf`]) to _hide_ your controller:
```ini
[joystick]
joysticktype = hidden
```
3. Edit your `<game>.conf` to point to a preconfigured _mapperfile_:
```ini
[sdl]
mapperfile = xbox/<game>.map
capture_mouse = nomouse
```

**Note #1:** you can point to any absolute path as well. Just go with `mapperfile = /path/to/<game>.map` instead to point to your own file.

**Note #2:** mouse is completely disabled as per item 3 above. This to be sure there is no issue with the (left) analog stick of some controllers which acts as mouse in some cases. Problem is - as of typing - using the analog stick as mouse could have unexpected results (eg. mouse cursor going haywire). A majority of games don't require any mouse whatsoever yet if a game still requires mouse for in-game menus (eg. Actua Soccer) there's no choice but to remove the above line (`capture_mouse = nomouse`). Then be careful _not to touch the analog stick_ during the game. The _mapperfiles_ provided take care of this case by assigning keys to the D-Pad only and nothing to the left analog stick.

[[Top]]

---
# Preconfigured _mapperfiles_

DOSBox Staging comes with preconfigured _mapperfiles_ under the `resources` directory. The same files can be obtained from the archives below. All you have to do is to edit your game's config file accordingly. Even if you don't have the same controller those files could serve as references to check which keys are used by a specific game. Therefore no need to refer to the game's manual.

* **GNU/Linux + Xbox controller**: [xbox_maps.zip]

**Note #1:** preconfigured _mapperfiles_ all come with the **Select+Start** combo bound to `Ctrl+F9`. By pressing those two buttons altogether users will close DOSBox Staging immediately. This is useful in case of crashes or simply when there's no _Quit Game_ menu option.

**Note #2:** preconfigured _mapperfiles_ all come with **Select** bound to `esc` and **Start** bound to `enter`. Also **L3** or **R3** are usually bound to the letter `y`. This is useful whenever a game requests a confirmation to quit (eg. Hexen).

## Example

Let's play DOOM with a controller. Given the preconfigured _mapperfile_ is bundled with DOSBox Staging as `doom.map` (found in the `resources` directory) let's ensure the following parameters are set.

**Note**: to organize your files it's best to follow the convention described in [Config file examples] and [FAQ] sections of this Wiki however it's not a requirement.

1. Global config file ([`dosbox-staging.conf`]):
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

You will now be able to enjoy DOOM with a Xbox controller! Here is the binding:

| Action | Key Command | Xbox Controller | Button id |
| :---: | :---: | :---: |  :---: |
| Movement | Arrow Keys | Left Stick | `axis 0/1` |
| Strafe Left | , (comma) | L1/Left Bumper | `button 4` |
| Strafe Right | . (period) | L2/Right Bumper | `button 5` |
| Run/Fast Turn | Right Shift | R2/Right Trigger | `axis 5 2` |
| Fire weapon | Ctrl | A | `button 0` |
| Open doors | Space Bar | B | `button 1` |
| Overhead Map | Tab | L2/Left Trigger | `axis 2 2` |
| Fist | 1 | D-pad Up | `hat 0 1` |
| Pistol | 2 | D-pad Left | `hat 0 8` |
| Shotgun | 3 | D-pad Down | `hat 0 4` |
| Chaingun | 4 | D-pad Right | `hat 0 2` |
| Rocket Launcher | 5 | Right Stick Up | `axis 4 0` |
| Plasma Rifle | 6 | Right Stick Left | `axis 3 0` |
| BFG 9000 | 7 | Right Stick Down | `axis 4 1` |
| Main Menu | Esc | Back/Select/View | `button 6` |
| Select Menu Item | Enter | Start/Menu | `button 7` |
| Yes (to exit game) | y | L3 | `button 9` |

[[Top]]

---

[360 controller]: https://user-images.githubusercontent.com/8100500/192973272-2610be94-f176-4fd9-81a4-8a4b776495e9.png
[Config file examples]: Config-file-examples#introduction
[documentation]: https://github.com/dosbox-staging/dosbox-staging/blob/main/README
[`dosbox-staging.conf`]: Config-file-examples#global-config-file
[DualShock3]: https://user-images.githubusercontent.com/8100500/192993662-ac5f5478-bc18-4170-b0e8-8b9010e3a9bf.png
[FAQ]: Frequently-Asked-Questions#configuration
[Top]: Keymapper
[xpadneo]: https://github.com/atar-axis/xpadneo
[xbox_maps.zip]: https://github.com/dosbox-staging/dosbox-staging/files/9673389/xobx_maps.zip
[xbox_dpad_up]: https://user-images.githubusercontent.com/8100500/192224045-7fec67e0-b611-4282-b201-030a654defe7.png
[xbox_dpad_down]: https://user-images.githubusercontent.com/8100500/192224686-8a44d03b-af63-44b7-8f63-da27d3ab808d.png
[xbox_dpad_left]: https://user-images.githubusercontent.com/8100500/192224705-697ceda1-204d-4099-a765-e9e95b2140c3.png
[xbox_dpad_right]: https://user-images.githubusercontent.com/8100500/192224734-75b8d392-a9e6-49f7-abce-774358fa9ec8.png
[xbox_left_stick_up]: https://user-images.githubusercontent.com/8100500/193779551-1a845f1d-30d4-42c8-bc7d-d59d679e08e3.png
[xbox_left_stick_down]: https://user-images.githubusercontent.com/8100500/193779409-32476b1e-5fb4-4c70-8468-e596aa914fbf.png
[xbox_left_stick_left]: https://user-images.githubusercontent.com/8100500/193779462-80c7b985-5542-4263-a269-5a98a2267655.png
[xbox_left_stick_right]: https://user-images.githubusercontent.com/8100500/193779508-e6631eaa-a6eb-4ac5-8c40-ca7179abc822.png
[xbox_right_stick_up]: https://user-images.githubusercontent.com/8100500/193779692-caa13fd9-4a97-4064-9288-742e50859ce2.png
[xbox_right_stick_down]: https://user-images.githubusercontent.com/8100500/193779588-1e573877-31c5-4c25-a2a1-a45d129927b4.png
[xbox_right_stick_left]: https://user-images.githubusercontent.com/8100500/193779640-11a82eb1-eb66-4171-b978-41e4c455c5e5.png
[xbox_right_stick_right]: https://user-images.githubusercontent.com/8100500/193779668-b0cfeb1c-c96a-4fdb-9ace-647576761f8d.png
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