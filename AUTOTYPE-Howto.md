- [Description](#description)
- [Usage](#usage)
- [Game specific config files](#game-specific-config-files)
  - [Al-Qadim: The Genie's Curse](#al-qadim-the-genies-curse)
---
# Description
AUTOTYPE performs scripted keyboard entry into the running DOS program.

Some immediate uses included:
* Answering hardware-setup questions for games that ask on every launch ([compatible games](AUTOTYPE-Candidates))
* Pressing `enter` or `esc` to satisfy copy-protection bypass or intro banners
* Typing pre-determined answers into startup copy-protection screens
* Conducting a simple demo.
---
# Usage
`AUTOTYPE` is typically run in a batch file immediately before the command that starts the game. Like any program, AUTOTYPE's arguments (and the key sequence) can be customized at runtime via standard batch variables. Check for some [config examples](Config-file-examples) and the list of [compatible games](AUTOTYPE-Candidates).

It allows for delaying input by any number of fractional seconds, likewise the pacing between keystrokes can be customized. It uses the comma `,` to allow for additional delays similar to modern phone numbers.

It uses `key_*` names as defined by the mapper to avoid using SDL scancode, which are unstable across platforms<sup>1</sup>. It also uses the mapper names to use any custom key bindings the user's defined.

![](https://user-images.githubusercontent.com/1557255/78324457-9a3cb480-7529-11ea-8098-dbef6578d9aa.png)

[1] https://wiki.libsdl.org/SDL_GetScancodeName

_**Warning**_: "The returned name is by design not stable across platforms, e.g. the name for SDL_SCANCODE_LGUI is "Left GUI" under Linux but "Left Windows" under Microsoft Windows, and some scancodes like SDL_SCANCODE_NONUSBACKSLASH don't have any name at all. There are even scancodes that share names, e.g. SDL_SCANCODE_RETURN and SDL_SCANCODE_RETURN2 (both called "Return"). This function is therefore unsuitable for creating a stable cross-platform two-way mapping between strings and scancodes."