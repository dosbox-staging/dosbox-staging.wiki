- [Raspberry Pi](#raspberry-pi)
- [Shortcuts](#shortcuts)

---
# Raspberry Pi
It's worth mentioning that prior to **DOSBox Staging 0.78** it was required to set a fixed amount of cycles either globally (via `dosbox-staging.conf`) or per game/application. Starting with release **0.78** a major performance boost allows for proper use of `cycles = auto`. This setting is now recommended and should work in most scenario. In case your game speed remains slow/fast then you have no choice but to set a fixed amount of cycles instead. Check that [section](https://github.com/dosbox-staging/dosbox-staging/wiki/Config-file-examples) for examples.

## Pi3B+
With DOSBox Staging on a **Pi3B+** with no overclock (stock) it's possible to get up to **34000 cycles**. Meaning a rough equivalent of a 486DX2 according to [that page](https://www.dosbox.com/wiki/Performance). Below a `cpu` setting working with majority of games. Feel free to look at the [DOSbox' documentation](https://www.dosbox.com/wiki/Configuration:CPU) for further details.

``` ini
[cpu]
cycles = max 95% limit 34000
```

Again should a game be running **too fast** or **too slow** you'll have to rely on a `fixed` count of cycles. Good example with Wing Commander (1 and 2):
``` ini
[cpu]
cycles = fixed 4000
```

## Pi4
**Note**: with DOSBox Staging **0.78** and above, performance on this device has been greatly improved. Therefore the below is no longer valid. It is left there for the record.

With DOSBox Staging **prior** to release **0.78** on a Pi4 with no overclock (stock) it was only possible to get up to **35000 cycles**. Roughly the same as a Pi3 above. For most demanding games you could have relatively decent results by setting:
``` ini
[cpu]
cycles = 35000
```

[[Top](Tips-&-Tricks)]

---
# Shortcuts

thanks to @es20490446e for sharing!

DOSBox and DOSBox Staging in general allow for a large variety of setups in order to run DOS programs without having to type the same commands all the time. Using _shortcuts_ from your Operating System could be a solution.

For instance try to create a shortcut with a **target** set as:

```
"<pathToDosboxExe>" "<pathToProgramExe>" -fullscreen -exit
```

Should your game or application do rely on CD/disk image(s) (`.iso`, `.cue` or `.img`), try this instead - mind the quotes:

```
"<pathToDosboxExe>" -c "mount c <pathToProgramDir>" -c "imgmount d <pathToDiskImage#1> <pathToDiskImage#2...> -t cdrom" <pathToProgramExe> -fullscreen -exit
```

[[Top](Tips-&-Tricks)]

---