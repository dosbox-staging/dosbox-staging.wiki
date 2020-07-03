# Description

Instant-launch would take place when DOSBox-Staging is started with an executable (`.bat`, `.com`, or `.exe`) on its command-line. Instant-launch would skip all DOSBox-specific visual output (logos / banners / other messages). This feature would also set the video-mode to whatever the game has requested, straight-away, without any prior video modes being set.

Motivations for instant-launch are to fall in-line with all other high-quality emulators that simply "_get out of the way and start your game_", such as those supported on [RetroPie](https://retropie.org.uk/). Also to match the experience in real DOS. When you launch a game from the command prompt, Microsoft does not insert pre-popup fanfare before the game starts up. This feature should eliminate visual redundancy. If the user launches multiple games in short succession, these screens act as unavoidable redundancy to the user's experience.

# Usage

DOSBox-Staging is introducing the `Startup Verbosity` parameter which can be found within the [dosbox.conf](https://github.com/dosbox-staging/dosbox-staging/wiki/Config-file-examples) file. It's designed to help users to chose a verbosity level.

![](https://user-images.githubusercontent.com/1557255/86316323-4ea9ad80-bbe1-11ea-82a3-f06b9bed51bf.png)

Graphically, this corresponds to:

| Level | Show Splash Window | Show Welcome Banner | Show pre-executable stdout | Program Display |
| :---: | :---: | :---: | :---: | :---: |
| High | ![](https://user-images.githubusercontent.com/1557255/86315555-3fc1fb80-bbdf-11ea-8e8d-b58518eed405.png) | ![](https://user-images.githubusercontent.com/1557255/86315556-405a9200-bbdf-11ea-803e-5889b165dcfd.png)| ![](https://user-images.githubusercontent.com/1557255/86316012-8ebc6080-bbe0-11ea-946e-7fd17755a0ce.png)| ![](https://user-images.githubusercontent.com/1557255/86315559-40f32880-bbdf-11ea-9623-7eededf7e073.png)|
| Medium | no | ![](https://user-images.githubusercontent.com/1557255/86315556-405a9200-bbdf-11ea-803e-5889b165dcfd.png)| ![](https://user-images.githubusercontent.com/1557255/86316012-8ebc6080-bbe0-11ea-946e-7fd17755a0ce.png)| ![](https://user-images.githubusercontent.com/1557255/86315559-40f32880-bbdf-11ea-9623-7eededf7e073.png)|
| Low | no | no | ![](https://user-images.githubusercontent.com/1557255/86316012-8ebc6080-bbe0-11ea-946e-7fd17755a0ce.png)| ![](https://user-images.githubusercontent.com/1557255/86315559-40f32880-bbdf-11ea-9623-7eededf7e073.png)|
| Silent | no | no | no | ![](https://user-images.githubusercontent.com/1557255/86315559-40f32880-bbdf-11ea-9623-7eededf7e073.png)|


### '_high_' startup verbosity is default

This guarantees the existing verbose behavior is retained for new users, while allowing experienced users to dial back the verbosity if they wish.

### '_auto_' startup verbosity is available

`auto` is also available, which is equivalent to `high` if DOSBox-Staging was not passed an executable, and `low` if it was.
What is pre-executable stdout?

This is non-executable stdout constructed by dosbox prior to launching an executable or batch-file.

For example, even when you give dosbox a straight executable to launch, ie: dosbox duke1/dn1.exe, it still generates the following stdout which requires setting a graphical text mode window:


# References
* https://github.com/dosbox-staging/dosbox-staging/issues/139
* https://github.com/dosbox-staging/dosbox-staging/pull/477
