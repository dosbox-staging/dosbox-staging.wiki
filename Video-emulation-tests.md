# Video emulation tests

This page lists games and applications that can be used for testing the full range of supported video modes of all graphics adapters emulated by DOSBox. For easy reproducibility, the eXoDOS v5 versions were used unless otherwise noted.

In addition to covering all video modes, a selection of programs doing non-standard things to the video hardware are also listed; testing these periodically can help avoid obscure video emulation regressions.

- [Hercules](#hercules)
- [CGA](#cga)
- [PCjr](#pcjr)
- [Tandy](#tandy)
- [CGA/PCjr/Tandy composite](#cgapcjrtandy-composite)
- [EGA](#ega)
- [VGA](#vga)
- [SVGA](#svga)
- [VESA](#vesa)
- [References](#references)
- [Summary of DOS video modes](##summary-of-dos-video-modes)

## Minimum recommended set of programs for regression testing

- Adventures in Serenia (320x200 16-colour mode on PCjr)
- Blockout (Hercules, Tandy, CGA, EGA low-res modes; EGA 640x350; 40-column text modes)
- Bruce Lee (all CGA, PCjr and Tandy composite modes)
- Deluxe Paint II Enhanced (SVGA modes)
- Jumpman (160x200 16-colour mode on PCjr)
- King's Bounty (Hercules; CGA, EGA, Tandy, VGA low-res modes; custom CGA palettes)
- Maniac Mansion v1 (160x200 16-colour mode on Tandy)
- Life and Death (unofficial cyan-red-white CGA palette; 640x200 monochrome mode)
- Quake (320x200 256-colour VGA; a good selection of custom VGA and VESA modes)
- Scorched Earth (a good selection of custom VGA modes)
- Space Quest I (Hercules, CGA, CGA composite, Tandy low-res modes; CGA composite auto-detection; 40-column text modes)
- Total Eclipse (Hercules, CGA, EGA Tandy low-res modes; custom CGA palettes)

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

Testing the various composite modes can be a confusing affair, so here are a few games to exercise all existing composite modes (tested with the eXoDOS versions).

Composite emulation is only available for the `cga`, `pcjr`, and `tandy` machine types (e.g., `machine = pcjr`).

Note that with `composite = on`, composite emulation will be auto-enabled for graphics modes only. To enable it in text modes too, use the _CGA Comp_ hotkey action to manually enable composite mode (**F12** by default).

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


## VGA

### 360x400 16-colour 40-colum text mode (mode 01h, M_TEXT)

- Blockout (menu screen)
- Space Quest I ("Welcome Aboard" start screen, inventory screen)

### 320x200 256-colour graphics (mode 13h, M_VGA)

- King's Bounty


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


## SVGA

- Deluxe Paint IIe (select an SVGA driver in the startup menu, then cycle through all supported SVGA modes)


## VESA

### Text modes

TODO

### Graphics modes

TODO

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

