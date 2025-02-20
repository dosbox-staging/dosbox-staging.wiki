## Mouse interfaces

General note regarding mouse wheel: not many DOS software support it, but it can be tested (for example, in the _Mpxplay_ media player for DOS the mouse wheel can be used in the file browser).

### Emulated DOS mouse driver

Just set `dos_mouse_driver = true` in the configuration file. The driver also provides a mouse wheel API.

### Serial mouse

You can use _CtMouse_ driver version **2.1b4** to test serial mouse:

- Set `serial1 = mouse` in the configuration file and make sure `com_mouse_model` is set to the model you want to test.
- Note the driver (like every DOS mouse driver developed with real PCs in mind) is not compatible with `mouse_capture = seamless` setting.
- Start the driver with `CTMOUSE.EXE /V` to force using the serial port interface.
- For testing the mouse, wheel use the `CTMOUSE.EXE /P /O` command, for testing a _Mouse Systems_ mouse, use `CTMOUSE.EXE /V /M`.
- Wheel movement is far less smooth than with the PS/2 driver or our internal emulated DOS driver; this is normal.

### PS/2 mouse - BIOS-level access

You can use _CtMouse_ driver version **2.1b4** to test PS/2 mouse emulation at the BIOS level:
- make sure `ps2_mouse_model` is set to something other than `none`
- the driver (like every DOS mouse driver developed with real PC in mind) is not compatible with `mouse_capture = seamless` setting
- start the driver with `CTMOUSE.EXE /P` command to make sure it is going to use PS/2 interface; for testing mouse wheel use `CTMOUSE.EXE /P /O` command

### PS/2 mouse - register-level access

You can use _CtMouse_ driver version **2.0a4** to test PS/2 mouse emulation at register level:
- make sure `ps2_mouse_model` is set to something other than `none`
- the driver (like every DOS mouse driver developed with real PC in mind) is not compatible with `mouse_capture = seamless` setting
- it is recommended to set `dos_mouse_driver = false`, as this version has problems running correctly when our internal mouse driver was started
- start the driver with `CTMOUSE.EXE /P` command to make sure it is going to use PS/2 interface


### VirtualBox mouse interface

You can use _VBADOS_ driver (https://git.javispedro.com/cgit/vbados.git/) to test _VirtualBox_ mouse interface emulation:
- make sure `ps2_mouse_model` is set to something other than `none`
- set `virtualbox_mouse = true`; you can set `vmware_mouse = false` to make sure the driver will use the intended interface
- start the driver with `VBADOS.EXE` command
- the driver provides the mouse wheel API (but you need to emulate a wheel-equipped PS/2 mouse for this)
- make sure to test both host and guest cursor (use `VBADOS.EXE hostcur ON` / `VBADOS.EXE hostcur OFF` commands when the driver is loaded)
- make sure to test both fullscreen mode and DOSBox running in the window
- the driver is probably less compatible with games than _CtMouse_ or our internal mouse driver

### VMware mouse interface

You can use _VBADOS_ driver (https://git.javispedro.com/cgit/vbados.git/) to test _VMware_ mouse interface emulation:
- make sure `ps2_mouse_model` is set to something other than `none`
- set `vmware_mouse = true`; you can set `virtualbox_mouse = false` to make sure the driver will use the intended interface
- start the driver with `VBADOS.EXE` command
- the driver provides the mouse wheel API
- make sure to test both fullscreen mode and DOSBox running in the window
- the driver is probably less compatible with games than _CtMouse_ or our internal mouse driver

## Windows 3.1x support

- TODO

## Windows 9x support

You need at least a 5-button mouse to fully test _Windows 9x_ mouse support.

_Windows 9x_ should be tested with the following mouse drivers:
- it's built-in serial mouse driver
- it's built-in PS/2 mouse driver
- _Microsoft IntelliPoint_ software version 3.0 or later, with `ps2_mouse_model = intellimouse` and `ps2_mouse_model = explorer`.

The _IntelliPoint_ software should recognize PS/2 mice mentioned above. To test the middle mouse button, use `mouse_middle_release = false` to prevent _DOSBox Staging_ from taking it over. The easiest way to test the wheel and all the buttons is to use the _IntelliPoint_ system tray utility.

Notes:
- if `ps2_mouse_model = intellimouse`, mouse buttons 4 and 5 function as a middle mouse button, even if `mouse_middle_release = true` - this should be tested too
- _Windows 95_ does not support the mouse wheel out of the box
- the _VMware_ mouse interface emulation is not yet compatible with the official _VMware_ mouse driver for _Windows 9x_

## Games which were known to be problematic in the past

The following games are worth retesting when doing changes to the emulated DOS mouse driver:

### Master of Orion II

The game used to skip mouse events when using the emulated DOS mouse driver.

### Ultima Underworld I and II

For this test you need a gaming mouse with a high refresh rate - as these are the mice that exhibit issues with the _Ultima Underworld_ mouse handling code.

To test the games, use the following settings:

```ini
dos_mouse_driver    = true
dos_mouse_immediate = false
```

_DOSBox Staging_ now limits the mouse refresh rates perceived by games, by default to 200 Hz, which is still great for _DOOM_, but for _Ultima Underworld_ it might be too much - therefore also execute command:

`mousectl DOS -r 100`

With these settings, both games should be playable even when using a modern gaming mice.