- [Introduction](#introduction)
- [Usage](#usage)
- [References](#references)

---
# Introduction

[Retropie](https://retropie.org.uk/) allows you to turn your Raspberry Pi, ODroid C1/C2, or PC into a retro-gaming machine. It builds upon Raspbian, EmulationStation, RetroArch and many other projects to enable you to play your favourite Arcade, home-console, and classic PC games with the minimum set-up. For power users it also provides a large variety of configuration tools to customise the system as you want.

RetroPie sits on top of a full OS, you can install it on an existing Raspbian, or start with the RetroPie image and add additional software later.

---
# Usage

**Note**: this script is far from being perfect! Feel free to adapt it to your needs. I'll provide no support for it.


Just copy/paste the below in a file named after `dosbox-staging.sh` that you must store at this location:

```
<home>/RetroPie-Setup/scriptmodules/emulators/
```

<details>
  <summary>Click to expand!</summary>

``` bash
#!/usr/bin/env bash

# This file is part of The RetroPie Project
#
# The RetroPie Project is the legal property of its developers, whose names are
# too numerous to list here. Please refer to the COPYRIGHT.md file distributed with this source.
#
# See the LICENSE.md file at the top-level directory of this distribution and
# at https://raw.githubusercontent.com/RetroPie/RetroPie-Setup/master/LICENSE.md
#

rp_module_id="dosbox-staging"
rp_module_desc="DOS emulator (enhanced DOSBox-Staging fork)"
rp_module_help="ROM Extensions: .bat .com .exe .sh .conf\n\nCopy your DOS games to $romdir/pc"
rp_module_licence="GPL2 https://github.com/dosbox-staging/dosbox-staging/blob/master/COPYING"
rp_module_section="exp"

function depends_dosbox-staging() {
    local depends=(build-essential automake libasound2-dev libpng-dev \
                 libsdl2-dev libsdl2-net-dev libopusfile-dev)
    depends_dosbox "${depends[@]}"
}

function sources_dosbox-staging() {
    #gitPullOrClone "$md_build" "https://github.com/dosbox-staging/dosbox-staging.git"
    gitPullOrClone "$md_build" "https://github.com/dosbox-staging/dosbox-staging.git" "kc/fps-pacing-1"
}

function build_dosbox-staging() {
    local params=()

    ! isPlatform "x11" && params+=(--disable-opengl)
    # add or override params from calling function
    params+=(CPPFLAGS="-DNDEBUG" CFLAGS="-O3 -march=native" CXXFLAGS="-O3 -march=native")
    params+=("$@")

    # Fluidsynth
    cd $md_build/contrib/static-fluidsynth
    make
    export FLUIDSYNTH_CFLAGS="-I/home/pi/RetroPie-Setup/tmp/build/dosbox-staging/contrib/static-fluidsynth/include -pthread -I/usr/include/glib-2.0 -I/usr/lib/arm-linux-gnueabihf/glib-2.0/include"
    export FLUIDSYNTH_LIBS="/home/pi/RetroPie-Setup/tmp/build/dosbox-staging/contrib/static-fluidsynth/lib/libfluidsynth.a -lgthread-2.0 -pthread -lglib-2.0 -lm"
    cd $md_build

    ./autogen.sh
    ./configure --prefix="$md_inst" "${params[@]}"
    make clean
    make -j$(nproc)
    md_ret_require="$md_build/src/dosbox"
}

function install_dosbox-staging() {
    make install
    md_ret_require="$md_inst/bin/dosbox"
}

function configure_dosbox-staging() {
#    configure_dosbox
    if [[ "$md_mode" == "install" ]]; then
        local config_path=$(su "$user" -c "\"$md_inst/bin/dosbox\" -writeconf")
    fi
}
```
</details>



Then launch **Retropie-Setup** as usual with the following command from your `<home>` directory:

```
$ sudo ./RetroPie-Setup/retropie_setup.sh
```

**Update** Retropie script from within the GUI and once done, navigate to `Manage Packages > Manage Experimental`. There you should see a `dosbox-staging` entry. Go for it and choose to `Install/Update from Source`. Compilation should go smooth (~7-8mn) and you'll have latest Fluidsynth enabled as well. The following directories and binary will be created:

```
/opt/retropie/emulators/dosbox-staging/share/
/opt/retropie/emulators/dosbox-staging/bin/
/opt/retropie/emulators/dosbox-staging/bin/dosbox <- DOSBox Staging binary
```

---
# References
* https://retropie.org.uk/forum/topic/25041/dosbox-official-thread
* https://github.com/dosbox-staging/dosbox-staging/issues/733