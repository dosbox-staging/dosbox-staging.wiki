- [Introduction](#introduction)
- [Usage](#usage)
- [Reference](#reference)

---
# Introduction
Displays a list of files and subdirectories in a directory. It is one of the basic commands to help navigate the file system.

---
# Usage
``` 
DIR [drive:][path][filename] [/[W|B]] [/P] [/[AD]|[A-D]] [/O[-][N|E|S|D]]

[drive:][path][filename]       Specifies drive, directory, and/or files to list.

/W                             Uses wide list format.
/B                             Uses bare format (no heading information or summary).
/P                             Pauses after each screenful of information.
/AD                            Displays all directories.
/A-D                           Displays all files.
/O                             List by files in sorted order.
                               -  Prefix to reverse order

sortorder                      N  By name (alphabetic)       S  By size (smallest first)
                               E  By extension (alphabetic)  D  By date & time (oldest first)
```

For instance you could easily list any text and batch files (filename extension `.txt` or `.bat`) by typing the following command:

```
C:\> dir *.txt *.bat
```

---
# Reference
* https://github.com/dosbox-staging/dosbox-staging/pull/506