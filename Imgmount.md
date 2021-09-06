# Function
Makes a storage image accessible within the emulator.

For example if a game requires a CD to work, it can mount its disk image file, simulating that the disk is entered.

---
# Usage

Inside the emulator type:

### For mounting:
imgmount [driveLetter] [imagesPaths] -t [imageType]

### For unmounting:
imgmount -u [driveLetter]


---
# Image types
* **floppy**
* **cdrom**
* **hdd**
  * For **boot images** also type: -size [bytesPerSector,sectorsPerHead,heads,cylinders]
  * For **blank boot images** also type: -fs none

---
# As shortcut

If you want to omit having to type all these commands each time you want to run a program, create a shortcut which target is:

`"[pathToDosboxExe]" -c "mount c [pathToGameDir]" -c "imgmount d [listOfPathsToDiskImages] -t [imageType]" [gameExeName] -fullscreen -exit`

---
# Changing image
Control+F4

---
# Supported formats

### Storage:
* ISO
* GOG
* CUE+BIN
* CUE+ISO
* CUE+ISO+[audioFile]

### Audio:
* FLAC
* MP3
* OGG
* OPUS
* WAV