
<details>
  <summary>Table of contents (click to expand)</summary>

**Application-specific issues and fixes**
  - [Adobe Photoshop](#adobe-photoshop)
</details>

---

## Adobe Photoshop

### 4.x

Adobe Photoshop 4.x will not run by clicking the application icon after install. To run Adobe Photoshop 4.x, you must open File Manager and run `photoshp.exe` manually. The first attempt to run after starting a fresh Windows session will always fail with no warning provided, and the second attempt will run the program successfully.

If you use `cputype=pentium_mmx` to run the application with Pentium MMX, make sure you have updated to version 4.0.1, as it includes significant stability improvements for the application when running on MMX-enabled processors. This update is highly recommended to anyone using Adobe Photoshop 4.0.

Note: [Win32s v1.30](https://winworldpc.com/product/win32s/130), which ships with Adobe Photoshop 4.x, supports per-process memory allocations of over 16 MB, so it can be used with modern workflows, as in the screenshot with a 35 MB bitmap opened up:

<img width="1392" alt="Screenshot 2024-09-04 at 10 23 47" src="https://github.com/user-attachments/assets/4cdaf224-aac9-45f7-a70a-2497601d7f09">

[[Top]]

---

[Top]: Application-issues