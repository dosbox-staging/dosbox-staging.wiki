# How to add utilities?

You can run your favourite command-line helper utilities with DOSBox Staging. Let's take [DOSKEY](https://en.wikipedia.org/wiki/DOSKEY) as an example to illustrate our case. 

1. First download @Wengier's enhanced [DOSKEY](http://paulhoule.com/doskey/).
2. Let's place it (along with any other tools) in a common utility directory (refered as `u_drive` hereafter).
3. In your [default config file](https://github.com/dosbox-staging/dosbox-staging/wiki/Config-file-examples#default-config-file)'s `[autoexec]` section mount that directory as `U:` drive and add it to your `PATH`.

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