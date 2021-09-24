**WIP**


- [Introduction](#introduction)
- [Prepare a DOS environment](#prepare-a-dos-environment)
  - [Install DOSBox Staging](#install-dosbox-staging)
  - [Configure DOSBox Staging](#configure-dosbox-staging)
  - [Create a DOS console](#create-a-dos-console)
- [Install a game](#install-a-game)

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

On your system, find a suitable location where to create the above directories (eg. `C:\DOSDATA` or `/home/user/dosdata`). Feel free to change any names but the guide will stick to the above for consistency's sake.

Once you're all set, let's copy some CD images into the `isos` folder. As of typing [**Command & Conquer**](https://en.wikipedia.org/wiki/Command_%26_Conquer_(1995_video_game)) has been released for free in 2007 hence let's use it as an example. Cherry on the cake, this game comes with one of the most impressive setup of that era. For now let's create a folder named `comcon` inside of `isos` and copy the 2 CD images over there (`comcon1.iso` and `comcon2.iso`).

**Note**: you will notice that most files/directories do have short names. This is due to the fact DOS supported only 8 characters for the filename + 3 characters for the extension. That's why this guide will stick to the [**8.3 naming convention**](https://en.wikipedia.org/wiki/8.3_filename) to prevent any issue. If you have a file or folder longer than 8 characters it appears on the command-line this way: `LONGNA~1`.

[[Top](Get-Started)]

---
## Install DOSBox Staging

To install DOSBox Staging you have many available options. The easiest way would be to download a binary for your system from the [official website](https://dosbox-staging.github.io/). But you can also compile the source code yourself or get a pre-compiled binary from your favourite frontend (eg. [Retropie](https://retropie.org.uk/)). The location where to install the binary is up to you. Yet the rule is to **not** place it into the DOS environment created above ( (eg. `C:\DOSBIN` or `/home/user/dosbin`).

[[Top](Get-Started)]

---
## Configure DOSBox Staging

The idea here is to take advantage of the layered approach of DOSBox Staging to keep files easy to read. Also not to have to edit multiple files in many locations in case of issue(s). This guide will show users to work only with `.conf` files (_**global**_ and _**local**_). Any use of scripts (batch) or shortcuts will not be covered as more difficult to maintain.

What you need in your environment to get your games and applications working:
* one _**global**_ config file (known as [`dosbox-staging.conf`](Config-file-examples#global-config-file).
* one _**local**_ config file **per** game (ie. `<game_name>.conf`).

That's all. The _**global**_ config file will set the default values relevant for your system. The _**local**_ config file will tell DOSBox Staging how to launch the game.

**Note**: for some games or applications it's required to rely on specific values for the soundcard or the various memory settings. In that case and thanks to the approach described here, you will need to override the values from the _**local**_ config only. No need to touch the _**global**_ config.

Find your _**global**_ config [`dosbox-staging.conf`](Config-file-examples#global-config-file) and use one of the examples listed on [that page](https://github.com/dosbox-staging/dosbox-staging/wiki/Config-file-examples#global-config-files-for-various-systems) as a template according to your system. Take some time to read the documentation provided in that file, it's of great help.

Once done let's create a simple `.conf` file that will serve as our DOS console. It's required to install games from CD or floppies.

[[Top](Get-Started)]

---
## Create a DOS console
Next to the directories created above inside your DOS environment, create a text file named `dosbox.conf`. As you will rely on this for installing your games, the DOS console has to use the most generic hardware settings as possible to be sure it will accomodate a wide range of setups. The `dosbox.conf` file is a _**local**_ config. 

Copy paste the following into it (**adjust the path names according to your current setup**):

<details>
  <summary>Click to expand</summary>

```ini
[cpu]
cycles = max

[midi]
mpu401     = intelligent
mididevice = fluidsynth

[gus]
gus = true

[speaker]
pcspeaker = true

[dos]
xms = true
ems = true
umb = true

[autoexec]
mount c /home/user/dosdata/games -freesize 1024
mount i /home/user/dosdata/isos
mount u /home/user/dosdata/utils
SET PATH=%PATH%;U:\
C:
```

</details>

The file will have DOSBox Staging to run at the maximum speed available (useful for some installation to [not take too long](Games-issues#installsetup-process-takes-forever)), enable [General MIDI](MIDI#general-midi) as well as the [Gravis Ultrasound](Gravis-Ultrasound-(GUS)), internal speaker and all types of memory are also switched on. 

The `[autoexec]` section is the most interesting as it will tell DOSBox Staging how to mount your various directories as DOS drives. Such drives will then be available from the DOS console by typing the associated letter followed by a colon (`:`). Eg.: to access your CD images from the DOS console simply type at the `C:\>` prompt:
```
C:\>i:
I:\>
```

**Note**: the file above modifies parameters from the _**global**_ [`dosbox-staging.conf`](Config-file-examples#global-config-file) like for instance the `max =` setting. Value(s) from the _**local**_ config will always takes precedence over the _**global**_. If a parameter is not specified in the _**local**_ config then values from the _**global**_ will be used instead. The Sound Blaster 16 sound card will therefore be enabled as it's being set by the _**global**_ file. No need to enable it again in the _**local**_ config.

Now let's run our DOS console to install Command & Conquer. To do so, simply type in the following command:

GNU/Linux:
```
$ ./home/user/dosbin/dosbox -conf /home/user/dosdata/dosbox.conf
```

[[Top](Get-Started)]

---
# Install a game

If everything goes well, you should be at the famous DOS prompt, `C:\>` where DOS is waiting for you to input some commands. Installing a DOS game follows almost always the same process: first you copy files from CD/floppy over to your `C:` drive then installation program will ask you about your sound setup environment. That's why it's important _to note the hardware settings of the soundcard_ you intend to use. You should be fine with Sound Blaster 16 for majority of applications. Therefore you have to note the `port`, `IRQ` and `DMA` of that card. The default values are set by the _**global**_ [`dosbox-staging.conf`](Config-file-examples#global-config-file) which are:

```
sbtype  = sb16
sbbase  = 220
irq     = 7
dma     = 1
hdma    = 5
```

Go to your `I:` drive where you store the various CD images and let's mount the first Command & Conquer CD on the `D:` drive. `D:` will act as our CD-Rom drive. Last we run the installation program.

```
C:\>i:
I:\>cd comcon
I:\COMCON\>imgmount d comcon1.iso -t cdrom
I:\COMCON\>D:
D:\>INSTALL
```

**Note**: autocompletion is available and should work most of the time hence no need to type every single letter. Just start typing and hit the `tab` key to see the available candidates.

[[Top](Get-Started)]

---