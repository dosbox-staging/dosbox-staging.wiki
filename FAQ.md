- Audio
  - [Are AWE32/64 soundcards emulated?](#are-awe3264-soundcards-emulated)
  - [`oplrate` and `gusrate` are gone?](#oplrate-and-gusrate-are-gone)
  - [MIDI](#midi)
    - [How can I tell what CM32 rom file version I have?](#how-can-i-tell-what-cm32-rom-file-version-i-have)
- Configuration
  - [Where is the config file?](#where-is-the-config-file)
  - [Can I override just some settings for a game?](#can-i-override-just-some-settings-for-a-game)
  - [How is `[autoexec]` handled when using multiple config files?](#how-is-autoexec-handled-when-using-multiple-config-files)
  - [Update the default config file](#update-the-default-config-file)
- Video
  - [Pipeline Breakdown](#pipeline-breakdown)
  - [Is a scaler needed or ignored if using `windowresolution=large`?](#is-a-scaler-needed-or-ignored-if-using-windowresolution--large)
- Miscellaneous
  - [Does the `ver` setting just do the same thing as typing `VER` inside DOS?](#does-the-ver-setting-just-do-the-same-thing-as-typing-ver-inside-dos)
  - [My files/directories are not listed/refreshed](#my-filesdirectories-are-not-listedrefreshed)
  - [Raspberry Pi](#raspberry-pi)
  - [Shortcuts](#shortcuts)

---
# Audio

## Are AWE32/64 soundcards emulated?

No. According to the [README](https://github.com/dosbox-staging/dosbox-staging/blob/master/README):
```
- SoundBlaster 16 / SoundBlaster Pro I & II / SoundBlaster I & II
      By default DOSBox provides SoundBlaster 16 level 16-bit stereo sound.
      You can select a different SoundBlaster version in the configuration of
      DOSBox. AWE32 music is not emulated as you can use MPU-401 instead.
```

Further reading and comments available in that [discussion](https://www.vogons.org/viewtopic.php?f=31&t=10705).

## `oplrate` and `gusrate` are gone?

Means everything except `pcrate` and `tandyrate` is controlled by the mixer rate value. Eventually we will get rid of those too; but need to do the work to confirm we can and that there are no audio regressions.

## MIDI
### How can I tell what CM32 rom file version I have?

A console message will describe the version of ROM being used, for example:
```
MT32: Initialized CM-32L/LAPC-I Control v1.02
```

[[Top](FAQ)]

---
# Configuration

### Where is the config file?

- **Linux**:  `~/.config/dosbox/`
- **macOS**: `~/Library/Preferences/DOSBox/`
- **Windows**: `C:\Users\<username>\AppData\Local\DOSBox\`

Linux users can customize the parent (`.config/`) location by setting the `XDG_CONFIG_HOME` environment variable.

### Can I override just some settings for a game?

**Yes**. You can use the `-conf` or `-userconf` parameters to load multiple "layered" configurations, where subsequent config files override settings from the prior ones (except the `autoexec` section, which is merged and launched in sequence). For example:

``` shell
$ ./dosbox -userconf -conf A.conf -conf B.conf
```

1. First, your default configuration (`-userconf`) file is loaded.
1. Second, `A.conf` is loaded, overriding any settings from your default configuration.
1. Finally, `B.conf` is loaded, further overriding settings applied by A and the default configuration.

Default behavior:
- If no `-conf` parameters are passed, then `dosbox-staging.conf` from **current working directory is used** (only this file; it doesn't matter directory is loaded as drive C or not).
- If there's no `dosbox-staging.conf` in current working directory, then default conf file is used (default path for stable release: `~/.config/dosbox/dosbox-staging.conf`).
- If default file does not exist, then a new one is generated.

You can see exactly which files were loaded on stderr/terminal output (I know, not the best place); they are prefixed with `CONFIG`, e.g.:

```
$ ./dosbox 
dosbox-staging version 0.7x
---
CONFIG: Loading primary file /home/dreamer_/.config/dosbox/dosbox-staging.conf
```

### How is `[autoexec]` handled when using multiple config files?

File `a.conf` has "@echo A" inside, file `b.conf` has "@echo B" inside - when user runs:

```
$ ./dosbox -c "@echo C" -conf a.conf -conf b.conf
```

Then DOSBox Staging shell will output:
```
A
B
C
```

[[Reference #1](https://github.com/dosbox-staging/dosbox-staging/issues/326#issuecomment-625169534)] | [[Reference #2](https://github.com/dosbox-staging/dosbox-staging/issues/326#issuecomment-625270315)]

### Update the default config file

After you upgrade your DOSBox Staging binary it's wise to update your `dosbox-staging.conf` as well. Your existing settings will be retained however extraneous comments will be dropped.

You have to run DOSBox Staging first then type in the following command:
```
C:\>config -wc
```

[[Top](FAQ)]

---
# Video

## Pipeline Breakdown

DOS video mode > SW Scaler > HW Processing `output=` > Host output `texture_renderer=`

1. **DOS video mode**: this is an emulated video mode used by the game. For example, the game might be drawing a 320x200 pixel image of VGA data to the emulated video card, thinking it's running on CRT at 70 Hz. But really its just writing to a 320x200 memory block in DOSBox.
2. **SW Scaler**: historically, the next step scaled up the image using software routines. Using things like normal2x are no longer needed because the next step can do that in hardware.
3. **HW Processing**: will use accelerated routines to scale the image to the desired window size. The `output =` setting also lets us fine-tune the type of scaling - be it "soft", nearest-neighbour (`nb`), or pixel-perfect (`pp`).
    If we're processing the image using OpenGL routines (`output = opengl*`) then the configured `glshader =` will also be applied.
    If we're processing using SDL's accelerated routines (`output = texture*`), then we forfeit the ability to apply GL shaders, however we still get accelerated scaling brokered by SDL.
4. **Host output**: Finally we have the interface to the host, and deciding what hardware API should be used to hand over the processed image. This is best left to `auto` to let SDL pick the best choice (be it OpenGLES2 on the Raspberry Pi, Vulkan on macOS, OpenGL on Linux, or Direct3D on Windows).

### What's considered the best generic choice

If you don't care about `glshaders` and prefer sharp pixels, then `output = texturenb` and `texture_renderer = auto` is universally compatible across platforms (macOS, Pi, Window, Linux, and even others). This works great on everything we've thrown at it.

... But if you want shaders, then use `output = openglnb` and `texture_renderer = auto`.

Additionally, you can switch from `nb` to `pp`, if you want pixel perfect (in both scenarios).

### Does that mean `output = texturenb` with `texture_renderer = opengl` is the same as just having `output = opengnb`?

* Yes, in that both images will be scaled to nearest neighbour.
* No, in that `output = opengl` means the DOS output will be processed using OpenGL routines, and the selected `glshader` will be applied. Whereas `output = texture` means the DOS output will be processed using SDL's routines, so `glshaders` won't be applied.

[[Reference](https://github.com/dosbox-staging/dosbox-staging/issues/1129#issuecomment-875871171)]

## Is a scaler needed or ignored if using `windowresolution = large`?

For standard scaling, set `scaler = none` and let it be done in hardware instead (the only remaining use for scaler is for people who still want to use things like 2xsai, super2xsai, supereagle, etc..). [[Reference](https://github.com/dosbox-staging/dosbox-staging/issues/1129#issuecomment-875878402)]

[[Top](FAQ)]

---
# Miscellaneous

## Does the `ver` setting just do the same thing as typing `VER` inside DOS?

The `ver` setting generally functions the same as `VER SET`. The `VER` command itself shows the DOS version, whereas `VER SET` will set a DOS version. With the `ver` setting you can specify a DOS version at start. [[Reference](https://github.com/dosbox-staging/dosbox-staging/issues/1129#issuecomment-875038489)]

## My files/directories are not listed/refreshed

While working in **DOS mode** (the famous `C:\>` prompt) it's possible to add/remove files or directories from the _host_ Operating System at the same time. For instance you're installing a game which takes few minutes to complete. In parallel you decide to copy over a patch (eg. `patch.exe`) into the game directory from your Operating System. At the end of the installation if you go the game directory and type in the [`DIR`](https://github.com/dosbox-staging/dosbox-staging/wiki/DIR-Command) command `patch.exe` will not be listed there. For it to be listed you'll have **to refresh the DOS drive's cache**. You have several ways to accomplish such task.

### `rescan` 
The `rescan` command will force DOSBox to re-read the directory structure. At the DOS prompt simply enter this command:
```
C:\>rescan
```

### `CTRL+F4`
Same as for the `rescan` command above. Just press `CTRL` and `F4` at the same time while in DOS mode to have your drive's cache refreshed. Note it's the same [key-combination](https://github.com/dosbox-staging/dosbox-staging/wiki/Special-Keys#default-binding) as for cycling through mounted CD/disk images using [`IMGMOUNT`](https://github.com/dosbox-staging/dosbox-staging/wiki/Imgmount).

### mount folder as floppy
Thanks again to @ripsaw8080 for this tip. The workaround is being described [there](https://www.vogons.org/viewtopic.php?p=480023#p480023). In short the cache is not used for floppy drives. Please do note there are **potential drawbacks** with this method.


## Raspberry Pi
It's worth mentioning that prior to DOSBox Staging 0.78 it was required to set a fixed amount of cycles either globally (via `dosbox-staging.conf`) or per game/application. Starting with release 0.78 a major performance boost allows for proper use of `cycles = auto`. This setting is now recommended and should work in most scenario. In case your game speed remains slow/fast then you have no choice but to set a fixed amount of cycles instead. Check that [section](https://github.com/dosbox-staging/dosbox-staging/wiki/Config-file-examples) for examples.

### Pi3B+
With DOSBox Staging on a **Pi3B+** with no overclock (stock) it's possible to get up to **34000 cycles**. Meaning a rough equivalent of a 486DX2 according to [that page](https://www.dosbox.com/wiki/Performance). Below a `cpu` setting working with majority of games. Feel free to look at the [DOSbox' documentation](https://www.dosbox.com/wiki/Configuration:CPU) for further details.

``` ini
[cpu]
cycles = max 95% limit 34000
```

Again should a game be running **too fast** or **too slow** you'll have to rely on a `fixed` count of cycles. Good example with Wing Commander (1 and 2):
``` ini
[cpu]
cycles = fixed 4000
```

### Pi4
Note: with DOSBox Staging 0.78 and above, performance on this device has been greatly improved. Therefore the below is no longer valid. It is left there for the record.

With DOSBox Staging **prior** to release 0.78 on a Pi4 with no overclock (stock) it was only possible to get up to **35000 cycles**. Roughly the same as a Pi3 above. For most demanding games you could have relatively decent results by setting:
``` ini
[cpu]
cycles = 35000
```

## Shortcuts

thanks to @es20490446e for sharing!

DOSBox and DOSBox Staging in general allow for a large variety of setups in order to run DOS programs without having to type the same commands all the time. Using _shortcuts_ from your Operating System could be a solution.

For instance try to create a shortcut with a **target** set as:

```
"<pathToDosboxExe>" "<pathToProgramExe>" -fullscreen -exit
```

Should your game or application do rely on CD/disk image(s) (`.iso`, `.cue` or `.img`), try this instead - mind the quotes:

```
"<pathToDosboxExe>" -c "mount c <pathToProgramDir>" -c "imgmount d <pathToDiskImage#1> <pathToDiskImage#2...> -t cdrom" <pathToProgramExe> -fullscreen -exit
```

[[Top](FAQ)]

---