**In progress. Will be expanded on June 2023.**

<details>
  <summary>Table of index (click to expand)</summary>

- [Introduction](#introduction)
- [Examples](#examples)
  - [Blood](#blood)
- [See also](#see-also)

</details>

# Introduction

Every IBM PC compatible [DOS](https://en.wikipedia.org/wiki/DOS) operating system such as [MS-DOS](https://en.wikipedia.org/wiki/MS-DOS) have had a handy batch scripting feature to automate user actions from their initial release. [Batch files](https://en.wikipedia.org/wiki/Batch_file) exist in filename extension `.BAT` files and are first parsed and then executed by [COMMAND.COM](https://en.wikipedia.org/wiki/COMMAND.COM), the [command-line interpreter](https://en.wikipedia.org/wiki/Command-line_interface#Command-line_interpreter) for DOS.

To run batch files type for example `GAMEPREP.BAT` to execute it on command-line interpreter. We're mostly focusing on preparing games to run with batch files requiring minimum user effort by showing examples in this article.

# Examples

## Blood

```
imgmount -u d
imgmount d y:\blood\blood.cue -t cdrom
config -set "cycles=auto 12000 80%%"
blood.exe
config -set "cycles=auto 12000 50%%"
```

In this example we first unmount a CD-ROM disc image so Blood disc image can be mounted and we mount Blood CD-ROM disc image. Then we set the game to run at 80 % maximum load of a single client CPU thread for better performance. We run the game by executing `BLOOD.EXE` and after the game has terminated we return to run at 50 % maximum load of a single client CPU thread.

# See also

* [DOS](https://en.wikipedia.org/wiki/DOS) — Wikipedia
* [MS-DOS](https://en.wikipedia.org/wiki/MS-DOS) — Wikipedia
* [Batch file](https://en.wikipedia.org/wiki/Batch_file) — Wikipedia
* [COMMAND.COM](https://en.wikipedia.org/wiki/COMMAND.COM) — Wikipedia
* [Command-line interpreter](https://en.wikipedia.org/wiki/Command-line_interface#Command-line_interpreter) — Wikipedia