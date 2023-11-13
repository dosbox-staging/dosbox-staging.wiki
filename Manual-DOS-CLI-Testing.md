This page is for manual internal command line interface (the shell, the builtin commands, packaged "external" programs, etc.) tests. Unit tests are generally preferred, but sometimes manual tests are required either due to the inherent nature of the tests, or the implementation not being in a testable state.

# FOR Command

## Wildcard Matching

Ensure that any instances of wildcards (* and ?) in the for command's string set properly expand to the expected files in the current directory.

Examples:

`FOR %C IN (*.TXT) DO ECHO %C` -> Echoes all .TXT files in the current directory.

`FOR %C IN (A??.*) DO ECHO %C` -> Echoes all files in the current directory which start with 'A', and which have a name of at MOST 3 characters and an extension.