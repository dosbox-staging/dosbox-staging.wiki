<details>
  <summary>Table of index (click to expand)</summary>

- [Don't Play the DOS Ports of MK and SF2: Use Fightcade](#dont-play-the-dos-ports-of-mk-and-sf2-use-fightcade)
- [Raspberry Pi](#raspberry-pi)
- [Shortcuts](#shortcuts)
- [Using Touch for Patchers That Require Specific Timestamps](#Using-Touch-for-Patchers-That-Require-Specific-Timestamps)

</details>

---
## Don't Play the DOS Ports of MK and SF2: Use Fightcade
Thanks to @MasterO2 for sharing!

### Install Fightcade

1) Download, install [Fightcade], and create a Fightcade account.

2) Create a [Discord] account and join the [Fightcade Discord Channel]. If you want some Fighting Game Discord channels to join, use this link as well:

[Shoryuken Wiki: Fighting Game Discord Channel List]

3) In your Fightcade installation, find and open the file below:
```
Fightcade\emulator\fbneo\fcadefbneo.exe
```

`FcadeFBNeo.exe` is your offline mode where you can play single-player mode for these games, as well as setup joysticks, controllers, etc.

**Note**: before opening Fightcade 2 or `fcadefbneo.exe`, make sure your joystick or gamepad is connected to your PC's USB port and is recognized by Windows. If you do not do this first, you will not be able to configure your peripherals. You can also play fighting games with your keyboard, though that is not recommended.

4) After `fcadefbneo.exe` is open and running, press `F6` and point the program to your ROMs folder by pressing `ROMs Dirs`.  

5) After configuring your ROMs directory, under `Options`, tick the `Show Available` checkbox.  If your roms appear in the list, games will run correctly.  If they do not, find the correct rom versions that will. Once you have made sure your roms are working and your controls are set up to your liking by pressing `F5`, close FBNeo.  

**Please note that Dosbox Staging and Fightcade cannot and will not provide those ROMs for legal reasons, so you must do that yourself**.
**Do not ask about where to find ROMs in the Dosbox Staging Discord channel either**.

6) Open Fightcade 2 and log into your Fightcade account. Fightcade 2 has much better netcode than Fightcade 1, which is why you will be using FC2 for this purpose.

7) Search for the game you want to play by using its romname and make sure that the room you join is for **Fightcade 2** (FC2).  Romnames are listed below in *italics*.

For example:

* *sf2ce* = Street Fighter 2 Championship Edition
* *ssf2t* = Super Street Fighter 2 Turbo
* *mk* = Mortal Kombat 1
* *mk2* = Mortal Kombat 2
* *umk3* = Ultimate Mortal Kombat 3

### In case of issues

* When playing online with Fightcade 2, use a **wired** connection to your router, and **not** Wi-fi, because Wi-fi is subject to interference, and thus has high jitter.  As a result, you will have a much more stable and consistent gameplay experience using a wired connection than with Wi-fi.  Powerline Ethernet Adapters are also viable if your house / apartment / flat etc does not allow you to wire Ethernet cables to your router.

* If you cannot connect to your opponent, make sure that **TCP port 7000 and UDP ports 6000-6009 on your router** are port forwarded correctly. Consult your router's documentation on port forwarding, or [that page](https://portforward.com/router.htm) for instance.

* If your anti-virus and/or firewall complains about either Fightcade 1 or Fightcade 2, add them to your anti-virus' and/or firewall's exceptions list. Specifically, these files in your Fightcade installation:

* Fightcade\Fightcade1.exe 

* Fightcade\Fightcade2.exe

* Fightcade\emulator\ggpofba\ggpofba-ng.exe

* Fightcade\emulator\fbneo\fcadefbneo.exe

* If you want to use Fightcade 1, `Fightcade\emulator\ggpofba\ggpofba-ng.exe` is Fightcade 1's offline mode and you will follow the same instructions to configure it as with Fightcade 2.

[[Top]]

---
## Raspberry Pi
It's worth mentioning that prior to **DOSBox Staging 0.78** it was required to set a fixed amount of cycles either globally (via `dosbox-staging.conf`) or per game/application. Starting with release **0.78** a major performance boost allows for proper use of `cycles = auto`. This setting is now recommended and should work in most scenario. In case your game speed remains slow/fast then you have no choice but to set a fixed amount of cycles instead. Check for some [config file examples].

### Pi3B+
With DOSBox Staging on a **Pi3B+** with no overclock (stock) it's possible to get up to **34000 cycles**. Meaning a rough equivalent of a 486DX2 according to [that page](https://www.dosbox.com/wiki/Performance). Below a `cpu` setting working with majority of games. Feel free to look at the [DOSbox' documentation](https://www.dosbox.com/wiki/Configuration:CPU) for further details.

``` ini
[cpu]
cycles = max 95% limit 34000
```

Again should a game be running **too fast** or **too slow** you'll have to rely on a `fixed` count of cycles. Good example with Wing Commander (1 and 2):
``` ini
[cpu]
cycles = 4000
```

### Pi4
**Note**: with DOSBox Staging **0.78** and above, performance on this device has been greatly improved. Therefore the below is no longer valid. It is left there for the record.

With DOSBox Staging **prior** to release **0.78** on a Pi4 with no overclock (stock) it was only possible to get up to **35000 cycles**. Roughly the same as a Pi3 above. For most demanding games you could have relatively decent results by setting:
``` ini
[cpu]
cycles = 35000
```

[[Top]]


---
## Shortcuts

Shortcuts is one way to run DOS programs without having to type commands on each launch.

For that simply create a shortcut, as you would normally do in your particular operating system, with its **target** set as:

```
"<pathToDosboxExe>" "<pathToProgramExe>" -fullscreen -exit
```

If the program needs **disk images** (like .iso, .cue, .img, .gog) use this target instead:

```
"<pathToDosboxExe>" -c "mount c <pathToGameDir>" -c "imgmount d <pathsToDiskImages> -t cdrom" <gameExeName> -fullscreen -exit
```

You can **change disk** with: Control + F4

[[Top]]


---
## Using `Touch` for Patchers That Require Specific Timestamps

### Hexen 1.0 to 1.1

https://www.vogons.org/viewtopic.php?p=176300#p176300

```
(Courtesy of Vogons user Rogo):

There actually is a solution without using unlicensed copies of the game(s). 
Raymond's initial idea was the right way to go. 
The patcher looks for the date 10-15-95. Using touch, the command would look like:

touch -d '15 October 1995' /path/to/hexen/*.*

The patcher still gives me an error using this method, 
but the hexen.exe and hexen.wad files were both patched successfully.
```

For further information on how to use the `touch` command's `-d` switch, go [here](https://www.man7.org/linux/man-pages/man1/touch.1.html#DATE_STRING).

To read the same documentation at the Bash prompt, run `man touch` or `info touch` accordingly.

Windows users will need to read [this](https://www.winhelponline.com/blog/change-accessed-modified-created-file-date-timestamp-windows/#bulkfilechanger) and change all three timestamps, (Created, Modified, and Accessed), to the above date.

[[Top]]

---

[config file examples]: Config-file-examples
[Discord]: https://www.discord.com
[Fightcade]: https://www.fightcade.com
[Fightcade Discord Channel]: https://discord.gg/EyERRSg
[Shoryuken Wiki: Fighting Game Discord Channel List]: https://srk.shib.live/w/Shoryuken_Wiki:Community_portal/Discords/Game
[Top]: Tips-&-Tricks