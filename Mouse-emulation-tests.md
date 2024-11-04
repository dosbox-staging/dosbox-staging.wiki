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

- TODO

## Games which were known to be problematic in the past

The following games are worth retesting when doing changes to the emulated DOS mouse driver:

### Master of Orion II
TODO

### Ultima Underworld 1 and 2

For this test you need a gaming mouse with a high refresh rate - as these are the mice that exhibit issues with the _Ultima Underworld_ mouse handling code.

To test the games, use the following settings:

```ini
dos_mouse_driver    = true
dos_mouse_immediate = false
```

_DOSBox Staging_ now limits the mouse refresh rates perceived by games, by default to 200 Hz, which is still great for _DOOM_, but for _Ultima Underworld_ it might be too much - therefore also execute command:

`mousectl DOS -r 100`

With these settings, both games should be playable even when using a modern gaming mice.