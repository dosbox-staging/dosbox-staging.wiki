# DOSKEY

You can run your favourite command-line helper utilities with DOSBox Staging.

1. Download @Wengier's enhanced [DOSKEY](http://paulhoule.com/doskey/).
2. Place it (along with any other tools) in a common _utilities directory_ (refered as `u_drive` hereafter).
3. Add a few lines to your [default config file](https://github.com/dosbox-staging/dosbox-staging/wiki/Config-file-examples#default-config-file)'s `[autoexec]` section to mount that directory as the `U:` drive and to add it to your `PATH`.

You should end up with:

```ini
[autoexec]
@echo off
mount u ~/.config/dosbox/u_drive
set PATH=%PATH%;u:\
LH doskey
```

Now, whenever you run DOSBox Staging, DOSKEY will be loaded in high-memory:

![](https://user-images.githubusercontent.com/1557255/130299314-f1f89689-dd69-4652-8278-512ed29041ac.png)

---