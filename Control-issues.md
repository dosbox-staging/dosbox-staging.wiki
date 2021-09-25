<details>
  <summary>Table of index (click to expand)</summary>

- [Mapping left trigger on Sony DualShock 4](#mapping-left-trigger-on-sony-dualshock-4)

</details>

---
# Mapping left trigger on Sony DualShock 4
Whenever you map the trigger buttons of DualShock 4 to SHIFT (for instance to look up/down when held down + up/down is pressed simultaneously), the game might behave as if SHIFT is held down all the time. This could make pause menu and alike unusable or preventing other keys to work as expected. [[Reference](https://github.com/dosbox-staging/dosbox-staging/issues/943)].

**Workaround**: edit your mapper file and change the trailing `0` in `axis 4 0` to a `1` like so:
```
key_lshift "stick_0 axis 4 1" 
```

[[Top]]

---

[Top]: Control-issues