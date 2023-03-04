<details>
  <summary>Table of index (click to expand)</summary>

- [Disclaimer](#disclaimer)
- [Introduction](#introduction)
- [Getting Started](#getting-started)
- [Recommended dosbox-staging.conf Settings](#recommended-dosbox-stagingconf-settings)

</details>

---
# Disclaimer

**As stated in [DOSBox Staging's Vision](https://dosbox-staging.github.io/about/), supporting Win9x is a non-goal and outside the current scope of the project. Running Windows 9x and any other unsupported systems on DOSBox Staging may cause file corruption inside your .img file. This is for advanced users only. Always backup your data.**

---
# Introduction

[**@Wengier**](https://github.com/dosbox-staging/dosbox-staging/commits?author=Wengier)'s draft FAT32 branch, [ww/fat32-test-1](https://github.com/dosbox-staging/dosbox-staging/tree/ww/fat32-test-1), is capable of booting 2 GiB HDD images containing Windows 9x. Although this branch has not been PR'd yet, the community has been testing it with good results. However, unbeknownst to the team at the time of adding the FAT32 test branch, DOSBox Staging was able to run Windows 9x without any code specifically written for it. This wiki page contains some of the information compiled by the efforts and help of [**@kcgen**](https://github.com/dosbox-staging/dosbox-staging/commits?author=kcgen), [**@rderooy**](https://github.com/dosbox-staging/dosbox-staging/commits?author=rderooy), [**@FeralChild64**](https://github.com/dosbox-staging/dosbox-staging/commits?author=FeralChild64), [**@Wengier**](https://github.com/dosbox-staging/dosbox-staging/commits?author=Wengier), [**@johnnovak**](https://github.com/dosbox-staging/dosbox-staging/commits?author=johnnovak), and the tester [**@ThomasEricB**](https://github.com/dosbox-staging/dosbox-staging/commits?author=ThomasEricB).

---
# Getting Started

Before you boot Windows 9x in DOSBox Staging for the first time, here are some of the tools you might need:

1. You will need a 2gb FAT 32 .img to run Windows 9x on. In case you don't want to go through the entire windows installation, you can find working setups on the internet. If you want to install it yourself, do it from DOSBox-X.

2. [DOSBox-X](https://github.com/joncampbell123/dosbox-x) — Besides installing Windows, you may also need DOSBox-X to be able to install some programs (like .NET Framework 2.0 for Win98) or to simply setup settings (if for some reason running on DOSBox Staging won't allow you to do so). You may also need to use it to disable your startup programs, by either removing them inside the startup folder or inside the individual programs themselves. In case you need to change your display settings on Windows 98 inside DOSBox-X, for instance, go to the Start Menu > Settings > Control Panel > Display > Settings. Then is recommended for you to set your resolution at `640 by 480 pixels` and `True Color (32 bit)`. Like this:

>> <img src="https://user-images.githubusercontent.com/9662095/199598219-9d39a303-cda6-4e3d-8e88-2f7ad73e3e9b.png" height="300">

3. [OSFMount for Windows](https://www.osforensics.com/tools/mount-disk-images.html) or similar — If for whatever reason need to add or remove files that are inside your .img file containing Windows 9x. To edit your .img on OSFMount, click `Mount new` or press Alt+N. Then on Step 1 select `Mount as RAM Drive`, Step 2 select `Mount entire image as virtual disk` and on Step 4 **unselect** `Read-only drive` and select `Mount as removable media`. Like this:

>> <img src="https://user-images.githubusercontent.com/9662095/199603090-8a875b13-986c-41f2-92a1-933856eb8597.png" height="300">

---
# Recommended dosbox-staging.conf Settings

Here are some settings that are recommended to run Windows 98:

1. `output = openglpp` or `output = texturepp` — While it is unknown if this makes a tangible difference on stability or if causes fewer errors, stick with the pixel perfect modes for now.

2. `mouse_capture = onclick` and `mouse_middle_release = true` — "Captures the mouse when clicking any button in the window" and "middle-click will release the captured mouse". This is recommended because using default mouse behavior will result in your cursor leaving the DOSBox Staging window constantly, making it annoying to move the mouse on Windows.

3. `machine = svga_s3` — While you may be able to run other machines with Windows 9x, testing revealed the S3 (which is already the default) to be more compatible than the rest. After many tries, Windows 98 refused to recognize svga_et3000, svga_et4000 and svga_paradise, even though it comes with Tseng Labs ET4000 drivers!

4. For late 90's games, such as Descent 3, WC: Prophecy and Lego Island, it's recommended for you to change `memsize = 63` or to a higher number than default, `cputype = pentium_slow` and `vmemsize = 8`. Setting memsize to a large value is also recommended to avoid the possibillity of Windows trying to swap as much as possible, which can cause page faults which are currently not handled properly and can cause Windows to blue screen.

5. `mcb_fault_strategy = repair` — Testing showed this option to be more reliable and stable than the other modes.

6. `core = dynamic` — As any other cores will cause errors;

7. Testing showed that Windows 9x benefits (throws fewer errors) from having a large amount of cycles during startup. So choose between the following two options:

>> `cycles = max 105%`

- or a setup like this one below, if your games need to be run on a certain amount of cores. Here Windows starts with a big amount of cores it needs, but pressing the default key CTRL + F11 lowers the cycle amount to a manageable 60,000 cores for your games. Feel free to change these numbers as you see fit, but keep in mind that your goal is the `cycle` amount minus the `cycledown` amount:

>> `cycles = 300000`
>> 
>> `cycleup = 240000`
>> 
>> `cycledown = 240000`


