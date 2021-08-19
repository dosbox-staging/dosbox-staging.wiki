- [Configuration](#configuration)
  - [Where is the config file?](#where-is-the-config-file)
  - [Can I override just some settings for a game?](#can-i-override-just-some-settings-for-a-game)
  - [How is autoexec handled when using multiple config files?](#how-is-autoexec-handled-when-using-multiple-config-files)
- [Raspberry Pi](#raspberry-pi)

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

### How is autoexec handled when using multiple config files?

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

### References
- https://github.com/dosbox-staging/dosbox-staging/issues/326#issuecomment-625169534
- https://github.com/dosbox-staging/dosbox-staging/issues/326#issuecomment-625270315

---
# Raspberry Pi
It's worth mentioning that prior to DOSBox Staging 0.78 it was required to set a fixed amount of cycles either globally (via `dosbox-staging.conf`) or per game/application. Starting with release 0.78 a major performance boost allows for proper use of cycles = auto. This setting is now recommended and should work in most scenario. In case your game speed remains slow/fast then you'll have to set a fixed amount of cycles instead. Check that [section](https://github.com/dosbox-staging/dosbox-staging/wiki/Config-file-examples) for some examples.

### Pi3B+
With DOSBox Staging on a **Pi3B+** without overclock (stock) it's possible to get up to **34000 cycles**. Meaning a solid equivalent of a 486DX2 or even Pentium 60 according to [that page](https://www.dosbox.com/wiki/Performance). Below a typical `cpu` setting working with majority of games. Feel free to look at the [DOSbox' documentation](https://www.dosbox.com/wiki/Configuration:CPU) for further details.

``` ini
[cpu]
cycles = max 95% limit 34000
```

Whenever a game is running **too fast or too slow** you'll have to rely on the `fixed` parameter of `cycles`. Good example with Wing Commander (1 and 2):
``` ini
[cpu]
cycles = fixed 4000
```

### Pi4
With DOSBox Staging prior to 0.78 on a **Pi4** without overclock (stock) it was possible to get up to **35000 cycles**. Roughly the same as Pi3 above. For most demanding games you can have relatively decent results by setting:
``` ini
[cpu]
cycles = 35000
```

---