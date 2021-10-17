<details>
  <summary>Table of index (click to expand)</summary>

- [Running Windows 3.1x in high resolutions on DOSBox Staging](#running)

</details>

# Running Windows 3.1x in high resolutions on DOSBox Staging

![Windows 3.11 running in high resolution mode.](https://anttipeltola.eu/pics/winhighres1.png)

****Please note: Windows 3.1x is restricted to addressing a maximum framebuffer size of 4 MB. This means maximum mode achieved will be 1600x1200 at 16-bit colours.****

First you need to download S3 Vision964 driver for Windows 3.1x from [this link](https://anttipeltola.eu/misc/964141B5.ZIP) (.ZIP).

Uncompress and copy the directory inside your DOSBox directory as C:\S3_964 for example.

Go into your Windows directory and type SETUP to run Windows setup program.

Use arrow keys to navigate to Display section and press ENTER to continue:

![Windows setup program main screen.](https://anttipeltola.eu/pics/winhighres2.png)

Scroll to the bottom of the the list with arrow keys, select Other and press ENTER:

![Windows setup program driver selection.](https://anttipeltola.eu/pics/winhighres3.png)

Type in the directory where you uncompressed the driver bundle and press ENTER to continue:

![Windows driver bundle directory selection.](https://anttipeltola.eu/pics/winhighres4.png)

Pick desired mode from the list using arrows keys and press ENTER to continue:

![Windows driver bundle S3 driver selection.](https://anttipeltola.eu/pics/winhighres5.png)

Now exit the Windows setup program by pressing ENTER to continue:

![Windows setup program main screen.](https://anttipeltola.eu/pics/winhighres6.png)

Type in the directory where you uncompressed the driver bundle. Files will be copied to Windows SYSTEM directory and Setup program will quit:

![Final Windows driver bundle directory selection.](https://anttipeltola.eu/pics/winhighres7.png)

Run Windows by typing WIN.