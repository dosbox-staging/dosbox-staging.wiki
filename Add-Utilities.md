- [Introduction](#introduction)
- [Create a `U:` drive](#create-a-u-drive)
- [How to get utilities?](#how-to-get-utilities)
- [Examples](#examples)

---
# Introduction

[[Top](Add-Utilities)]

---
# Create a `U:` drive

[[Top](Add-Utilities)]

---
# How to get utilities?

For users needing more command-line tools and utilities, we recommend [downloading the FreeDOS **BonusCD**](https://www.freedos.org/download/), mounting it, and running the `fdimples.exe` package manager:

![fdimples](https://user-images.githubusercontent.com/1557255/133805687-528d9827-dd0f-42f8-988a-40be5011d370.png)

![fdimples-sound](https://user-images.githubusercontent.com/1557255/133805691-8bae09ef-be0b-4e49-8923-edaaaaf4dfb1.png)

Excellent step-by-step instructions are provided by Jim Hall, the author of FreeDOS on [that page](http://www.freedos.org/books/get-started/june10-using-fdimples.html).

[[Top](Add-Utilities)]

---
# Examples
## DOSKEY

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

[[Top](Add-Utilities)]

---