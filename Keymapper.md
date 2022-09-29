<details>
  <summary>Table of index (click to expand)</summary>

- [Introduction](#introduction)
- [Layouts](#layouts)
  - [Xbox](#xbox)
  - [PlayStation](#playStation)
- [Preconfigured _map_ files](#preconfigured-map-files)
  - [Example](#example)
- [Default _map_ file](#default-map-file)

</details>

---
# Introduction

Keymapper can be very useful for assigning buttons of your controller(s) to specific keys. A common use-case is to play some keyboard-only game with a controller. That way if you're using a frontend and/or play from a couch Keymapper allows you to have a more console-like experience. Simply start your favorite game, have fun and then close it without typing any command whatsoever or even touching a keyboard.

The main issue with Keymapper is that it can be daunting at first. DOSBox Staging comes with [documentation] (refer to section 7) which explains how it works. This page is intended to assist users to setup their [DOS] games to work with a controller like Xbox 360/One/X/S or PlayStation DualShock/Sense. 

Archives containing [preconfigured _map_ files](#preconfigured-map-files) for many games are also provided. Just copy them into your DOSBox Staging environment, edit your game's config and you're all set (assuming users have same controller as the _map_ file).

**Note: feel free to participate by sharing your own _map_ files for various controllers.**

[[Top]]

---
# Layouts

The below layouts are shared as reference to ensure consistency across _map_ files and configurations.

### Xbox

![Xbox controller][360 controller]

### PlayStation
![DualShock3 Layout][DualShock3]

[[Top]]

---
# Configure games
create specific dir next to others as explained in Get started.
copy map files there
edit global.conf or game.conf to "hide" joystick and point to proper map

[[Top]]

---
# Bindings

Keymapper is used to bind specific keys (or combination of keys) to buttons of a controller. To keep track of the bindings a _map_ file is created. Even if it's possible to assign everything from the Keymapper GUI (`Ctrl+F1` or `Cmd+F1` on macOS) some users will find it easier and quickier to edit _map_ files directly. You can open that file with any text editor and see that it's simply a matter of assigning a key (left) to a button (far right). For instance if you'd like to bind the **Select** button of your first Xbox controller to the **Esc** key edit the line in your _map_ file this way:

```
key_esc "key 41" "stick_0 button 6"
```

Users will have to know the buttons/axes references assigned by their OS to their controller. On GNU/Linux the `jstest` utility will come in very handy. The below example shows a system using a Xbox wireless (BlueTooth) controller with the [xpadneo] driver.

```console
$ jstest /dev/input/js0
Driver version is 2.1.0.
Joystick (Xbox Wireless Controller) has 9 axes (X, Y, Z, Rx, Ry, Rz, Hat0X, Hat0Y, (null))
and 15 buttons (BtnA, BtnB, BtnX, BtnY, BtnTL, BtnTR, BtnSelect, BtnStart, BtnMode, BtnThumbL, BtnThumbR, (null), (null), (null), (null)).
Testing ... (interrupt to exit)
Axes:  0:   936  1:     0  2:-32767  3:     0  4:     0  5:-32767  6:     0  7:     0  8:     0 Buttons:  0:off  1:off  2:off  3:off  4:off  5:off  6:off  7:off  8:off  9:off 10:off 11:off 12:off 13:off 14:off
```

If user presses the **Select** button a line will be added showing it's bound to button 6.

```console
$ jstest /dev/input/js0
Driver version is 2.1.0.
Joystick (Xbox Wireless Controller) has 9 axes (X, Y, Z, Rx, Ry, Rz, Hat0X, Hat0Y, (null))
and 15 buttons (BtnA, BtnB, BtnX, BtnY, BtnTL, BtnTR, BtnSelect, BtnStart, BtnMode, BtnThumbL, BtnThumbR, (null), (null), (null), (null)).
Testing ... (interrupt to exit)
Axes:  0:   936  1:     0  2:-32767  3:     0  4:     0  5:-32767  6:     0  7:     0  8:     0 Buttons:  0:off  1:off  2:off  3:off  4:off  5:off  6:off  7:off  8:off  9:off 10:off 11:off 12:off 13:off 14:off
Axes:  0:   936  1:     0  2:-32767  3:     0  4:     0  5:-32767  6:     0  7:     0  8:     0 Buttons:  0:off  1:off  2:off  3:off  4:off  5:off  **6:on**  7:off  8:off  9:off 10:off 11:off 12:off 13:off 14:off
```

## Xbox controller bindings
Provided as reference and to help users using same OS/controller to setup their environment. _Please understand that following bindings listed are subject to change depending on your OS/driver/controller versions_.

<details>
  <summary>Xbox bindings (click to expand)</summary>

|      Button   |    Name    |    Binding    |
|     :---:    |     :---:      |     :---:      |
| ![dpad_up][xbox_dpad_up] | D-pad Up | `stick_0 hat 0 1` |
| ![dpad_down][xbox_dpad_down] | D-pad Down | `stick_0 hat 0 4` |
| ![dpad_left][xbox_dpad_left] | D-pad Left | `stick_0 hat 0 8` |
| ![dpad_right][xbox_dpad_right] | D-pad Right | `stick_0 hat 0 2` |
| ![left_stick][xbox_left_stick] | Left Stick Up | `stick_0 axis 1 0` |
| ![left_stick][xbox_left_stick] | Left Stick Down | `stick_0 axis 1 1` |
| ![left_stick][xbox_left_stick] | Left Stick Left | `stick_0 axis 0 0` |
| ![left_stick][xbox_left_stick] | Left Stick Right | `stick_0 axis 0 1` |
| ![right_stick][xbox_right_stick] | Right Stick Up | `stick_0 axis 4 0` |
| ![right_stick][xbox_right_stick] | Right Stick Down | `stick_0 axis 4 1` |
| ![right_stick][xbox_right_stick] | Right Stick Left | `stick_0 axis 3 0` |
| ![right_stick][xbox_right_stick] | Right Stick Right | `stick_0 axis 3 1` |
| ![l3][xbox_l3] | Left Stick button/L3 | `stick_0 button 9` |
| ![r3][xbox_r3] | Right Stick button/R3 | `stick_0 button 10` |
| ![select][xbox_select] | Select | `stick_0 button 6` |
| ![start][xbox_start] | Start | `stick_0 button 5` |
| ![a][xbox_a] | A | `stick_0 button 0` |
| ![b][xbox_b] | B | `stick_0 button 1` |
| ![x][xbox_x] | X | `stick_0 button 2` |
| ![y][xbox_y] | Y | `stick_0 button 3` |
| ![l1][xbox_l1] | L1/Left Bumper | `stick_0 button 4` |
| ![r1][xbox_r1] | R1/Right Bumper | `stick_0 button 5` |
| ![l2][xbox_l2] | L2/Left Trigger | `stick_0 axis 2 2` |
| ![r2][xbox_r2] | R2/Right Trigger | `stick_0 axis 5 2` |
</details>

[[Top]]

---
# Preconfigured _map_ files

The following archives are provided as-is for users sharing same OS/controller. All you have to do is to extract the file(s) you're interested in, copy it over to your environment and edit your game's config file accordingly. Even if you don't share the same bindings those files could be handy to check which buttons are used by a specific game so that you don't need to refer to the game's manual.

* **GNU/Linux + Xbox One controller**: [xbox_maps.zip]
**Note**: all those _map_ files come with **Select+Start** combo to exit a game (mimicking **Ctrl+F9**)

## Example

Let's play some DOOM with a controller. Download the archive matching your setup and extract `doom.map` to a specific dir as explained in the [section above](#configure-games). Then simply ensure the following parameters are set.

**Note**: it's best to follow the convention described in [Config file examples] and [FAQ] sections of this Wiki however it's not a requirement.

In Global config file `dosbox-staging.conf`:
```ini
[joystick]
joysticktype = hidden
timed = false
```

In `doom.conf`:
```ini
[sdl]
mapperfile = /path/to/maps/doom.map
capture_mouse = nomouse
```

**You will now be able to enjoy DOOM with your controller.**

<p align="center">
  <img src="https://user-images.githubusercontent.com/8100500/193007605-c6809d5c-d07f-419e-aedf-061b2bc70d89.png">
</p>

[[Top]]

---

#Default _map_ file

To mimick Retroarch etc it might be interesting to have a default map file that can be used by Staging in case none other is provided. That way you'll still be able to exit a game quickly for instance or use that as a placeholder blah blah

+mapper.map (with select+start combo to exit)

[[Top]]

---

[360 controller]: https://user-images.githubusercontent.com/8100500/192973272-2610be94-f176-4fd9-81a4-8a4b776495e9.png
[Config file examples]: Config-file-examples#introduction
[DOS]: https://en.wikipedia.org/wiki/DOS
[documentation]: https://github.com/dosbox-staging/dosbox-staging/blob/main/README
[DualShock3]: https://user-images.githubusercontent.com/8100500/192993662-ac5f5478-bc18-4170-b0e8-8b9010e3a9bf.png
[FAQ]: FAQ#configuration
[Top]: Keymapper
[xpadneo]: https://github.com/atar-axis/xpadneo
[xbox_maps.zip]: https://github.com/dosbox-staging/dosbox-staging/files/9673389/xobx_maps.zip
[xbox_dpad_up]: https://user-images.githubusercontent.com/8100500/192224045-7fec67e0-b611-4282-b201-030a654defe7.png
[xbox_dpad_down]: https://user-images.githubusercontent.com/8100500/192224686-8a44d03b-af63-44b7-8f63-da27d3ab808d.png
[xbox_dpad_left]: https://user-images.githubusercontent.com/8100500/192224705-697ceda1-204d-4099-a765-e9e95b2140c3.png
[xbox_dpad_right]: https://user-images.githubusercontent.com/8100500/192224734-75b8d392-a9e6-49f7-abce-774358fa9ec8.png
[xbox_left_stick]: https://user-images.githubusercontent.com/8100500/192224840-0d3da732-13a5-4e37-92a8-87327c399bd4.png
[xbox_right_stick]: https://user-images.githubusercontent.com/8100500/192224803-942fd79e-8ba4-4fc3-832f-1a6723347f6e.png
[xbox_l3]: https://user-images.githubusercontent.com/8100500/192224910-8d8d860b-2a74-4cfa-9480-975a34576310.png
[xbox_r3]: https://user-images.githubusercontent.com/8100500/192224947-f761d47d-cf37-4ffd-baa3-a38a4c72c608.png
[xbox_select]: https://user-images.githubusercontent.com/8100500/192224968-c16a7b60-9f9c-49cd-b682-fce498d2e0af.png
[xbox_start]: https://user-images.githubusercontent.com/8100500/192225003-5cee5fd6-cae3-4d17-a974-3d9b2d1f7d67.png
[xbox_b]: https://user-images.githubusercontent.com/8100500/192225027-cbb6cab2-60bf-4cb0-b915-2a2fb706cf1a.png
[xbox_y]: https://user-images.githubusercontent.com/8100500/192225057-39d506ea-30df-4e16-89ef-2c86df8c6185.png
[xbox_a]: https://user-images.githubusercontent.com/8100500/192225094-5f03c80b-4e2e-4710-9f03-832a7b728ac6.png
[xbox_x]: https://user-images.githubusercontent.com/8100500/192225117-f578b478-5c91-4e79-8e1f-662b67256d7a.png
[xbox_l1]: https://user-images.githubusercontent.com/8100500/192225147-1211c5fa-9e2b-40bf-aad8-d01904676447.png
[xbox_r1]: https://user-images.githubusercontent.com/8100500/192225160-91270238-4f70-4e9d-803e-e68a5dcc68a0.png
[xbox_l2]: https://user-images.githubusercontent.com/8100500/192225186-7bdcbb7c-6cb4-4f62-bf87-d2d65a7f1a05.png
[xbox_r2]: https://user-images.githubusercontent.com/8100500/192225206-5d81313c-7730-418e-aee3-110a1ffadbab.png