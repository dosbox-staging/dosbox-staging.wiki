
<details>
  <summary>Table of contents (click to expand)</summary>

**Working with disc images in Windows 3.x**
  - [Adobe Photoshop](#adobe-photoshop)
  - [Adobe Photoshop](#adobe-photoshop)
  - [Adobe Photoshop](#adobe-photoshop)
</details>

---

# Working with disc images in Windows 3.x

## Basics before starting

Working with disc images in Windows 3.x is done with batch files. More about how to author batch files to prepare your games run can be found in article [Preparing games to run with batch files](https://github.com/dosbox-staging/dosbox-staging/wiki/Preparing-games-to-run-with-batch-files).

Adobe Photoshop 4.x will not run by clicking the application icon after install. To run Adobe Photoshop 4.x, you must open File Manager and run `PHOTOSHP.EXE` manually. The first attempt to run after starting a fresh Windows session will always fail with no warning provided, and the second attempt will run the program successfully.

If you use `cputype=pentium_mmx` to run the application with Pentium MMX, make sure you have updated to version 4.0.1, as it includes significant stability improvements for the application when running on MMX-enabled CPUs. This update is highly recommended to anyone using Adobe Photoshop 4.0.

Note: [Win32s v1.30](https://winworldpc.com/product/win32s/130), which ships with Adobe Photoshop 4.x, supports per-process memory allocation of over 16 MB, so it can be used with modern workflows, as in the screenshot with a 35 MB bitmap opened up:

<img width="1392" alt="Screenshot 2024-09-04 at 10 23 47" src="https://github.com/user-attachments/assets/4cdaf224-aac9-45f7-a70a-2497601d7f09">

[[Top]]

---

[Top]: Application-issues