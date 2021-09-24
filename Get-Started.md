- [Introduction](#introduction)
- [Prepare a DOS environment](#prepare-a-dos-environment)
  - [Install DOSBox Staging](#install-dosbox-staging)
  - [Configure DOSBox Staging](#configure-dosbox-staging)

---
# Introduction

[DOS](https://en.wikipedia.org/wiki/DOS) could be intimidating to new users. This Operating System is based on a command-line where you have to type in commands to execute programs. Also it was a time where applications and games asked you to provide some "IRQ" and "DMA" numbers to get your soundcard properly set up. There were also many video modes (CGA, VGA, etc.) and resolutions (320x200, 640x400, etc.) to choose from. 

**If you have no idea about these numbers and/or you don't know what command to enter in order to install and play DOS games then this section might be helpful.** 

One objective here is to provide guidance to users by covering the basics of installing a simple game. Another objective is to ensure users keep their DOS environment as clean as possible which will be easier to maintain. In case of issue, it will be faster to get the required debug information from such environment.

**Note**: thanks to the flexibility of DOSBox Staging users are free to organize their DOS environment exactly the way they want. Therefore the below guide is just a recommendation.

[[Top](Get-Started)]

---
# Prepare a DOS environment

With DOS you have to manipulate many different files and folders. That's why it's important to keep them in separate locations with a name easy to remember. The following environment is recommended:

![132851568-f60ac1fe-20ad-47c5-9034-163087991940](https://user-images.githubusercontent.com/8100500/134336534-ac03d0b4-9eff-4132-8747-12de4693dada.png)

You can see there are directories for each type of content, detailed hereafter.

* `games`: where the games files will be copied over.
* `isos`: where the CD or floppy images will be stored (`.bin/cue`, `.img`, `.iso`).
* `maps`: where the various games mappings will be stored (used to bind keys to a controller for instance).
* `midi`: where to store the various [MIDI-related files](https://github.com/dosbox-staging/dosbox-staging/wiki/MIDI).
* `utils`: where to install or place your external [utilities](https://github.com/dosbox-staging/dosbox-staging/wiki/Add-Utilities) or drivers.
* `.conf`: the `.conf` files will be created for each game/application you'd like to run.

On your system, find a suitable location where to create the above directories. Feel free to change any names but the guide will stick to the above for consistency's sake. 

Once you're all set, let's copy some CD images into the `isos` folder. As of typing [**Command & Conquer**](https://en.wikipedia.org/wiki/Command_%26_Conquer_(1995_video_game)) has been released for free in 2007 hence let's use it as an example. Cherry on the cake, this game comes with one of the most impressive setup of that time. For now let's create a folder named `comcon` inside of `isos` and copy the 2 CD images over there.

You will notice that most files/directories do have short names. This is due to the fact DOS supported only 8 characters for the filename + 3 characters for its extension. That's why this guide will stick to the [**8.3 naming convention**](https://en.wikipedia.org/wiki/8.3_filename) to prevent any issue. If you have a file or folder with more than 8 characters it should appear on the command-line this way: `LONGNA~1`.

[[Top](Get-Started)]

---
## Install DOSBox Staging

To install DOSBox Staging you have many available options. Yet the easiest way is to download the binary for your system from the [official website](https://dosbox-staging.github.io/). Once you're done let's move to the next section.

[[Top](Get-Started)]

---
## Configure DOSBox Staging

The below config files follow the convention detailed in the [FAQ](https://github.com/dosbox-staging/dosbox-staging/wiki/FAQ#configuration) section. The idea is to take advantage of the layered approach to keep files easy to read. Also not to have to edit multiple files in various locations in case of issue.

* First, you _**must have one default config file**_. 
* Second, have _**one config file per game**_ (ie. `<game_name>.conf`) in order to override some values.
* Last, add few lines in the `[autoexec]` section at the bottom of `<game_name>.conf` to tell DOSBox Staging how to launch the game.

To run a game (or a program), simply type in the following command:

```
$ ./dosbox -userconf -conf <game_name>.conf
```

[[Top](Get-Started)]

---