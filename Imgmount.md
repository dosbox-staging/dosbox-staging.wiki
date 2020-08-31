- [Introduction](#introduction)
- [Usage](#usage)
- [Reference](#reference)

---
# Introduction
Mounts a CDROM, floppy or HDD _**image**_ to a drive letter in DOS. The following are valid image types:

* **floppy**: specifies a floppy image. dosbox-staging will automatically identify the disk geometry (360K, 1.2MB, 720K, 1.44MB, etc).
* **cdrom**: specifies a CD-ROM image. The geometry is automatic and set for this size. This can be an ISO or a CUE+BIN pair for instance.
* **hdd**: specifies a harddrive image. The proper CHS geometry must be set for this to work.

---
# Usage

![](https://user-images.githubusercontent.com/1557255/91512829-c28dcc80-e897-11ea-806d-85b2fd306cba.png)

### Notes:
* Currently supported image formats are: **ISO**, **CUE+BIN**, **CUE+ISO**, or **CUE+ISO+FLAC/OPUS/OGG/MP3/WAV**.
* Image paths and filenames are _case-sensitive_ and either relative or absolute with respect to dosbox-staging's current-working directory.
* [CTRL+F4](https://github.com/dosbox-staging/dosbox-staging/wiki/Special-Keys) swaps and mounts the next CDROM-SET or IMAGEFILE, if provided.
* `-fs none` should be used with a blank image for fdisking in DOS.

---
# Reference
* https://github.com/dosbox-staging/dosbox-staging/pull/577