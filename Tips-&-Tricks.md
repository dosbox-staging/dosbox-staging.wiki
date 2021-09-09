- [Shortcuts](#shortcuts)

---
# Shortcuts

thanks to @es20490446e for sharing!

If you want to **omit** having to enter commands into DosBox each time you run a program, you can create a shortcut that does everything automatically.

For that create a shortcut with its **target** set as:

```ini
"[pathToDosboxExe]" "[pathToProgramExe]" -fullscreen -exit
```

If the program requires **disk images** to work (.iso, .cue, .gog), set the target as this instead:

```ini
"[pathToDosboxExe]" -c "mount c [pathToProgramDir]" -c "imgmount d [listOfPathsToDiskImages] -t iso" [programExeName] -fullscreen -exit
```

[[Top](Tips-&-Tricks)]

---