## Mouse interfaces

### Emulated DOS mouse driver

- TODO

### Serial mouse

- TODO

### PS/2 mouse - BIOS-level access

You can use _CtMouse_ driver version **2.1b4** to test PS/2 mouse emulation at the BIOS level.
- TODO

### PS/2 mouse - register-level access

You can use _CtMouse_ driver version **2.0a4** to test PS/2 mouse emulation at register level.
- TODO

### VirtualBox mouse interface

- TODO

### VMware mouse interface

- TODO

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