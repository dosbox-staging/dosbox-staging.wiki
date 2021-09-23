### ⛳ Purpose

Usually running Dos programs involves typing multiple commands into the DosBox terminal, for each single launch. Shortcuts allow to skip that.


---
### 🪟 On Windows

Just create a shortcut as you will normally do, with its target set as below. There are plenty of tutorials online about how to create shortcuts on Windows.

---
### 🐧 On Unix

Create a **plain text document** named for example "run on dosbox.sh".

**Inside it** type:

```
#! /bin/sh
[target]
```

Where **target** is as in the section below.

Finally set the document as **executable**. That option is usually available by right clicking on the document and selecting "properties".


---
### 🎯 Target

`"[pathToDosboxExe]" [gameExeName] -fullscreen -exit`

If the game needs **disk images**:

`"[pathToDosboxExe]" -c "mount c [pathToGameDir]" -c "imgmount d [listOfPathsToDiskImages] -t iso" [gameExeName] -fullscreen -exit`


---
### 💿 Changing disk

Control + F4