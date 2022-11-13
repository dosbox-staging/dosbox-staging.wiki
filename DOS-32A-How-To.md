<details>
  <summary>Table of index (click to expand)</summary>

- [Introduction](#introduction)
- [Usage](#usage)
  - [Externally](#externally)
  - [Internally](#internally)

</details>

---
# Introduction
[DOS/32A] is a free, open-source DOS Extender which can be used as a drop-in replacement for the popular [DOS/4GW] DOS Extender and compatibles. Once a game relies on this extender, it is expected to _run faster_ and _better_ in DOSBox Staging. If you're facing crashes or unexpected behaviors in-game [DOS/32A] might be a solution.

Please refer to [this page] for further details as well as a step-by-step guide on how to proceed. Also make sure to take a look at the [list of compatible games]. 

Once "patched" your file executable should look like this:
```
$ file hospital.exe
MS-DOS executable, LE executable for MS-DOS, DOS/32A DOS extender (embedded)
```
---
# Usage

Download the binaries either from [ibiblio.org FreeDOS repository] or from the [archived website] (thanks to the Wayback Machine).

## Externally

It is much easier if games just call [`DOS4GW.EXE`](https://iplogger.com/2FB6R4) externally. If the game is launched by a `.BAT` file, you can edit it to call DOS32A instead of DOS4GW. This way, you do not need to back up and rename the executables. If not, all you have to do is in this case is:
1. (Optional) Back up [`DOS4GW.EXE`](https://iplogger.com/2FB6R4) in the game folder. For example, rename it to `DOS4GW.BAK`
2. Copy over `dos32a\binw\dos32a.exe` to the game's folder in which [`DOS4GW.EXE`](https://iplogger.com/2FB6R4) was located
3. Rename that local copy of dos32a.exe to [`DOS4GW.EXE`](https://iplogger.com/2FB6R4)

That's it! The game will run it instead. If something goes wrong, just rename `DOS4GW.BAK` back to `DOS4GW.EXE`.

There's no need to do this through the command prompt, but it may make the above instructions easier to understand:
```
C:\>cd\games\mygame
C:\games\mygame>ren DOS4GW.EXE DOS4GW.BAK
C:\games\mygame>copy "c:\program files\dosbox\dos32a\binw\dos32a.exe" DOS4GW.EXE
```
Then if the game complains, you can easily undo everything:
```
C:\>cd\games\mygame
C:\games\mygame>del DOS4GW.EXE
C:\games\mygame>ren DOS4GW.BAK DOS4GW.EXE
```

## Internally

Some games embed `DOS4GW.EXE` inside the game's own EXE file (e.g. `mygame.exe`). It is a little more complicated in this case to make the game use DOS32A instead, but it is still well worth it. What you need to do in this case is:
1. (Optional) Back up the file that has `DOS4GW.EXE` embedded in it. This usually means the game's main EXE. For example, copy `mygame.exe` to `mygame.old` (make sure you use _**copy**_ and _**not rename**_).
2. You must now "set" a path ("8dot3" style!) for DOS32A (e.g. `set dos32a=c:\progra~1\dosbox\dos32a`)
3. Run `c:\progra~1\dosbox\dos32a\binw\sb /r mygame.exe`

That's it! DOS32A is now embedded in the game's EXE file instead of `DOS4GW.EXE`! If something goes wrong, just rename `mygame.old` to `mygame.exe`.

Due to the requirement to "set" a path, it's best to do all of this through the command prompt:
```
C:\>cd\games\mygame
C:\games\mygame>copy mygame.exe mygame.old
C:\games\mygame>set dos32a=c:\progra~1\dosbox\dos32a
C:\games\mygame>%dos32a%\binw\sb /r mygame.exe
```
`mygame.exe` now uses DOS32A internally.

Then if the game complains when you run `mygame.exe`, you can easily undo everything:
```
C:\>cd\games\mygame
C:\games\mygame>del mygame.exe
C:\games\mygame>ren mygame.old mygame.exe
```

[[Reference]]

[[Top]]

---

[archived website]: https://web.archive.org/web/20191222100014/http://download.narechk.net/dos32a-912-bin.zip
[DOS/32A]: https://web.archive.org/web/20191230061638/https://dos32a.narechk.net/index_en.html
[DOS/4GW]: https://en.wikipedia.org/wiki/DOS/4G
[ibiblio.org FreeDOS repository]: https://www.ibiblio.org/pub/micro/pc-stuff/freedos/files/distributions/1.2/repos/pkg-html/dos32a.html
[list of compatible games]: DOS-32A-compatibility-list
[Reference]: https://www.dosbox.com/wiki/TOOLS:DOS32A
[Top]: DOS-32A-How-To