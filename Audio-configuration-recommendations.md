<details>
  <summary>Table of contents (click to expand)</summary>

- **OPL2**
  * [688 Attack Sub](#688-attack-sub)
  * [Alone in the Dark](#alone-in-the-dark)
  * [Budokan — The Martial Spirit](#budokan--the-martial-spirit)
  * [Conquest of Camelot](#conquest-of-camelot)
  * [Darkseed](#darkseed)
  * [Drakkhen](#drakkhen)
  * [Eye of the Beholder I](#eye-of-the-beholder-i)
  * [Eye of the Beholder II](#eye-of-the-beholder-ii)
  * [Gods](#gods)
  * [Inca (floppy version)](#inca-floppy-version)
  * [Indiana Jones and the Last Crusade](#indiana-jones-and-the-last-crusade)
  * [Laser Squad](#laser-squad)
  * [Prince of Persia](#prince-of-persia)
  * [Secret of Monkey Island, The (floppy version)](#secret-of-monkey-island-the-floppy-version)
  * [Ultima VI — The False Prophet](#ultima-vi--the-false-prophet)
  * [Vinyl Goddess from Mars](#vinyl-goddess-from-mars)
  * [X-COM — UFO Defense](#x-com--ufo-defense)

- **Dual OPL2**
  * [Dungeon Master II — The Legend of Skullkeep](#dungeon-master-ii--the-legend-of-skullkeep)
  * [Elvira — Mistress of the Dark](#elvira--mistress-of-the-dark)
  * [Knights of Xentar](#knights-of-xentar)
  * [Legend of Kyrandia Book 1](#legend-of-kyrandia-book-1)
  * [Quest for Glory II — Trial by Fire](#quest-for-glory-ii--trial-by-fire)
  * [Space Quest III — The Pirates of Pestulon](#space-quest-iii--the-pirates-of-pestulon)
  * [Ultima Underworld — The Stygian Abyss](#ultima-underworld--the-stygian-abyss)

- **OPL3**
  * [Cybersphere](#cybersphere)
  * [Darkseed II](#darkseed-ii)
  * [KGB](#kgb)
  * [WarCraft — Orcs and Humans](#warcraft--orcs-and-humans)

- **Tandy**
  * [688 Attack Sub](#688-attack-sub-1)
  * [Arkanoid](#arkanoid)
  * [Budokan — The Martial Spirit](#budokan--the-martial-spirit-1)
  * [Defender of the Crown](#defender-of-the-crown)
  * [King's Quest I — Quest for the Crown](#kings-quest-i--quest-for-the-crown)
  * [King's Quest II — Romancing the Throne](#kings-quest-ii--romancing-the-throne)
  * [Leisure Suit Larry 1 — Land of the Lounge Lizards](#leisure-suit-larry-1--land-of-the-lounge-lizards)
  * [Manhunter I — New York](#manhunter-i--new-york)
  * [Maniac Mansion](#maniac-mansion)
  * [Maniac Mansion Enhanced](#maniac-mansion-enhanced)
  * [Police Quest 1 — In Pursuit of the Death Angel](#police-quest-1--in-pursuit-of-the-death-angel)
  * [Skate or Die!](#skate-or-die)
  * [Ski or Die!](#ski-or-die)
  * [Space Quest I — The Sarien Encounter](#space-quest-i--the-sarien-encounter-ega)
  * [Space Quest II — Vohauls Revenge](#space-quest-ii--vohauls-revenge)
  * [Zak McKracken and the Alien Mindbenders Enhanced](#zak-mckracken-and-the-alien-mindbenders-enhanced)

- **Creative Music System (CMS)**
  * [Budokan — The Martial Spirit](#budokan--the-martial-spirit-2)
  * [Laura Bow 1 — The Colonel's Bequest](#laura-bow-1--the-colonels-bequest)
  * [Secret of Monkey Island, The (floppy version)](#secret-of-monkey-island-the-floppy-version-1)
  * [Times of Lore](#times-of-lore)
  * [EcoQuest](#ecoquest)

- **SoundBlaster DAC**
  * [Pinball Dreams](#pinball-dreams)

- **Gravis Ultrasound**
  * [Dark Sun — Shattered Lands](#dark-sun--shattered-lands)

</details>

---
# Introduction

Many people go for the "best" supported audio device when playing DOS/Windows 3.1 games, which is often the Roland MT-32 or the SC-55. While this is a perfectly valid choice and there's no arguing with taste, of course, it would be a mistake to outright dismiss all other audio options supported by these games, labelling them as "inferior".

First of all, some people have fond memories of the AdLib, CMS or Tandy soundtracks as they experienced the games on these devices in their youth (remember, the Roland MT-32 was prohibitively expensive for the vast majority of home computer users for a long time, especially outside of the USA).

Secondly, some people feel that music written for these relatively simple synthesizers exudes a certain charm that is missing from the much more polished MT-32, General MIDI and CD-DA soundtracks.

And finally, for someone even just remotely interested in video game and synth music, experimenting with the variety of audio options and listening to different representations of the same soundtrack can be tons of fun!

Taking advantage of the advanced sound enhancement features of DOSBox Staging, such as accurate analog output filter emulation, spatial effects (chorus & reverb) and stereo crossfeed can certainly elevate these synth soundtracks to a whole other level. The below sound related configuration snippets contain such settings that should serve as useful starting points, and will hopefully kickstart your imagination to come up with your own custom configs for other games. All config snippets assume the default DOSBox Staging configuration.

As always, have fun and experiment! 😎 

---
# OPL2

## 688 Attack Sub 

```ini
[sblaster]
sbtype = sbpro1
sb_filter = auto

[mixer]
reverb = medium
chorus = normal
```



## Alone in the Dark

You need to configure the game for **Sound Blaster** / **Sound Blaster (DMA)** sound with this config (it would before starting the intro if you select the Sound Blaster Pro option).

```ini
[sblaster]
sbtype = sbpro1
sb_filter = auto

[mixer]
reverb = large
chorus = normal

[autoexec]
mixer sb 85 /noshow
```

## Budokan — The Martial Spirit

```ini
[sblaster]
sbtype = sbpro1
sb_filter = auto

[mixer]
reverb = large
chorus = strong
```

## Conquest of Camelot

```ini
[sblaster]
sbtype = sbpro1
sb_filter = auto

[mixer]
reverb = large
chorus = normal
```

## Darkseed

```ini
[sblaster]
sbtype = sbpro1
sb_filter = auto

[mixer]
reverb = medium
chorus = normal

[autoexec]
mixer master 150 /noshow
```

## Drakkhen

```ini
[sblaster]
sbtype = sbpro1
sb_filter = auto

[mixer]
reverb = small
chorus = strong
```

## Eye of the Beholder I

```ini
[sblaster]
sbtype = sbpro1
sb_filter = auto

[mixer]
reverb = small
chorus = normal
```

## Eye of the Beholder II

```ini
[sblaster]
sbtype = sbpro1
sb_filter = auto

[mixer]
reverb = small
chorus = normal
```

## Gods

```ini
[sblaster]
sbtype = sbpro1
sb_filter = auto

[mixer]
reverb = small
chorus = normal
```

## Inca (floppy version)

```ini
[sblaster]
sbtype = sb16
sb_filter = auto

[mixer]
reverb = huge
chorus = normal

[autoexec]
mixer master 60 sb 70 /noshow
```

## Indiana Jones and the Last Crusade

```ini
[sblaster]
sbtype = sbpro1
sb_filter = auto

[mixer]
reverb = medium
chorus = strong
```

## Laser Squad

```ini
[sblaster]
sbtype = sbpro1
sb_filter = auto

[mixer]
reverb = large
chorus = normal
```

## Prince of Persia

```ini
[sblaster]
sbtype = sbpro1
sb_filter = auto

[mixer]
reverb = large
chorus = normal
```

## Secret of Monkey Island, The (floppy version)

```ini
[sblaster]
sbtype = sbpro1
sb_filter = auto

[mixer]
reverb = medium
chorus = normal
```

## Ultima VI — The False Prophet

```ini
[sblaster]
sbtype = sbpro1
sb_filter = auto

[mixer]
reverb = medium
chorus = normal
```

## Vinyl Goddess from Mars

```ini
[sblaster]
sbtype = sbpro1
sb_filter = auto

[mixer]
crossfeed = on
reverb = medium
chorus = normal
```

## X-COM — UFO Defense

```ini
[sblaster]
sbtype = sb16
sb_filter = auto

[mixer]
reverb = huge
chorus = normal

[autoexec]
mixer master 200 /noshow
```

[[Top]]

---
# Dual OPL2

## Dungeon Master II — The Legend of Skullkeep

```ini
[sblaster]
sbtype = sbpro2
sb_filter = sb16

[mixer]
crossfeed = on
reverb = huge
chorus = normal
```

## Elvira — Mistress of the Dark

```ini
[sblaster]
sbtype = sbpro1
sb_filter = auto

[mixer]
crossfeed = on
reverb = medium
chorus = normal
```

## Knights of Xentar

```ini
[sblaster]
sbtype = sbpro1
sb_filter = auto

[mixer]
crossfeed = on
reverb = medium
chorus = normal

[autoexec]
mixer sb 40 /noshow
```

## Legend of Kyrandia Book 1

```ini
[sblaster]
sbtype = sbpro2
sb_filter = auto

[mixer]
crossfeed = on
reverb = large
chorus = normal

[autoexec]
mixer fm 150 sb 70 /noshow
```

## Quest for Glory II — Trial by Fire

```ini
[sblaster]
sbtype = sbpro1
sb_filter = auto

[mixer]
crossfeed = on
reverb = large
chorus = strong
```

## Space Quest III — The Pirates of Pestulon

```ini
[sblaster]
sbtype = sbpro1
sb_filter = auto
opl_filter = off

[mixer]
reverb = small
chorus = subtle
```

## Ultima Underworld — The Stygian Abyss

```ini
[sblaster]
sbtype = sbpro1
sb_filter = auto
sbmixer = false
opl_filter = off

[mixer]
crossfeed = on
reverb = large
chorus = subtle

[autoexec]
mixer master 160 sb 40 /noshow
```

[[Top]]

---
# OPL3

## Cybersphere

```ini
[sblaster]
sbtype = sb16
sb_filter = auto

[mixer]
crossfeed = on
reverb = small
chorus = normal
```

## Darkseed II

```ini
[sblaster]
sbtype = sb16
sb_filter = auto

[mixer]
crossfeed = on
reverb = large
chorus = normal
```

## KGB

```ini
[sblaster]
sbtype = sb16
sb_filter = auto

[mixer]
reverb = small
chorus = normal

[autoexec]
mixer master 150 /noshow
```

## WarCraft — Orcs and Humans

```ini
[sblaster]
sbtype = sb16
sb_filter = auto

[mixer]
reverb = huge
chorus = normal

[autoexec]
mixer fm 85 x50 /noshow
```

[[Top]]

---
# Tandy

## 688 Attack Sub 

```ini
[dosbox]
machine = tandy

[mixer]
reverb = medium
chorus = normal
```

## Arkanoid

```ini
[dosbox]
machine = tandy

[mixer]
reverb = medium
chorus = normal

[autoexec]
mixer master 60 /noshow
```

## Budokan — The Martial Spirit

```ini
[dosbox]
machine = tandy

[mixer]
reverb = large
chorus = strong
```

## Defender of the Crown

```ini
[dosbox]
machine = tandy

[mixer]
reverb = tiny
chorus = normal

[autoexec]
mixer master 60 /noshow
```

## King's Quest I — Quest for the Crown

```ini
[dosbox]
machine = tandy

[mixer]
reverb = tiny
chorus = normal

[autoexec]
mixer master 60 /noshow
```

## King's Quest II — Romancing the Throne

```ini
[dosbox]
machine = tandy

[mixer]
reverb = tiny
chorus = normal

[autoexec]
mixer master 60 /noshow
```

## Leisure Suit Larry 1 — Land of the Lounge Lizards

```ini
[dosbox]
machine = tandy

[mixer]
reverb = tiny
chorus = normal

[autoexec]
mixer master 60 /noshow
```

## Manhunter I — New York

```ini
[dosbox]
machine = tandy

[mixer]
reverb = tiny
chorus = normal

[autoexec]
mixer master 60 /noshow
```

## Maniac Mansion

```ini
[dosbox]
machine = tandy

[mixer]
reverb = tiny
chorus = normal

[autoexec]
mixer master 60 /noshow
```

## Maniac Mansion Enhanced

```ini
[dosbox]
machine = tandy

[mixer]
reverb = tiny
chorus = normal
```

## Police Quest 1 — In Pursuit of the Death Angel

```ini
[dosbox]
machine = tandy

[mixer]
reverb = tiny
chorus = normal

[autoexec]
mixer master 60 /noshow
```

## Skate or Die!

```ini
[dosbox]
machine = tandy

[mixer]
reverb = tiny
chorus = normal
```

## Ski or Die!

```ini
[dosbox]
machine = tandy

[mixer]
reverb = tiny
chorus = normal
```

## Space Quest I — The Sarien Encounter

```ini
[dosbox]
machine = tandy

[mixer]
reverb = tiny
chorus = normal
```

## Space Quest II — Vohauls Revenge

```ini
[dosbox]
machine = tandy

[mixer]
reverb = tiny
chorus = normal

[autoexec]
mixer master 60 /noshow
```

## Zak McKracken and the Alien Mindbenders Enhanced

```ini
[dosbox]
machine = tandy

[mixer]
crossfeed = on
reverb = tiny
chorus = normal
```

[[Top]]

---
# Creative Music System (CMS)

## Budokan — The Martial Spirit

```ini
[sblaster]
cms = on

[mixer]
reverb = medium
chorus = strong
```

## Laura Bow 1 — The Colonel's Bequest

TODO

## Secret of Monkey Island, The (floppy version)

```ini
[mixer]
reverb = medium
chorus = normal
crossfeed = strong

[sblaster]
cms = on
```

## Times of Lore

TODO

## EcoQuest

TODO

[[Top]]

---
# SoundBlaster DAC 

## Pinball Dreams

```ini
[sblaster]
sbtype = sb16
sb_filter = auto

[mixer]
reverb = medium
chorus = normal

[autoexec]
mixer master 60 sb x34 r54 /noshow
```

[[Top]]

---
# Gravis Ultrasound

## Dark Sun — Shattered Lands

```ini
[gus]
gus = on

[mixer]
crossfeed = on
reverb = medium
chorus = normal

[autoexec]
mixer gus r54 /noshow
```

[[Top]]

---

[Top]: Audio-configuration-recommendations
