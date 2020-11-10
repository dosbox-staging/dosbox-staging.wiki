- [Introduction](#introduction)
- [LS](#LS)

---
# Introduction

In order to facilitate the file-system navigation under DOS, some popular GNU commands have been implemented. Those should work roughly the same way as on a GNU system even if the intent is not to have a 100% match.

---
# LS

Simply list all files, the same way [DIR](https://github.com/dosbox-staging/dosbox-staging/wiki/DIR-Command) command does, except for formatting and skipping most switches.

Use _uppercase_ for directories and _lowercase_ for files (same way Norton Commander differentiates between files and directories). Use blue colour for directories (the same way [GNU ls](https://en.wikipedia.org/wiki/Ls) does by default).

### Comparative example:

Output of `dir /w /p` in a Windows 3.11 directory. There are just enough files to not fit on one screen and it's pretty hard to distinguish them (also, user must know about `/w` and `/p` switches).

![](https://user-images.githubusercontent.com/3967/82701934-56387700-9c71-11ea-8279-13bbb969b2f6.png)

Output of `ls` in the same directory. This time there's enough screen space to spare plus it's easy to find executable files:

![](https://user-images.githubusercontent.com/3967/82702082-9ac41280-9c71-11ea-8b6e-44b28b5fb384.png)

---
### References
* https://github.com/dosbox-staging/dosbox-staging/pull/390
* https://github.com/dosbox-staging/dosbox-staging/pull/505
