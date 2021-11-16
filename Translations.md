<details>

<summary>
Table of index (click to expand)
</summary>

- [Translation Packs](#translation-packs)
- [Installation](#installation)

</details>

# Translation Packs

German [DE]:

[0.77.1](https://anttipeltola.eu/misc/dosbox/0771_de.zip)

Spanish [ES]:

[0.77.1](https://anttipeltola.eu/misc/dosbox/0771_es.zip)

French [FR]:

[0.77.1](https://anttipeltola.eu/misc/dosbox/0771_fr.zip)

Italian [IT]:

[0.77.1](https://anttipeltola.eu/misc/dosbox/0771_it.zip)

Polish [PL]:

[0.77.1](https://anttipeltola.eu/misc/dosbox/0771_pl.zip)

Russian [RU]:

[0.77.1](https://anttipeltola.eu/misc/dosbox/0771_ru.zip)

English (for translators) [EN]:

[0.77.1](https://anttipeltola.eu/misc/dosbox/0771_en.zip)

If you update any of these packs contact [@Grounded0] (https://github.com/Grounded0) on our Discord or on Libera/OFTC/IRCnet/EFnet and i will briefly add the updated pack to be served on a quality hosting provider.

# Installation

Copy unpacked files into your `translations` directory under DOSBox Staging configuration directory.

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