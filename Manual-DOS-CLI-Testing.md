This page is for manual internal command line interface (the shell, the builtin commands, packaged "external" programs, etc.) tests. Unit tests are generally preferred, but sometimes manual tests are required either due to the inherent nature of the tests, or the implementation not being in a testable state.

# FOR Command

## Wildcard Matching

Ensure that any instances of wildcards (* and ?) in the for command's string set properly expand to the expected files in the current directory.

Examples:

`FOR %C IN (*.TXT) DO ECHO %C` -> Echoes all .TXT files in the current directory.

`FOR %C IN (A??.*) DO ECHO %C` -> Echoes all files in the current directory which start with 'A', and which have a name of at MOST 3 characters and an extension.

# RENAME Command

## Wildcard Matching

Wildcards are handled in both source and target of the rename.  For the source, it collects a list of all files that match the wildcard in a fairly obvious manner (should be identical to the FOR command above).

Wildcards are expanded separately for the name and the extension.

It's a little tricky to explain how it expands the target wildcards so best to show examples.

Examples (these have been tested in both Dosbox Staging and real MS-DOS 6.22 via 86Box):

`ren gamemaps.a test*.b` -> file gets renamed to `testmaps.b`

`ren *.a *.b` -> changes extensions of all .a files to .b

`ren a.exe test*` -> file gets renamed to `test` (the `a` gets dropped since `test` is longer. the extension also gets dropped because there was no `.` in the target).

`ren gamemaps.a test*foo.c` -> file gets renamed to `testmaps.c` (anything after a `*` (`foo` in this case) gets ignored, extension gets changed as that is expanded separately from the name).

`ren gamemaps.a ?test?.*` -> file gets renamed to `gtesta.a`(`?` expands to a single character from the source in the same position. `.*` keeps the file extension the same).