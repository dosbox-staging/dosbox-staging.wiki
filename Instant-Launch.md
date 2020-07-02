### References
https://github.com/dosbox-staging/dosbox-staging/issues/139

https://github.com/dosbox-staging/dosbox-staging/pull/477

Instant-launch would take place when DOSBox is started with an executable (.bat, .com, or .exe) on its command-line. ie: dosbox rungame.bat

Instant-launch would:

    skip all DOSBox-specific visual output (logos / banners / other messages)
    set the video-mode to whatever the game has requested, straight-away, without any prior video modes being set

If no executable is provided, DOSBox would start in interactive-mode, per its existing behavior:

    display the logo
    display the help banner
    display any other DOSBox-specific content
    deposit the user at the DOS command prompt

Motivations for instant-launch are:

    to fall in-line with all other high-quality emulators that simply "get out of the way and start your game", such as those supported on RetroPie.
    to match the experience in real DOS. When your launch a game from the command prompt, Microsoft does not insert pre-popup fanfare before the game starts up.
    to eliminate visual redundancy. If the user launches multiple games in short succession, these screens act as unavoidable redundancy to the user's experience.
