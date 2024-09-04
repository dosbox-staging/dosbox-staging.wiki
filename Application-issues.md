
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

Win32s limits the maximum memory allocated for a single process to 16 MB, so do note this when planning your workflow.

<img width="1392" alt="Screenshot 2024-09-04 at 9 13 28" src="https://github.com/user-attachments/assets/31dad8d7-cdf6-4efe-bac4-de690ea7d95b">

[[Top]]

---

[Top]: Application-issues