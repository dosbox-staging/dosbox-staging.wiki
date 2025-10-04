
<details>
  <summary>Table of contents (click to expand)</summary>

  - [Setting up applications for DOSBox Staging](#setting-up-applications-for-dosbox-staging)
  - [WordPerfect for DOS 6.2](#wordperfect-for-dos-62)
</details>

---

# Setting up applications for DOSBox Staging

<img width="308" height="382" alt="obsolete_technology_2x" src="https://github.com/user-attachments/assets/be144ee7-9fe9-492a-ab3d-1463fdc6699c" />

## WordPerfect for DOS 6.2

### Printing to PostScript file

WordPerfect for DOS is still used to this day by professionals in their late career years or running their small business part-time from retirement, for example, a law firm. Setting up WordPerfect for DOS for modern PostScript to PDF pipeline (or printing to a local PostScript printer) is poorly documented, so let's walk through the necessary steps.

### Adding a PostScript printer

1. Select File menu, select Print/Fax...

2. From Current Printer choose Select...

3. Select Add Printer...

4. WordPerfect for DOS 6.2 manual recommends using Passthru PostScript driver as a print-to-file PostScript printer driver. This driver has all the PostScript bells and whistles turned on, including colour support. For older versions of WordPerfect for DOS that don't include Passthru PostScript driver, selecting Apple LaserWriter driver is a good choice. Select Passthru PostScript, choose Select..., use default filename and select OK. Continue to next chapter.

5. If you don't have Passthru PostScript installed in your WordPerfect for DOS 6.2 printer driver directory, you can now install it by selecting Other Dir... and specifying printer driver directory as `D:\COREL\WPC62DOS\` or equivalent from WordPerfect install media in hand and select OK. This will now add all the printers in the selected directory to a list for the user to choose from and this will take a while. Select Passthru PostScript, choose Select..., use default filename and select OK. Continue to next chapter.

### Configuring a PostScript printer for print-to-file workflow

1. Information window pops up displaying information about the added printer. Select close to proceed.

2. In Edit Printer Setup menu select Port...

3. Select Prompt for Filename (this will make the printer solely print-to-file) and select OK.

4. In Directory for Soft Fonts specify default `C:\PSFONTS` or a directory of your choosing where your PostScript Type 1 fonts are located. Select OK.

5. Select Close in Select Printer window and select Close in Print/Fax window to return to the WordPerfect for DOS editing mode.

6. In Print/Fax window select Print to start the print-to-file process. You can specify just the filename for example `WPDOC1.PS` (the file will go to your default document directory `C:\WPDOCS`) or specify the directory where the file goes for example `C:\PSFILES\WPDOC1.PS`. Select OK and wait for the print-to-file process to complete. Happy printing! 

[[Top]]

---

[Top]: Applications