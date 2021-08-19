- [Introduction](#introduction)
- [Raspberry Pi](#raspberry-pi)

---
# Introduction


---
# Raspberry Pi
It's worth mentioning that prior to DOSBox Staging 0.78 it was required to set a fixed amount of cycles either globally (via `dosbox-staging.conf`) or per game/application. Starting with release 0.78 a major performance boost allows for proper use of cycles = auto. This setting is now recommended and should work in most scenario. In case your game speed remains slow/fast then you'll have to set a fixed amount of cycles instead. Check that [section](https://github.com/dosbox-staging/dosbox-staging/wiki/Config-file-examples) for some examples.

### Pi3B+
With DOSBox Staging on a **Pi3B+** without overclock (stock) it's possible to get up to **34000 cycles**. Meaning a solid equivalent of a 486DX2 or even Pentium 60 according to [that page](https://www.dosbox.com/wiki/Performance). Below a typical `cpu` setting working with majority of games. Feel free to look at the [DOSbox' documentation](https://www.dosbox.com/wiki/Configuration:CPU) for further details.

``` ini
[cpu]
cycles = max 95% limit 34000
```

Whenever a game is running **too fast or too slow** you'll have to rely on the `fixed` parameter of `cycles`. Good example with Wing Commander (1 and 2):
``` ini
[cpu]
cycles = fixed 4000
```

### Pi4
With DOSBox Staging prior to 0.78 on a **Pi4** without overclock (stock) it was possible to get up to **35000 cycles**. Roughly the same as Pi3 above. For most demanding games you can have relatively decent results by setting:
``` ini
[cpu]
cycles = 35000
```

---