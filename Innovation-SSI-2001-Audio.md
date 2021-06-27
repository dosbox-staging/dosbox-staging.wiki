**Table of Contents**
- [Background](#background)
  - [Reproductions](#reproductions)
- [Implementation](#implementation)
  - [Configuration Setting](#configuration-setting)
- [Games](#games)
- [References](#references)

# Background

The SSI-2001 audio card was released in 1989 by the Innovation Computer Corporation. It brought Commodore's programmable sound generator chip, the Sound Interface Device (SID), to the PC. 

![](http://www.vgmpf.com/Wiki/images/5/5b/SSI_2001.jpg)

By this time, the SID chip had already helped initiate the demo scene and had made the Commodore 64 the best-selling home computer in history.

The SID was devised by engineer Robert "Bob" Yannes who was inspired by previous work in the synthesizer industry, but was not impressed by the current state of computer sound chips.  _"I thought the sound chips on the market, including those in the Atari computers, were primitive and obviously had been designed by people who knew nothing about music."_ — Robert Yannes, On the Edge: The Spectacular Rise and Fall of Commodore [[Ref]](https://en.wikipedia.org/wiki/MOS_Technology_6581)

Unfortunately the SSI-2001 never caught on and was only supported by a handful of games. The lack of support led to a lack of production, and many of the cards that did get produced were later cannibalized for their SID chips, meaning that only a couple of working cards are known to exist today. [[Ref]](http://www.vgmpf.com/Wiki/index.php/SSI_2001)

## Reproductions

Today, several SSI-2001 cards have been reproduced, such as this circa-2019 reproduction card [by Fagear](https://www.vogons.org/viewtopic.php?p=759708#p759708) shared on the Vogons.org forums:

![](https://user-images.githubusercontent.com/1557255/115138611-1180a180-9fe2-11eb-94dd-2d837f15fb5f.jpg)

# Implementation

Emulation of the SID chip exists under the [reSID](http://sidplay2.sourceforge.net/) and [derived projects](https://sourceforge.net/projects/sidplay-residfp/). Support for Innovation's SSI-2001 card in DOSBox was [authored by Vasyl](https://www.vogons.org/viewtopic.php?p=93689#p93689) in 2006, and the patch has been carried forward into several forks including DOSBox Daum and DOSBox-X.

## Configuration Setting

Reproduction cards are the most likely (if not only) way to experience the SSI-2001 today on a hardware platform. To produce a similar experience, Staging provides similar settings that these cards offer, namely: selecting the model of SID chip to use, its clock rate, and filtering strength.

You can enable and configuring support in Staging using the following conf section:

``` ini
[innovation]
#   sidmodel: Model of chip to emulate in the Innovation SSI-2001 card:
#              - auto:  Selects the 6581 chip.
#              - 6581:  The original chip, known for its bassy and rich character.
#              - 8580:  A later revision that more closely matched the SID specification.
#                       It fixed the 6581's DC bias and is less prone to distortion.
#                       The 8580 is an option on reproduction cards, like the DuoSID.
#              - none:  Disables the card.
#             Possible values: auto, 6581, 8580, none.
#   sidclock: The SID chip's clock frequency, which is jumperable on reproduction cards.
#              - default: uses 0.895 MHz, per the original SSI-2001 card.
#              - c64ntsc: uses 1.023 MHz, per NTSC Commodore PCs and the DuoSID.
#              - c64pal:  uses 0.985 MHz, per PAL Commodore PCs and the DuoSID.
#              - hardsid: uses 1.000 MHz, available on the DuoSID.
#             Possible values: default, c64ntsc, c64pal, hardsid.
#    sidport: The IO port address of the Innovation SSI-2001.
#             Possible values: 240, 260, 280, 2a0, 2c0.
# 6581filter: The SID's analog filtering meant that each chip was physically unique.
#             Adjusts the 6581's filtering strength as a percent from 0 to 100.
# 8580filter: Adjusts the 8580's filtering strength as a percent from 0 to 100.

sidmodel   = auto
sidclock   = default
sidport    = 280
6581filter = 50
8580filter = 50

```

The above settings with produce the following in Ultima 6: [:speaker: click-to-play](https://user-images.githubusercontent.com/1557255/115122354-4eaa4c80-9f6c-11eb-9660-1feffb5183b7.mp4) 


# Games

Games that support the Innovation SSI-2001:
 - Airball
 - Bad Blood
 - Battle Chess II
 - BattleTech: The Crescent Hawks’ Revenge
 - F-19 Stealth Fighter
 - Falcon A.T.
 - Harpoon
 - Joe Montana Football
 - Lord of the Rings Volume 1
 - Red Storm Rising
 - Super Jeopardy
 - Ultima VI
 - Windwalker


# References
 - https://sudonull.com/post/29180-Innovation-SSI-2001-the-story-of-one-of-the-rarest-sound-cards-for-the-IBM-PC-and-its-replica-Audiom
 - https://retronn.de/imports/hwgal/hw_sound_card_innovation_ssi_2001_front.html
 - http://www.vgmpf.com/Wiki/index.php/SSI_2001
 - https://www.vogons.org/viewtopic.php?f=62&t=27045
