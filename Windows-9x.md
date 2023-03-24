<details>
  <summary>Table of index (click to expand)</summary>

- [Disclaimer](#disclaimer)
- [Introduction](#introduction)
- [Getting Started](#getting-started)
- [Recommendations](#recommendations)

</details>

---
# Disclaimer

**As stated in [DOSBox Staging's Vision](https://dosbox-staging.github.io/about/), supporting Win9x is a non-goal and outside the current scope of the project. Running Windows 9x and any other unsupported systems on DOSBox Staging may cause file corruption inside your .img file. This is for advanced users only. Always backup your data.**

---
# Introduction

[**With commit #78993a2**](https://github.com/dosbox-staging/dosbox-staging/commit/78993a20c7a0e52b2a2df3f4bc45b1ce2b39abf9), DOSBox Staging is now capable of booting 2 GiB+ HDD images containing Windows 9x with no issues. However, unbeknownst to the team at the time of adding a large disk test branch, DOSBox Staging was able to run Windows 9x without any code specifically written for it. This wiki page contains some of the information compiled by the efforts and help of [**@kcgen**](https://github.com/dosbox-staging/dosbox-staging/commits?author=kcgen), [**@rderooy**](https://github.com/dosbox-staging/dosbox-staging/commits?author=rderooy), [**@FeralChild64**](https://github.com/dosbox-staging/dosbox-staging/commits?author=FeralChild64), [**@Wengier**](https://github.com/dosbox-staging/dosbox-staging/commits?author=Wengier), [**@johnnovak**](https://github.com/dosbox-staging/dosbox-staging/commits?author=johnnovak), the author of the commit [**@shermp**](https://github.com/dosbox-staging/dosbox-staging/commits?author=shermp) and the tester [**@ThomasEricB**](https://github.com/dosbox-staging/dosbox-staging/commits?author=ThomasEricB).

---
# Getting Started

Before you boot Windows 9x in DOSBox Staging for the first time, here are some of the tools you might need:

1. You will need a .img to run Windows 9x on. In case you don't want to go through the entire windows installation, you can find working setups on the internet.

2. [OSFMount for Windows](https://www.osforensics.com/tools/mount-disk-images.html) or similar — If for whatever reason need to add or remove files that are inside your .img file containing Windows 9x. To edit your .img on OSFMount, click `Mount new` or press Alt+N. Then on Step 1 select `Mount as RAM Drive`, Step 2 select `Mount entire image as virtual disk` and on Step 4 **unselect** `Read-only drive` and select `Mount as removable media`. Like this:

>> <img src="https://user-images.githubusercontent.com/9662095/199603090-8a875b13-986c-41f2-92a1-933856eb8597.png" height="300">

3. **OPTIONAL:** [DOSBox-X](https://github.com/joncampbell123/dosbox-x) — [**Commit #78993a2**](https://github.com/dosbox-staging/dosbox-staging/commit/78993a20c7a0e52b2a2df3f4bc45b1ce2b39abf9) addresses the issues that previously made this a requirement. However, if you still run into some crashes installing programs, you may need to install them through Dosbox-X so you can use them on Dosbox Staging. 

---
# Recommendations

**The following dosbox-staging.conf Settings are recommended:**

1. `output = openglpp` or `output = texturepp` — While it is unknown if this makes a tangible difference on stability or if causes fewer errors, stick with the pixel perfect modes for now.

2. `mouse_capture = onclick` and `mouse_middle_release = true` — "Captures the mouse when clicking any button in the window" and "middle-click will release the captured mouse". This is recommended because using default mouse behavior will result in your cursor leaving the DOSBox Staging window constantly, making it annoying to move the mouse on Windows.

3. `machine = svga_s3` — While you may be able to run other machines with Windows 9x, testing revealed the S3 (which is already the default) to be more compatible than the rest. After many tries, Windows 98 refused to recognize svga_et3000, svga_et4000 and svga_paradise, even though it comes with Tseng Labs ET4000 drivers!

4. Set `memsize = 63` or higher, to prevent Windows 9x from possibly swapping. Note, that Windows 95 can handle up to 480 MB RAM, Windows 98/ME up to 512 MB. To use more, install PATCHMEM by Rudolph R. Loew first.
Swapping causes page faults - those are currently not handled properly and can cause Windows 9x to blue screen. Therefore, it is recommended to disable the swap file on Windows 95 by right click on My Computer, select Properties -> Performance -> Virtual memory... and choose own settings with disabled virtual memory. **ATTENTION: Do not try disabling the Swap File on Windows 98, due to [issue #2359](https://github.com/dosbox-staging/dosbox-staging/issues/2359). It will corrupt your data.**

5. For late 90's games, such as Descent 3, WC: Prophecy and Lego Island, it's recommended for you to set `cputype = pentium_slow` and `vmemsize = 8`.

6. `mcb_fault_strategy = repair` — Testing showed this option to be more reliable and stable than the other modes. However `mcb_fault_strategy = allow` is also somewhat stable.

7. `core = dynamic` — As any other cores will cause errors;

8. Testing showed that Windows 9x benefits (throws fewer errors) from having a large amount of cycles during startup. So choose between the following options:

>> `cycles = max 105%` or `cycles = max 90%`

- or a setup like this one below, if your games need to be run on a certain amount of cores. Here Windows starts with a big amount of cores it needs, but pressing the default key CTRL + F11 lowers the cycle amount to a manageable 60,000 cores for your games. Feel free to change these numbers as you see fit, but keep in mind that your goal is the `cycle` amount minus the `cycledown` amount:

>> `cycles = 300000`
>> 
>> `cycleup = 240000`
>> 
>> `cycledown = 240000`

**Some other tips to be aware of:**

9. We recommend you to change your resolution to `640 by 480 pixels` and `True Color (32 bit)` at Start Menu > Settings > Control Panel > Display > Settings. Like this:

>> <img src="https://user-images.githubusercontent.com/9662095/199598219-9d39a303-cda6-4e3d-8e88-2f7ad73e3e9b.png" height="300">

10. If you are on Windows 95 especifically, We recommend you to disable the swap file as explained above. Swapping may cause crashes and disabling it may improve stability.

11. We recommend you to disable your startup programs, by either removing them inside the startup folder or inside the individual programs themselves. This decreases the possibility of errors when your system is booting.
