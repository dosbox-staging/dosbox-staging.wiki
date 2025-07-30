
# Video tests

This page lists games and applications for testing all video modes on all emulated graphics adapters. Unless otherwise noted, games are from eXoDOS v6.

A good selection of programs doing non-standard things to VGA hardware is also included. These exercise specific areas of the VGA code; testing them periodically can help avoid video emulation regressions.

To test things thoroughly, all three allow/force double scanning and pixel doubling permutations need to be tested. Moreover, CGA and EGA modes need to be tested both on `machine = vga` and the machine type they originally appeared on (`machine = cga` or `ega), so that's six tests per video mode in total.

Test cases for all three double scanning and pixel doubling permutations:

- `glshader = none` or `crt-auto` — allow pixel doubling, allow single scanning (**WARNING!** With `crt-auto` you must test on 1440p or higher resolution in fullscreen! At 1080p, single scanning is forced by the `vga-1080p-fake-double-scan` shader.)

- `glshader = crt-auto-arcade-sharp` — allow pixel doubling, force single scanning

- `glshader = sharp` or `crt-auto-arcade` — force no pixel doubling, force single scanning

## Table of contents

- [Minimum recommended set of tests](#minimum-recommended-set-of-tests)
- [Hercules](#hercules)
- [CGA](#cga)
- [PCjr](#pcjr)
- [Tandy](#tandy)
- [CGA/PCjr/Tandy composite](#cgapcjrtandy-composite)
- [EGA](#ega)
- [VGA](#vga)
  - [Custom modes (Mode X and variants)](#custom-modes-mode-x-and-variants)
  - [Text modes](#text-modes)
- [SVGA](#svga)
- [VESA](#vesa)
- [`crt-auto` tests](#crt-auto-tests)
  - [320x200 0Dh EGA mode with default colours](#320x200-0dh-ega-mode-with-default-colours)
  - [320x200 0Dh EGA mode with VGA colours](#320x200-0dh-ega-mode-with-vga-colours)
  - [640x200 0Eh EGA mode with VGA colours](#640x200-0eh-ega-mode-with-vga-colours)
  - [640x350 10h EGA mode with default colours](#640x350-10h-ega-mode-with-default-colours)
  - [640x350 0Eh EGA mode with VGA colours](#640x350-0eh-ega-mode-with-vga-colours)
  - [`crt-auto` tests using QPV](#crt-auto-tests-using-qpv)
  - [`crt-auto` tests using Deluxe Paint IIe](#crt-auto-tests-using-deluxe-paint-iie)
- [Confusing "enhanced" VGA versions](#confusing-enhanced-vga-versions)
- [References](#references)
- [Summary of DOS video modes](##summary-of-dos-video-modes)


## Minimum recommended set of tests

Whenever you change _anything_ related to VGA emulation or the BIOS video stuff, make sure to run _at least_ these tests. It's super easy to introduce regressions without realising because there are lots of subtle edge cases that only affect a handful of games!

- **Adventures in Serenia** (320x200 16-colour mode on PCjr)
- **Blockout** (Hercules, Tandy, CGA, EGA low-res modes; EGA 640x350; 40-column text modes)
- **Bruce Lee** (all CGA, PCjr and Tandy composite modes)
- **Deluxe Paint II Enhanced** (Hercules, CGA, EGA, VGA, Tandy, and SVGA modes)
- **Drakkhen** (320x200 16-colour EGA mode; `crt-auto` should pick an EGA shader)
- **Exobius** (320x200 256-colour VGA mode; does some weird trickery can result in the wrong VGA palette)
- **Gods** (320x200 16-colour EGA mode with VGA colours; `glshader = crt-auto` should pick a VGA shader)
- **Indenture** (640x200 custom double-scanned 16-colour 80x25 text mode on VGA)
- **Jumpman** (160x200 16-colour mode on PCjr)
- **King's Bounty** (Hercules, CGA with custom palette support, EGA, Tandy, 320x200 256-colour VGA mode)
- **Life and Death** (unofficial cyan-red-white CGA palette; 640x200 monochrome mode)
- **Maniac Mansion v1** (160x200 16-colour mode on Tandy)
- **Quake** (320x200 256-colour VGA, plus a good selection of custom VGA and VESA modes)
- **Scorched Earth** (a good selection of custom VGA modes)
- **Space Quest I** (Hercules, CGA, CGA composite, Tandy low-res modes; CGA composite auto-detection; 40-column text modes)
- **Spell it Plus!** (320x200 VGA; must use `machine = svga_paradise` otherwise the graphics is tinted pink)
- **Total Eclipse** (Hercules, CGA with custom palettes, EGA & Tandy low-res modes)

Refer to the [VGA](#vga), [SVGA](#svga), and [VESA](#vesa) sections for further tests. Start from the top and perform as many as you can.

---

## Hercules

- Blockout
- King's Bounty (start with `KB.EXE H`)
- SimCity
- Space Quest I
- Starblade
- Total Eclipse


## CGA

### 320x200 16-colour 40-column text mode (mode 01h, M_TANDY_TEXT)

- Blockout (menu screen)
- Space Quest I ("Welcome Aboard" start screen and inventory screen)


### 320x200 4-colour (mode 04h, CGA – M_TANDY4, EGA/VGA – M_CGA4)

- Ancient Art of War, The
- Below the Root
- Blockout (title screen, in-game)
- Bruce Lee (RGB mode)
- King's Bounty (start with `KB.EXE C`, press `C` then `6` repeatedly in-game to cycle between different CGA palettes)
- Life and Death (in-game, uses the custom cyan-red-white palette)
- Total Eclipse (the game uses different palettes in different rooms)
- Wizardry I: Proving Grounds of the Mad Overlord  (uses the custom cyan-red-white palette with `machine = cga`)


### 640x200 monochrome (mode 06h, CGA – M_TANDY2, EGA/VGA – M_CGA2)

- Life and Death (title screen, doctor's profiles in the staff room)


## PCjr

### 320x200 16-colour 40-column text mode (mode 01h, M_TANDY_TEXT)

- Blockout (menu screen)


### 160x200 16-colour graphics mode (mode 08h, M_TANDY16)

- Jumpman


### 320x200 16-colour (mode 09h, M_TANDY16)

- Adventures in Serenia (PCjr, 1984 version)


## Tandy

### 320x200 16-colour 40-column text mode (mode 01h, M_TANDY_TEXT)

- Blockout (menu screen)
- Space Quest I ("Welcome Aboard" start screen, inventory screen)

### 320x200 4-colour graphics mode (mode 04h, M_TANDY4)

- Life and Death (in-game, uses the "unofficial" tweaked cyan-red-white palette)

### 640x200 monochrome (mode 06h, M_TANDY2)

- Life and Death (title screen, doctor's profiles in the staff room)

### 160x200 16-colour graphics mode (mode 08h, M_TANDY16)

- Maniac Mansion (v1, download from [here](https://archive.org/details/20220917_20220917_0541))
- Starflight (RGB mode)
- Zak McKracken and the Alien Mindbenders (v1.1, download from [here](https://archive.org/details/20220917_20220917_0541))

### 320x200 16-colour graphics mode (mode 09h, M_TANDY16)

- Blockout (title screen, in-game)
- King's Bounty
- Space Quest I (intro, in-game)


## CGA/PCjr/Tandy composite

Testing the various composite modes can be confusing, so here are a few games that exercise all existing composite modes (tested with the eXoDOS versions).

Composite emulation is only available for the `cga`, `pcjr`, and `tandy` machine types (e.g., `machine = pcjr`).

> [!NOTE]
> With `composite = on`, composite emulation will be auto-enabled for graphics modes only. To enable it in text modes too, use the _CGA Comp_ hotkey action to manually enable composite mode (**F12** by default).

### 320x200 4-colour (mode 04h, M_CGA4_COMPOSITE)

- Ancient Art of War, The (CGA, Tandy)
- Below the Root (CGA, Tandy)
- Bruce Lee (Tandy, `BRUCELEE.EXE`, composite or RGB mode, title screen)
- California Games (CGA, "CGA 4-color mode", "CGA MORE-color mode")
- Maniac Mansion Enhanced (CGA)

### 320x200 4-colour (mode 04h, M_CGA16)

- Adventures in Serenia (PCjr, 1982 version)
- Ancient Art of War, The (PCjr)
- Below the Root (PCjr)
- Bruce Lee (PCjr, `BRUCEJR.EXE`, title screen)
- California Games (PCjr, "CGA 4-color mode", "CGA MORE-color mode")
- Maniac Mansion Enhanced (PCjr)
- Zak McKracken Enhanced (PCjr)

### 640x200 monochrome (mode 06h, M_CGA2_COMPOSITE)

- Bruce Lee (Tandy, `BRUCELEE.EXE`, composite mode, in-game)
- California Games (CGA, "CGA 16-color mode")
- Space Quest I (CGA, composite mode is auto-enabled with `composite = auto`)

### 640x200 4-colour (mode 0Eh, M_CGA4_COMPOSITE)

- Bruce Lee (Tandy, `BRUCELEE.EXE`, RGB mode, title screen)
- Maniac Mansion Enhanced (Tandy)
- Zak McKracken Enhanced (Tandy)


## EGA

### 320x350 16-colour 40-column text mode (mode 01h, M_TEXT)

- Blockout (menu screen)
- Space Quest I ("Welcome Aboard" start screen, inventory screen)

### 320x200 16-colour graphics (mode 0Dh, M_EGA)

- Blockout
- Catacomb 3D
- King's Bounty

### 640x350 16-colour graphics (mode 10h, M_EGA)

- Blockout (title screen, in-game)

### Custom modes

- Gauntlet (256x200)

---

## VGA

### 320x200 256-colour graphics (mode 13h, M_VGA)

- King's Bounty


### Deluxe Paint II Enhanced

Test all video modes. Use `machine = cga`, `ega`, `tandy`, etc.

Hercules works too, but the program will display a warning that can be ignored & bypassed.


### Quake timedemo

Use `vesa_modes = all` and change the video mode in the options menu. This is a quick way to test a good selection of unusual 256-colour VESA modes and some custom tweaked modes.

Examples of custom tweaked VGA modes: 320x350, 360x240, 360x400.
Examples of VESA modes: 320x400, 320x480, 400x300, 640x400, 512x384, 848x480.

The logs will tell you which is which.


### Second Reality by Future Crew

Watch the whole demo without using pause or fast-forward (this is important; fast-forwarding can "fix" some bugs in some circumstances) and make sure everything looks correct (no corrupted graphics, no doubling, etc).

The palette flash bug in the intro when the spaceship appears is "normal" and happens on real hardware too.


### Catacomb 3D

Press enter a few times to start the game and make sure both the 3D viewport and the bottom HUD are visible and not stretched.

Test both with `machine = vga` and `machine = ega`. With' vga', there should be zero flickering, but with `ega`, the horizontal line between the 3D area and the bottom HUD flickers in all DOSBox variants.


### The Legend of Kyrandia: Book One

Watch the intro and wait until the screen scrolls down vertically from the sky. There should be no flickering visual glitches.


### Wing Commander 3

Watch the intro and make sure nothing appears stretched vertically.


### Pinball Fantasies, Pinball Illusions

Both games go through a variety of super bizarre custom VGA modes during the intro. Make sure they appear "correct".


### Ravenloft - Stone Prophet, Ravenloft - Strahd's Possession

320x400 tweaked mode


### Exobius

320x200 256-colour custom VGA mode. The game uses some weird trickery which can result in the wrong VGA palette.


### Spong

320x200 256-colour custom VGA mode. The game uses some weird trickery which can result in the wrong VGA palette.


### Spell it Plus!

Must use `machine = svga_paradise` to revert to the legacy "non-vgaonly" palette behaviour. The background of the "Please enter your name" dialog should be white (correct). With any other VGA machine type, it will appear pink (incorrect).


### Incredible Machines 1, The

640x441 with 1:1 PAR
640x448 with 1:1 PAR


### Incredible Machines 2, The

640x441 with 1:1 PAR


### Mario and Luigi

320x191 with 1:1.2 PAR

### Custom modes (Mode X and variants)

- Bananoid (360x240)
- Blood & Magic (320x400)
- Cyril Cyberpunk (288x223)
- Earthworm Jim (320x224, 320x240)
- Flashback (256x240)
- Incredible Machine 1, The (640x471)
- Incredible Machine 2, The (640x441)
- Jazz Jackrabbit Holiday Hare (320x199)
- Jump 'n' Bump (400x256)
- Jurassic Park (320x184)
- Lost Vikings, The (320x240)
- Mario and Luigi (320x191)
- Moraff's Monster Memory (360x480)
- Pinball Fantasies (320x350, 320x480, 640x240)
- Pinball Illusions (304x448, 320x290, 320x400, 336x350)
- Prehistorik 2 (312x200)
- Quake (320x350, 360x200, 360x240, 360x350, 360x400, 360x480)
- Ravenloft - Stone Prophet (320x400)
- Ravenloft - Strahd's Posession (320x400)
- Scorched Earth (320x240, 320x400, 320x480, 360x480)
- System Shock (320x400)
- Threat (320x400)


### Text modes

Test with `vga_8dot_font` enabled as well.

#### 360x400 16-colour 40x25 text mode (mode 01h, M_TEXT)

- Blockout (menu screen)
- Caves of Thor (1990)
- Chase (1990)
- Dr. Mario (1992) (uses custom font)
- Quiltrex (1992)
- Space Quest I ("Welcome Aboard" start screen, inventory screen)


#### 640x200 custom double-scanned 16-colour 80x25 text mode (M_TEXT)

- Indenture (uses 8x8 CGA font)


#### 720x400 16-colour 80x25 text mode (mode 03h, M_TEXT)

- Dungeons of Drakklor (uses custom font)
- Gravedigger (2002) (uses custom font)
- International Soccer Management Game, The (1994) (uses custom font)
- Majik (1990) (uses 8x8 CGA font)
- Voyage to the Planet Earth (uses custom font)
- Wizard's Lair (uses custom font)


#### 640x350 16-colour 80x25 text mode (tweaked mode 03h, M_TEXT)

- Labyrinth of Zeux (uses 8x14 EGA font)
- MegaZeux (uses 8x14 EGA font)


#### 640x400 16-colour custom 80x25 text mode (M_TEXT)

- Excelsior — Phase One: Lysandia (uses custom font)


## SVGA

### Deluxe Paint II Enhanced

This is an easy way to test some of the `svga_paradise` and `svga_et3000` and `svga_et4000` modes too. Press Space at the startup screen to select the SVGA driver.

## VESA

### Text modes

VESA text modes can be easily tested in **DOS Navigator v1.51**.

1. Open **Options / Configuration / System Setup**.
2. Enter the decimal VESA mode number in the **Video Mode 1** or **2** field.
3. Press **Alt+F10** to toggle **Video Mode 1** or **Ctrl+F10** to toggle **Video Mode 2**. 

These modes are _not_ supposed to fill a 4:3 CRT like most non-VESA text modes. The 132-column text modes should appear pillarboxed to various degrees (in other words, they are widescreen-ish).

- 132x43 text mode (mode 10Ah, M_TEXT) — Use the decimal value 266
- 132x50 text mode (mode 10Bh, M_TEXT) — Use the decimal value 267
- 132x60 text mode (mode 10Ch, M_TEXT) — Use the decimal value 268


### Quake timedemo

Use `vesa_modes = all` and change the video mode in the options menu. This is a quick way to test a good selection of unusual 256-colour VESA modes and some custom tweaked modes.

Examples of  custom tweaked VGA modes: 320x350, 360x240, 360x400.
Examples of VESA modes: 320x400, 320x480, 400x300, 640x400, 512x384, 848x480.

The logs will tell you which is which.


### QPV

Use `vesa_modes = all` and test all 15/16-bit high colour and 24/32-bit true colour VESA modes in QPV with at least `svga_s3`.

TODO custom configs

---

## `crt-auto` tests

In the automatic "video mode-specific" CRT emulation mode (`glshader = crt-auto`), we want "true EGA" games on emulated VGA adapters to use the single scanline EGA shader. "True EGA" games set up an EGA mode and don't change the palette to use 18-bit VGA colours. These games look identical on VGA and EGA, except for the VGA double scanning.

Some games (most notably Amiga and Atari ST ports) "repurpose" the 16-colour EGA modes on VGA: they set up an EGA mode first, then change the default CGA/EGA palette to a custom set of sixteen 18-bit RGB colours (many Amiga and Atari ST games used a 16-colour palette out of 4096 (Amiga) or 512 (Atari ST) colours). As these games can only run on VGA adapters, we double scan them in `crt-auto` mode (although it can be argued that this case calls for single scanning to mimic the single-scanned home computer monitor look. But we're emulating PC compatibles here and how people experienced these games on PC hardware, so double scanning it is).

> [!NOTE]
> `crt-auto-machine` should always double scan when using an emulated VGA adapter—the auto-switching to a single-scanline shader for "true EGA" modes should only happen on `crt-auto`.

### 320x200 0Dh EGA mode with default colours

These games use the default 16-colour CGA palette, so single-scanned EGA shaders should be selected for them on an emulated VGA adapter with `glshader = crt-auto`.

- 2400 A.D.
- Arachnophobia
- Bard's Tale 1, The - Tales Of The Unknown
- Bard's Tale 2, The - The Destiny Knight
- Bard's Tale 3, The - Thief Of Fate
- Bard's Tale I
- California Games
- Castle Master
- Catacomb 3D
- Champions of Krynn
- Chip's Challenge
- Commander Keen - Keen Dreams
- Commander Keen 1 - Marooned on Mars
- Commander Keen 2 - The Earth Explodes
- Commander Keen 3 - Keen Must Die!
- Commander Keen 4 - Secret of the Oracle
- Cosmo's Cosmic Adventure - Forbidden Planet
- Death Knights of Krynn
- Defender of the Crown
- Dragon Wars
- Drakkhen
- Duke Nukem - Episode 1 - Shrapnel City
- Eye of the Beholder I
- Fountain of Dreams
- It Came From The Desert
- King's Bounty
- Leisure Suit Larry 2
- Out of This World (EGA mode)
- Pool of Radiance
- Quest for Glory I
- Quest for Glory II
- Rings of Medusa
- Space Quest 3
- Street Rod
- Total Eclipse
- Ultima IV - Quest of the Avatar
- Ultima V - Warriors of Destiny
- Wasteland
- Wizardry VI - Bane of the Cosmic Forge
- Zak McKracken and the Alien Mindbenders (Enhanced)


#### Dragon Wars

<img src="https://github.com/dosbox-staging/dosbox-staging/assets/698770/50f07f03-fedd-4ced-b589-7ce576d73b5c" width="80%">

#### Champions of Krynn

<img src="https://github.com/dosbox-staging/dosbox-staging/assets/698770/782b6367-b433-4bc6-abcc-f94047a802be" width="80%">


### 320x200 0Dh EGA mode with VGA colours

These games use custom 18-bit VGA colours. They require a VGA card (most won't even start up with `machine = ega`), therefore they must appear double-scanned with `glshader = crt-auto`.

- Blues Brothers
- Cadaver
- Cadaver - The Payoff
- Duke Nukem II
- Gods
- Heimdall
- Immortal, The
- Magic Pockets
- Metal Mutant
- Out of this World (Another World)
- Prehistorik 2
- Rastan
- Might and Magic II (on VGA, it redefines the skin tone colour, but only in the in-game images; people have purple skin in the title and character generation screens)
- Rick Dangerous 2
- Speedball 2
- Starblade
- Xenon 2 - Megablast
- Zool


#### Cadaver 

<img src="https://github.com/dosbox-staging/dosbox-staging/assets/698770/76394dd5-e22c-47ad-8610-415f4ea01f87" width="80%">

#### Gods

<img src="https://github.com/dosbox-staging/dosbox-staging/assets/698770/56047237-1f6a-4201-86c2-839016ed4539" width="80%">


### 640x200 0Eh EGA mode with VGA colours

These games use custom 18-bit VGA colours. They require a VGA card, therefore they must appear
double-scanned with `glshader = crt-auto`.

- Rusty

#### Double-scanned, correct (VGA shader)

<img src="https://github.com/dosbox-staging/dosbox-staging/assets/698770/27766424-4377-4b17-a816-9a26841bbd08" width="80%">

#### Single-scanned, incorrect (EGA shader)

<img src="https://github.com/dosbox-staging/dosbox-staging/assets/698770/cfc13dc1-e366-41bb-9785-7fed0eef3956" width="80%">


### 640x350 10h EGA mode with default colours

These games pick 16 colours from the standard 64-colour EGA palette, hence EGA shaders will be picked (single-scanned, but it makes no difference as 350-line modes are always single-scanned on VGA anyway).

- Chuck Yeager's Advanced Flight Trainer 2.0
- Corruption
- EGA Trek
- Fish!
- Gateway
- Jet
- Jinxter
- Pawn, The
- Sierra's 3-D Helicopter Simulator
- SimAnt
- SimCity
- SimFarm
- Spellcasting 101
- Spellcasting 201
- Sub Battle Simulator The Masters Collection
- Timequest
- UFO


#### Spellcasting 201

<img src="https://github.com/dosbox-staging/dosbox-staging/assets/698770/f2398885-2b57-4f5c-ba11-67f239ba4701" width="80%">

#### SimCity

<img src="https://github.com/dosbox-staging/dosbox-staging/assets/698770/fd5c684a-6fb7-40ed-b5f8-d9cfbd244edb" width="80%">


### 640x350 0Eh EGA mode with VGA colours

These games set up 16 custom 18-bit VGA colours so they must pick the VGA shader.

- Darkseed
- Daughter of Serpents (character creation screen only)


#### Darkseed

<img src="https://github.com/dosbox-staging/dosbox-staging/assets/698770/a5b651e9-d0a6-433f-8fab-902b9e6be63a" width="80%">


### `crt-auto` tests using QPV

Use the following specially prepared test pics in QPV: [test-pics.zip](https://github.com/dosbox-staging/dosbox-staging/files/14071021/test-pics.zip)

[Grafx2](http://grafx2.chez.com/) is great for manipulating of paletted/bitplane-based graphics files.

Make sure QPV is configured for EGA modes. You should have something like this in `QPV.CFG`:

```
# 16-colour EGA/VGA modes
 320  200   16     40 $0d 0
 640  200   16     80 $0e 0
 640  350   16     80 $10 0
 640  480   16     80 $12 0
```

Turn off auto resolution (`#` key) and select the 320x200 16-colour mode (with the `+` and `-` keys).

Details about the test images:

#### MONKEY1.IFF

320x200, 16-colour, EGA palette in canonical EGA colour order.
<img width="436" alt="image" src="https://github.com/dosbox-staging/dosbox-staging/assets/698770/1fe6b753-f582-40fd-8fda-53705989e116">

<img width="941" alt="image" src="https://github.com/dosbox-staging/dosbox-staging/assets/698770/c168ce72-df71-4bdc-b88f-0444463f10c1">


#### MONKEY2.IFF

320x200, 16-colour, EGA palette, but with bright cyan missing.
<img width="438" alt="image" src="https://github.com/dosbox-staging/dosbox-staging/assets/698770/00a82f0d-dc0b-4243-80a5-2e64683a12d8">

<img width="947" alt="image" src="https://github.com/dosbox-staging/dosbox-staging/assets/698770/8d53cb84-599e-4e07-bad3-d5f94c744db3">

#### SQ3.IFF

320x200, 16-colour, EGA palette, but with brown missing and a completely different colour ordering.
<img width="438" alt="image" src="https://github.com/dosbox-staging/dosbox-staging/assets/698770/fb3085ea-be49-4640-9385-622c0fe3eeb6">

<img width="947" alt="image" src="https://github.com/dosbox-staging/dosbox-staging/assets/698770/6d996bd2-c002-4bdb-8566-625708fdd457">

#### MAGICWLD.IFF

320x200, 16-colour, non-EGA palette. 
<img width="438" alt="image" src="https://github.com/dosbox-staging/dosbox-staging/assets/698770/b458e2d0-4882-4a15-b171-638afde6f8a8">

<img width="819" alt="image" src="https://github.com/dosbox-staging/dosbox-staging/assets/698770/17e85f97-9c4a-491e-89c3-68d118560976">

#### SCOOPEX.IFF

320x200, 16-colour, non-EGA palette. 
<img width="436" alt="image" src="https://github.com/dosbox-staging/dosbox-staging/assets/698770/0b0a456c-c755-42b5-a04b-fff01c3228ef">

<img width="776" alt="image" src="https://github.com/dosbox-staging/dosbox-staging/assets/698770/006c7b14-dd23-4b70-b03f-7d99884b8ad7">


#### Test 1

Perform the following in QPV with `glshader = crt-auto`:

- Press enter on `MONKEY1.IFF` — EGA shader should be picked.
- Press Esc to return to the 640x480 interface screen.
- Press enter on `MONKEY2.IFF` — EGA shader should be picked.
- Press Esc.
- Press enter on `SQ3.IFF` — EGA shader should be picked.
- Press Esc.
- Press enter on `MAGICWLD.IFF` — VGA shader should be picked.
- Press Esc.
- Press enter on `SCOOPEX.IFF` — VGA shader should be picked.

#### Test 2

Perform the following in QPV with `glshader = crt-auto`:

- Press enter on `MONKEY1.IFF` — EGA shader should be picked
- Press enter to advance to `MONKEY2.IFF` — This involves no screen mode change, but as the image still contains EGA colours only, the EGA shader remains active.
- Press enter to advance to `SCOOPEX.IFF` — This contains VGA colours, so the VGA shader should be selected.
- Press enter to advance to `SQ3.IFF` — This has EGA colours, but no screen mode change is involved, so should be stuck with the VGA shader.
- Press Esc and then Enter to display `SQ3.IFF` but trigger a screen mode change — EGA shader should be picked.

#### Test 3

Repeat the above tests with different `glshader` and `machine` settings:

- `glshader = none` & `sharp` — Should work as expected.
- `glshader = crt-auto-arcade` & `crt-auto-arcade-sharp` — The single-scanned arcade shaders should always be picked.
- `glshader = crt-auto-machine` & `machine = vga` — Always the VGA shader should be picked.


### `crt-auto` tests using Deluxe Paint IIe

- Use `glshader = crt-auto`.
- Start Deluxe Paint in EGA 640x350 16 colors mode (option "e").
- An EGA shader should be picked.
- Open the palette editor with the **P** key, then start dragging the RGB sliders around.
- Deluxe Paint snaps the colours to the 64-colour EGA palette, so no shader switching should take place.
- Repeat the test in the VGA 640x350 16-colour mode (option "j"). This mode allows you to set VGA colours for this EGA screen mode.
- The EGA shader should be picked initially, but once you start dragging the RGB sliders, the shader should auto-switch to VGA.
- Repeat the steps in the 320x200 16-colour mode on EGA and VGA.

---

## Confusing "enhanced" VGA versions

Some games have the "EGA look" but still trigger double scanning on VGA adapters because of some slightly tweaked colours.

### Might and Magic 2 - Gates to Another World

On VGA adapters, you can run the game in VGA mode with `loadfix mm2 M` to get EGA graphics with a minimally enhanced palette but in the 320x200 256-colour 13h VGA mode, or with `loadfix mm2 E` to run it in pure EGA mode.

#### Character creation

No difference between the two modes in terms of colours; skin tones are always purple.

**EGA mode**

<img src="https://github.com/dosbox-staging/dosbox-staging/assets/698770/9c44c236-0a55-43df-86dd-ddd873a0caf2" width="80%">

**VGA mode**

<img src="https://github.com/dosbox-staging/dosbox-staging/assets/698770/d4d34072-a70c-46b5-a2f5-2c0b796914cb" width="80%">

#### In-game

The purple colour used for skin tones in the EGA version has a proper skin tone colour in VGA mode. This is the only difference.

**EGA mode**

<img src="https://github.com/dosbox-staging/dosbox-staging/assets/698770/84c1193a-c242-4868-b5c7-c5b169c4dd68" width="80%">

**VGA mode**

<img src="https://github.com/dosbox-staging/dosbox-staging/assets/698770/4fc9dd47-7354-4064-816d-64a46baec290" width="80%">


### Windwalker

#### EGA

This is how the game looks with `machine = ega`:

<img src="https://github.com/dosbox-staging/dosbox-staging/assets/698770/c25f6f7d-084e-46fe-adb2-065afa80b441" width="80%">

#### VGA

On VGA adapters, the intro screens are a bit different because they use a 256-colour palette, but the actual game uses the same EGA graphics.

- Running the game with `WIND.EXE` or `WIND.EXE EGA` results in identical looking results, but the former uses mode 13h (VGA), and the latter 0dh (EGA).
- The pink is replaced with brown in VGA mode; that's the only difference.

<img src="https://github.com/dosbox-staging/dosbox-staging/assets/698770/c823f059-5577-4c03-b216-29d2bcd651be" width="80%">


### It Came From the Desert

Run `DESERT /I` to reconfigure the game.

#### Title screen

This might look like the standard EGA palette, but it's actually not.

**VGA**

<img src="https://github.com/dosbox-staging/dosbox-staging/assets/698770/78b8216e-9b49-4031-9c1d-93c34842b120" width="80%">
</p>

**EGA**

<img src="https://github.com/dosbox-staging/dosbox-staging/assets/698770/5f91b5e7-1524-47d7-9010-c1c8bcee131a" width="80%">


#### In-game

The blue is a bit darker in VGA mode, therefore it's technically not the standard 16-colour CGA palette anymore.

**VGA**

<img src="https://github.com/dosbox-staging/dosbox-staging/assets/698770/40827bb9-ed76-4c00-84ef-b84f9d6f092d" width="80%">

**EGA**

<img src="https://github.com/dosbox-staging/dosbox-staging/assets/698770/31d88b8a-50ad-459f-afe2-00f98d125984" width="80%">



## References

- BIOS Video Modes
  -  https://minuszerodegrees.net/video/bios_video_modes.htm

- Huge table of all BIOS video modes known to mankind 😎
  -  https://www.minuszerodegrees.net/video/bios_video_modes.txt

## Summary of DOS video modes

This table lists all BIOS video modes supported by DOSBox Staging and a good selection of custom modes, along with the upscale target dimensions used by the `upscaled` image capture mode (_scaled width_ and _scaled height_ columns).

- PDF — [dos-video-modes.pdf](https://github.com/dosbox-staging/dosbox-staging/files/12567389/dos-video-modes.pdf)
- OpenOffice document (ODS) – [dos-video-modes.ods](https://github.com/dosbox-staging/dosbox-staging/files/12567388/dos-video-modes.ods)

![dos-video-modes](https://github.com/dosbox-staging/dosbox-staging/assets/698770/8a8a79f5-7b36-462f-91aa-64c489a82560)

