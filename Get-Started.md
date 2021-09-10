- [Introduction](#introduction)


stub stub stub

---
# Introduction

Give guidance to newcomers // keep things tidy // conf files just a bunch of text lines // easy to maintain // easy to debug // easy to integrate with a frontend //

![nicedosorg](https://user-images.githubusercontent.com/8100500/132851568-f60ac1fe-20ad-47c5-9034-163087991940.png)

The below config files follow the convention detailed in the [FAQ](https://github.com/dosbox-staging/dosbox-staging/wiki/FAQ#configuration) section. The idea is to take advantage of the layered approach to keep files easy to read. Also not to have to edit multiple files in various locations in case of issue.

* First, you _**must have one default config file**_. 
* Second, have _**one config file per game**_ (ie. `<game_name>.conf`) in order to override some values.
* Last, add few lines in the `[autoexec]` section at the bottom of `<game_name>.conf` to tell DOSBox Staging how to launch the game.

To run a game (or a program), simply type in the following command:

```
$ ./dosbox -userconf -conf <game_name>.conf
```

[[Top](Config-file-examples)]

---
