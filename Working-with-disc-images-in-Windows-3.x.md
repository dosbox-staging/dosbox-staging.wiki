
<details>
  <summary>Table of contents (click to expand)</summary>

**Working with disc images in Windows 3.x**
  - [Basics before starting](#basics-before-starting)
  - [Setting the environment right](#setting-the-environment-right)
  - [Adding icons for batch files](#adding-icons-for-batch-files)
</details>

---

# Working with disc images in Windows 3.x

## Basics before starting

Working with disc images in Windows 3.x is done with batch files. More about how to author batch files to prepare your games to run can be found in article [preparing games to run with batch files](https://github.com/dosbox-staging/dosbox-staging/wiki/Preparing-games-to-run-with-batch-files).

## Setting the environment right

By default Windows 3.x runs batch files in full screen DOS Prompt which is annoying. You can fix this by configuring batch files to run in a window with these steps:

1. From Program Manager open Main Program Group and run PIF Editor.

2. Select File menu and select Open...

3. Select file `_DEFAULT.PIF` and click OK.

4. Set Video Memory to High Graphics and Display Usage to Windowed:

<img width="910" alt="Screenshot 2024-09-04 at 20 49 20" src="https://github.com/user-attachments/assets/d217f20e-c2d8-496f-bc82-8851c6aa93d3">

5. Select File menu, select Save and then close the window.

## Adding icons for batch files

You've now added `RUN.BAT` to your game directory for example Civilization II which was installed in `C:\CIV2`.

Now we must add the icon for the batch file to game Program Group like this:

<img width="1048" alt="Screenshot 2024-09-04 at 21 01 21" src="https://github.com/user-attachments/assets/6ea9601f-c828-4357-bc06-d4567fa2634c">

1. With the correct Program Group active select File and select New...

2. Select Program Item and select OK.

3. In description box type name of the icon for example Image Mounter and select Browse...

4. Select the batch file you created and select OK:

<img width="951" alt="Screenshot 2024-09-04 at 21 11 05" src="https://github.com/user-attachments/assets/90a62355-c89d-43d9-b7d0-0141b5f1e2f1">

5. You should have something like this now. Select OK to create the icon:

<img width="903" alt="Screenshot 2024-09-04 at 21 12 09" src="https://github.com/user-attachments/assets/6dba3522-969a-4dce-afad-8ad9bd518fba">

6. The icon has been created. Double click the batch file icon to run it and double click the game icon to run the game with correct disc image(s) loaded:

<img width="1047" alt="Screenshot 2024-09-04 at 21 16 50" src="https://github.com/user-attachments/assets/268a8262-2c78-41b7-ab6f-6f2cd34e1ece">

---

[Top]: Working-with-disc-images-in-Windows-3.x