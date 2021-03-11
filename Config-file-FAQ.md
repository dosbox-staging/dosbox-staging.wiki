# Frequently Asked Questions

- [Where is the config file?](#where-is-the-config-file)
- [Can I override just some settings for a game?](#can-i-override-just-some-settings-for-a-game)
- [How is autoexec handled when using multiple config files?](#how-is-autoexec-handled-when-using-multiple-config-files)
- [Any examples?](https://github.com/dosbox-staging/dosbox-staging/wiki/Config-file-examples)

---

## Where is the config file?

- **Linux**:  `~/.config/dosbox/`
- **macOS**: `~/Library/Preferences/DOSBox/`
- **Windows**: `C:\Users\<username>\AppData\Local\DOSBox\`

Linux users can customize the parent (`.config/`) location by setting the `XDG_CONFIG_HOME` environment variable.

---

## Can I override just some settings for a game?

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

---

## How is autoexec handled when using multiple config files?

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

---

## References
- https://github.com/dosbox-staging/dosbox-staging/issues/326#issuecomment-625169534
- https://github.com/dosbox-staging/dosbox-staging/issues/326#issuecomment-625270315
