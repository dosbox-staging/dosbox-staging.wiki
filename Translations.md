<details>

<summary>
Table of index (click to expand)
</summary>

- [Translation Packs](#translation-packs)
- [Installation](#installation)

</details>

# Translation Packs

# Installation

French, German, Italian, Polish, Russian, and Spanish users: move the bundled translations directory into your DOSBox Staging configuration directory.

(macOS users: Right click the dosbox-staging.app file and select "Show Package Contents". The translations folder is inside Contents/resources/.)

After the move, you will have:

Linux: /home/username/.config/dosbox/translations/
macOS: ~/Library/Preferences/DOSBox/translations/
Windows: C:\Users\<username>\AppData\Local\DOSBox\translations\
Load your language on the command-line:

dosbox -lang de
dosbox -lang es
dosbox -lang fr
dosbox -lang it
dosbox -lang pl
dosbox -lang ru
Or via primary or local conf file:

```[dosbox]
language = de
# de, es, fr, it, pl, ru
```

Quick-tip: use dosbox -editconf to open your conf file.

For future reference, the above is also discussed in the README.