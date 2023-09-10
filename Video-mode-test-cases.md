# Video mode test cases

This page lists games and applications that can be used for testing the full range of supported video modes of all graphics adapters emulated by DOSBox.

In addition to covering all video modes, a selection of programs doing non-standard things to the video hardware are also listed as testing these periodically can help avoid obscure video emulation regressions.

## Hercules

TODO

## CGA

TODO

## PCjr

TODO

## Tandy

### 320x200 16-colour text mode (mode 01h, M_TANDY_TEXT)

- Space Quest I (Tandy, "Welcome Aboard" start screen and inventory screen)

### 320x200 16-colour graphics mode (mode 09h, M_TANDY16)

- Space Quest I (Tandy, intro & in-game)


## CGA/PCjr/Tandy composite

Testing the various composite modes can be a confusing affair, so here are a few games to exercise all existing composite modes (tested with the eXoDOS versions).
 
Composite emulation is only available for the `cga`, `pcjr`, and `tandy` machine types (e.g., `machine = pcjr`).

Note that with `composite = on`, composite emulation will be auto-enabled for graphics modes only. To enable it in text modes too, use the _CGA Comp_ shortcut to manually enable composite mode (**F12** by default).

### 320x200 4-colour (M_CGA16)

  - Adventures in Serenia (PCjr, 1982 version)
  - Ancient Art of War, The (PCjr)
  - Below the Root (PCjr)
  - Bruce Lee / title Screen (PCjr, `BRUCEJR.EXE`)
  - California Games (PCjr, "CGA 4-color mode", "CGA MORE-color mode")
  - Maniac Mansion Enhanced (PCjr)
  - Zak McKracken Enhanced (PCjr)

### 320x200 4-colour (M_CGA4_COMPOSITE)

  - Ancient Art of War, The (CGA, Tandy)
  - Below the Root (Tandy)
  - Bruce Lee / title screen (Tandy, `BRUCELEE.EXE`, composite or RGB mode)
  - California Games (CGA, "CGA 4-color mode", "CGA MORE-color mode")
  - Maniac Mansion Enhanced (CGA)

### 640x200 monochrome (M_CGA2_COMPOSITE)

  - Bruce Lee / in-game (Tandy, `BRUCELEE.EXE`, composite mode)
  - California Games (CGA, "CGA 16-color mode")
  - Space Quest I (CGA, composite mode is auto-enabled with `composite = auto`)

### 640x200 4-colour (M_CGA4_COMPOSITE)

  - Bruce Lee / title screen (Tandy, `BRUCELEE.EXE`, RGB mode)
  - Maniac Mansion Enhanced (Tandy)
  - Zak McKracken Enhanced (Tandy)

## EGA

TODO

## VGA

TODO

## SVGA

TODO

## VESA

TODO