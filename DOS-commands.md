<details>
  <summary>Table of index (click to expand)</summary>

- [`AUTOTYPE`](#AUTOTYPE)
- [`DIR`](#dir)
- [`IMGMOUNT`](#IMGMOUNT)
- [`ls`](#ls)
- [`MORE`](#MORE)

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

## Comparative example:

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

`MORE.COM` is available on  Z:drive.

<p align="center">
  <img src="https://user-images.githubusercontent.com/48332137/195276956-5124a520-3324-4630-84f9-b095eb6ea5d4.png">
</p>

[[Reference](https://github.com/dosbox-staging/dosbox-staging/pull/2020)]

[[Top]]

---

[`AUTOTYPE` candidates]: AUTOTYPE-Candidates
[config file examples]: Config-file-examples
[`CTRL+F4`]: Special-Keys
[`DIR`]: #dir
[GNU]: https://www.gnu.org/
[GNU `ls`]: https://en.wikipedia.org/wiki/Ls
[Keymapper]: Keymapper
[KGB]: https://en.wikipedia.org/wiki/KGB_(video_game)
[`SCANCODE`]: http://bretjohnson.us/index.htm
[SDL scancode]: https://wiki.libsdl.org/SDL_GetScancodeName
[Top]: DOS-Commands