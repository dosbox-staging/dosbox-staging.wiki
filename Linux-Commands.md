- [Introduction](#introduction)
- [LS](#LS)
- [References](#references)

---
# Introduction

In order to facilitate the file-system navigation under DOS, some GNU-style commands have been implemented. Those should work roughly the same way as on a GNU system even if the intent is not to have a 100% match.

---
# LS

Simply list all files, the same way [DIR](https://github.com/dosbox-staging/dosbox-staging/wiki/DIR-Command) command does, except for formatting and skipping most switches.

Use _uppercase_ for directories and _lowercase_ for files (same way Norton Commander differentiates between files and directories). Use blue colour for directories (the same way [GNU ls](https://en.wikipedia.org/wiki/Ls) does by default).

**Note**: this is not supposed to be fully-featured `ls` command, as `GNU ls`, only a quick replacement to make output more readable.

---
# References
* https://github.com/dosbox-staging/dosbox-staging/pull/390
* https://github.com/dosbox-staging/dosbox-staging/pull/505