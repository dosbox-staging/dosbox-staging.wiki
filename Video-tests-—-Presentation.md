# Video tests — Presentation

These games and demos are ideal for frame presentation testing as they use a variety of standard and custom VGA modes. Many use custom refresh rates that deviate from the 320x200 @ 70 Hz VGA standard.

## Table of contents

TODO

## Minimum recommended set of tests

- **Pinball Dreams** — Smooth 2D scrolling @ 70 Hz
- **Star Wars — Dark Forces** — Smooth 3D frame pacing @ 70 Hz
- **Show by Majic 12** — Non-standard VGA refresh rates

## Test cases

TODO

---

## 2D games


### Eric the Unready

Recommended config: 25k cycles, MT-32 + SB Pro


### Pinball Dreams

Recommended config: 10k cycles, SB Pro, SB 16, maximum sound quality


### Prehistorik 2

Recommended config: 10k cycles, GUS


### Superfrog

Recommended config: 10k cycles, SB Pro sound

---

## 3D games

### Azrael's Tear

Recommended config: 100k cycles, Sound Canvas + SB 16

### Lands of Lore 2

Recommended config: 100k cycles, Sound Canvas + SB 16

Voodoo, 640x480

### Star Wars - Dark Forces

Recommended config: 60k cycles, Sound Canvas + SB 16

### Tomb Raider**

Recommended config: 200 cycles, SB 16

640x480

---

## Demos

### moralhardcandy by blasphemy

Download link: https://www.pouet.net/prod.php?which=11

Recommended config: 400k cycles, GUS

Good performance-intensive 3D demo that uses a 640x480 @ 70 Hz VESA mode. 

```ini
[dosbox]
memsize = 64

[cpu]
cpu_cycles_protected = 400000
cpu_throttle = on

[gus]
gus = on

[autoexec]
c:
candyd
```

### te-2rb by The Planet Of Leather Moomins

Download link: https://www.pouet.net/prod.php?which=117

Recommended config: 400k cycles, GUS

Good performance-intensive 3D demo that uses a 640x480 @ 70 Hz VESA mode. 

```ini
[cpu]
cpu_cycles_protected = 400000
cpu_throttle = on

[gus]
gus = on

[autoexec]
c:
demo
```

### Show by Majic 12

Recommended config: 10k cycles, GUS

The demos does a lot of smooth 2D scrolling and uses some custom video modes:

- 320x240 @ 63.317 Hz
- 320x236 @ 63.317 Hz 
- 320x240 @ 59.713 Hz
