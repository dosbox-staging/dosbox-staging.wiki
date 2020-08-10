- [Introduction](#introduction)
- [Raspberry Pi3B+](#pi3b)
- [Raspberry Pi4](#pi4)

---
# Introduction
Amount of instructions dosbox-staging tries to emulate each millisecond. Set to `max` to automatically run as many cycles as possible. `auto` setting switches to `max` if appropriate. 

---
# Raspberry Pi3B+
With dosbox-staging on a **Pi3B+** without overclocking (stock) I was able to get up to **34000 cycles**. Meaning a solid equivalent of a good 486DX2 or even Pentium 60 according to [this page](https://www.dosbox.com/wiki/Performance). Below the `cpu` setting I'm currently using for the majority of games. Feel free to look at the [DOSbox' documentation](https://www.dosbox.com/wiki/Configuration:CPU) for further details.

```
[cpu]
cycles = max 95% limit 34000
```

Whenever a game is running **too fast** you'll have to rely on the `fixed` parameter of `cycles`. Good example with Wing Commander (1 and 2):
```
[cpu]
cycles = fixed 4000
```
---
# Raspberry Pi4
With dosbox-staging on a **Pi4** without overclocking (stock) I was able to get up to **35000 cycles**. Roughly the same as Pi3 above.