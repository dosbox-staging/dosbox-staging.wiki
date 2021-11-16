<details>

<summary>
Table of index (click to expand)
</summary>

- [Translation Packs](#translation-packs)
- [Installation](#installation)

</details>

# Translation Packs

German [DE]:

Spanish [ES]:

French [FR]:

Italian [IT]:

Polish [PL]:

Russian [RU]:

If you update any of these packs contact @Grounded0 on our Discord or on Libera/OFTC/IRCnet/EFnet and i will briefly add the updated pack to be served on a quality hosting provider.

# Installation

French, German, Italian, Polish, Russian, and Spanish users: copy unpacked files into your `translations` directory under DOSBox Staging configuration directory.

After creating the directory, you will have:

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