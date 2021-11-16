<details>

<summary>
Table of index (click to expand)
</summary>

- [Introduction](#introduction)
- [Installation for 0.77.1](#installation-for-0771)

</details>

# Introduction

Translations are currently provided for: French, German, Italian, Polish, Russian, and Spanish.

# Installation for 0.77.1

Copy the bundled `translations` directory into your DOSBox Staging configuration directory.

(macOS users: Right click the `dosbox-staging.app` application bundle and select "Show Package Contents". The `translations` folder is inside `Contents/resources/`.)

After copying the directory, you will have:

```
Linux: /home/username/.config/dosbox/translations/
macOS: ~/Library/Preferences/DOSBox/translations/
Windows: C:\Users\<username>\AppData\Local\DOSBox\translations\
```

Load your language on the command-line:

```
dosbox -lang de
dosbox -lang es
dosbox -lang fr
dosbox -lang it
dosbox -lang pl
dosbox -lang ru
```

Or via primary or local conf file:

```
[dosbox]
language = de
# de, es, fr, it, pl, ru
```

Quick-tip: use `dosbox -editconf` to open your conf file.