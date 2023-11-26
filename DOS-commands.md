<details>
  <summary>Table of contents (click to expand)</summary>

- [`AUTOTYPE`](#AUTOTYPE)
- [`CD`](#cd)
- [`CLS`](#cls)
- [`DIR`](#dir)
- [`IMGMOUNT`](#IMGMOUNT)
- [`ls`](#ls)
- [`MORE`](#MORE)
- [`MOUNT`](#MOUNT)
- [`MOUSECTL`](#MOUSECTL)
- [`RESCAN`](#rescan)
- [`XCOPY`](#xcopy)

</details>

---
# `AUTOTYPE`
`AUTOTYPE` performs scripted keyboard entry into the running DOS program.

Some immediate use-cases include:
* Answering hardware-setup questions for games that ask on every launch.
* Pressing `enter` or `esc` to satisfy copy-protection bypass or intro banners.
* Typing pre-determined answers into startup copy-protection screens.
* Conducting a simple demo.

## Usage
`AUTOTYPE` is typically run in a batch file immediately before the command that starts the game. Like any program, `AUTOTYPE`'s arguments (and the key sequence) can be customized at runtime via standard batch variables. Check for some [config file examples] and a list of [`AUTOTYPE` candidates].

It allows for delaying input by any number of fractional seconds, likewise the pacing between keystrokes can be customized. It uses the comma `,` to allow for additional delays similar to modern phone numbers.

It uses `key_*` names as defined by the [Keymapper] to avoid using [SDL scancode], which are unstable across platforms. It also uses the [Keymapper] names to use any custom key bindings the user's defined.

<p align="center">
  <img src="https://user-images.githubusercontent.com/1557255/78324457-9a3cb480-7529-11ea-8098-dbef6578d9aa.png">
</p>

_**Warning**_: "The returned name is by design not stable across platforms, e.g. the name for `SDL_SCANCODE_LGUI` is "Left GUI" under Linux but "Left Windows" under Microsoft Windows, and some scancodes like `SDL_SCANCODE_NONUSBACKSLASH` don't have any name at all. There are even scancodes that share names, e.g. `SDL_SCANCODE_RETURN` and `SDL_SCANCODE_RETURN2` (both called "Return"). This function is therefore unsuitable for creating a stable cross-platform two-way mapping between strings and scancodes."

## Alternative

Thanks to @grapeli!

There's an external program called [`SCANCODE`] written by Bret Johnson. As `AUTOTYPE` it will automatically _type_ for you when you are in the middle of another program. It can also be used to create macros, screen savers or to _remap_ the keyboard. It supports over forty different keyboard layouts and can even work with Windows.

Usage of [`SCANCODE`] with [KGB] (re-released as Conspiracy) illustrated below. Just ensure to have the executable accessible in the `PATH`.

```ini
[autoexec]
SCANCODE.COM D2.61 Escape D1.61 Enter D4.44 Enter Enter
CALL CONSP.BAT
```

[[Reference](https://github.com/dosbox-staging/dosbox-staging/issues/940#issuecomment-798978276)]

[[Top]]

---
# `CD`

Displays or changes the current directory.

```
Usage:
  cd DIRECTORY
  chdir DIRECTORY

Where:
  DIRECTORY is the name of the directory to change to.

Notes:
  Running cd without an argument displays the current directory.
  With DIRECTORY the command only changes the directory, not the current drive.

Examples:
  cd
  cd mydir
```

[[Top]]

---
# `CLS`

Clears the DOS screen.

```
Usage:
  cls

Where:
  This command has no parameters.

Notes:
  Running cls clears all texts on the DOS screen, except for the command
  prompt (e.g. Z:\ or C:\GAMES>) on the top-left corner of the screen.

Examples:
  cls
```

[[Top]]

---
# `DIR`
Displays a list of files and subdirectories from a directory. It is one of the basic commands to help navigate the file system.

## Usage
```ini
DIR [drive:][path][filename] [/[W|B]] [/P] [/[AD]|[A-D]] [/O[-][N|E|S|D]]

[drive:][path][filename]       Specifies drive, directory, and/or files to list.

/W                             Uses wide list format.
/B                             Uses bare format (no heading information or summary).
/P                             Pauses after each screenful of information.
/AD                            Displays all directories.
/A-D                           Displays all files.
/O                             List by files in sorted order.
                               -  Prefix to reverse order

sortorder                      N  By name (alphabetic)       S  By size (smallest first)
                               E  By extension (alphabetic)  D  By date & time (oldest first)
```

For instance you can list files only with the `.txt` extension by typing the following command:

```
C:\>dir *.txt
```

[[Reference](https://github.com/dosbox-staging/dosbox-staging/pull/506)]

[[Top]]

---
# `IMGMOUNT`
Mounts a CDROM, floppy or HDD _**image**_ to a drive letter in DOS. The following are valid image types:

* **floppy**: specifies a floppy image. DOSBox Staging will automatically identify the disk geometry (360K, 1.2MB, 720K, 1.44MB, etc).
* **cdrom**: specifies a CD-ROM image. The geometry is automatic and set for this size. This can be an ISO or a CUE+BIN pair for instance.
* **hdd**: specifies a harddrive image. The proper CHS geometry must be set for this to work.

## Usage

<p align="center">
  <img src="https://user-images.githubusercontent.com/1557255/91782710-be70f000-ebb2-11ea-9460-e6e51a7bca91.png">
</p>

### Notes:
* Currently supported image formats are: **ISO**, **CUE+BIN**, **CUE+ISO**, or **CUE+ISO+FLAC/OPUS/OGG/MP3/WAV**.
* The common **GOG+DAT** format is usually a renaming of a **CUE+BIN** pair.
* Image paths and filenames are _case-sensitive_ and either relative or absolute with respect to DOSBox Staging's current-working directory.
* [`CTRL+F4`] swaps and mounts the next CDROM-SET or IMAGEFILE, if provided.
* `-fs none` should be used with a blank image for _fdisking_ in DOS.

[[Reference](https://github.com/dosbox-staging/dosbox-staging/pull/577)]

[[Top]]

---
# `ls`

In order to facilitate the file-system navigation under DOS, the [GNU] ls command has been implemented in DOSBox Staging.

List all files, same way the [`DIR`] command does, except for formatting and skipping most switches.

Use _uppercase_ for directories and _lowercase_ for files (same way Norton Commander differentiates between files and directories). Use blue colour for directories (the same way [GNU `ls`] does by default).

## Comparative example

Output of `dir /w /p` in a Windows 3.11 directory. There are just enough files to not fit on one screen and it's pretty hard to distinguish them (also, user must know about `/w` and `/p` switches).

<p align="center">
  <img src="https://user-images.githubusercontent.com/3967/82701934-56387700-9c71-11ea-8279-13bbb969b2f6.png">
</p>

Output of `ls` in the same directory. This time there's enough screen space to spare plus it's easy to find executable files:

<p align="center">
  <img src="https://user-images.githubusercontent.com/3967/82702082-9ac41280-9c71-11ea-8b6e-44b28b5fb384.png">
</p>

[[Reference#1](https://github.com/dosbox-staging/dosbox-staging/pull/390)]
[[Reference#2](https://github.com/dosbox-staging/dosbox-staging/pull/505)]

[[Top]]

---
# `MORE`

`MORE.COM` is available from the `Z:` drive.

<p align="center">
  <img src="https://user-images.githubusercontent.com/48332137/195276956-5124a520-3324-4630-84f9-b095eb6ea5d4.png">
</p>

[[Reference](https://github.com/dosbox-staging/dosbox-staging/pull/2020)]

[[Top]]

---
# `MOUNT`

Mounts a *directory* from the host OS to a drive letter.

<p align="center">
<img src="https://github-production-user-asset-6210df.s3.amazonaws.com/43938622/284093268-14811840-06f9-4550-b5fa-863a38b4f0cb.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAIWNJYAX4CSVEH53A%2F20231126%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20231126T043518Z&X-Amz-Expires=300&X-Amz-Signature=81a49560f97efee8236f320d51b503da6489dd2985a66325b04f42039a821444&X-Amz-SignedHeaders=host&actor_id=43938622&key_id=0&repo_id=208509888" width="630" length="520">
</p>

[[Top]]

---
# `MOUSECTL`

`MOUSECTL.COM` is a mouse configuration tool now available from the `Z:` drive. Sometimes DOS mouse drivers used to provide companion tools, allowing users to set various parameters. This tools is intended to serve a similar purpose. One benefit of using the tool is to map a single physical mouse to a given interface. Meaning [Settlers and Settlers II] can now be played by two human players on a _single_ computer, each player controlling the game with their own mouse.

<p align="center">
  <img src="https://user-images.githubusercontent.com/48332137/194546419-99e3e319-2355-464e-910d-e6f47ebf7f94.png">
  <img src="https://user-images.githubusercontent.com/48332137/194510290-d315a113-13b2-47f7-9ed6-10a64df86ed3.png">
</p>

A new `[mouse]` section has been added to the [Global config file].

<details>
  <summary>Click to expand</summary>

```ini
[mouse]
#   mouse_sensitivity: Default mouse sensitivity. Works exponentially, add 10 to double the effect.
#                      Negative values reverse mouse direction, 0 disables the movement completely.
#                      The optional second parameter specifies vertical sensitivity (e.g. 30,40).
#                      Setting can be adjusted in runtime (also per mouse interface) using internal
#                      MOUSECTL.COM tool, available on drive Z:.
#     mouse_raw_input: Enable to bypass your operating system's mouse acceleration and sensitivity
#                      settings. Works in fullscreen or when the mouse is captured in window mode.
#    dos_mouse_driver: Enable built-in DOS mouse driver.
#                      Notes:
#                         Disable if you intend to use original MOUSE.COM driver in emulated DOS.
#                         When guest OS is booted, built-in driver gets disabled automatically.
# dos_mouse_immediate: Updates mouse movement counters immediately, without waiting for interrupt.
#                      May improve gameplay, especially in fast paced games (arcade, FPS, etc.) - as
#                      for some games it effectively boosts the mouse sampling rate to 1000 Hz, without
#                      increasing interrupt overhead.
#                      Might cause compatibility issues. List of known incompatible games:
#                         - Ultima Underworld: The Stygian Abyss
#                         - Ultima Underworld II: Labyrinth of Worlds
#                      Please file a bug with the project if you find another game that fails when
#                      this is enabled, we will update this list.
#     ps2_mouse_model: PS/2 AUX port mouse model:
#                         standard:       3 buttons, standard PS/2 mouse.
#                         intellimouse:   3 buttons + wheel, Microsoft IntelliMouse.
#                      Default: intellimouse
#                      Possible values: standard, intellimouse.
#     com_mouse_model: COM (serial) port default mouse model:
#                         2button:        2 buttons, Microsoft mouse.
#                         3button:        3 buttons, Logitech mouse, mostly compatible with Microsoft mouse.
#                         wheel:          3 buttons + wheel, mostly compatible with Microsoft mouse.
#                         msm:            3 buttons, Mouse Systems mouse, NOT COMPATIBLE with Microsoft mouse.
#                         2button+msm:    Automatic choice between 2button and msm.
#                         3button+msm:    Automatic choice between 3button and msm.
#                         wheel+msm:      Automatic choice between wheel and msm.
#                      Default: wheel+msm
#                      Notes:
#                         Go to [serial] section to enable/disable COM port mice.
#                      Possible values: 2button, 3button, wheel, msm, 2button+msm, 3button+msm, wheel+msm.

mouse_sensitivity   = 50
mouse_raw_input     = true
dos_mouse_driver    = true
dos_mouse_immediate = false
ps2_mouse_model     = intellimouse
com_mouse_model     = wheel+msm
```

</details>


[[Reference](https://github.com/dosbox-staging/dosbox-staging/pull/2000)]

[[Top]]

---
# `RESCAN`

Scans for changes on mounted DOS drives.

```
Usage:
  rescan DRIVE
  rescan [/a]

Where:
  DRIVE is the drive to scan for changes.

Notes:
  - Running rescan without an argument scans for changes of the current drive.
  - Changes to this drive made on the host will then be reflected inside DOS.
  - You can also scan for changes on all mounted drives with the /a option.

Examples:
  rescan c:
  rescan /a
```

[[Top]]

---
# `XCOPY`

**Note: Available in Dosbox-Staging 0.79 and later.**

Copies files and directory trees.

## Usage:

```
XCOPY source [destination] [/switches]

  source       Specifies the directory and/or name of file(s) to copy.
  destination  Specifies the location and/or name of new file(s).
  /A           Copies only files with the archive attribute set and doesn't
               change the attribute.
  /C           Continues copying even if errors occur.
  /D[:M/D/Y]   Copies only files which have been changed on or after the
               specified date. When no date is specified, only files which are
               newer than existing destination files will be copied.
  /E           Copies any subdirectories, even if empty.
  /F           Display full source and destination name.
  /H           Copies hidden and system files as well as unprotected files.
  /I           If destination does not exist and copying more than one file,
               assume destination is a directory.
  /L           List files without copying them. (simulates copying)
  /M           Copies only files with the archive attribute set and turns off
               the archive attribute of the source files after copying them.
  /N           Suppresses prompting to confirm you want to overwrite an
               existing destination file and skips these files.
  /P           Prompts for confirmation before creating each destination file.
  /Q           Quiet mode, don't show copied filenames.
  /R           Overwrite read-only files as well as unprotected files.
  /S           Copies directories and subdirectories except empty ones.
  /T           Creates directory tree without copying files. Empty directories
               will not be copied. To copy them add switch /E.
  /V           Verifies each new file.
  /W           Waits for a keypress before beginning.
  /Y           Suppresses prompting to confirm you want to overwrite an
               existing destination file and overwrites these files.
  /-Y          Causes prompting to confirm you want to overwrite an existing
               destination file.

The switch /Y or /N may be preset in the COPYCMD environment variable.
This may be overridden with /-Y on the command line.

```

[[Top]]

---

[`AUTOTYPE` candidates]: AUTOTYPE-Candidates
[config file examples]: Config-file-examples
[`CTRL+F4`]: Special-Keys
[`DIR`]: #dir
[Global config file]: Config-file-examples#global-config-file
[GNU]: https://www.gnu.org/
[GNU `ls`]: https://en.wikipedia.org/wiki/Ls
[Keymapper]: Keymapper
[KGB]: https://en.wikipedia.org/wiki/KGB_(video_game)
[`SCANCODE`]: http://bretjohnson.us/index.htm
[SDL scancode]: https://wiki.libsdl.org/SDL_GetScancodeName
[Settlers and Settlers II]: Control-issues#settlers--settlers-ii
[Top]: DOS-Commands