- [Introduction](#introduction)
- [Usage](#usage)
- [References](#references)

---
# Introduction

[Retropie](https://retropie.org.uk/) allows you to turn your Raspberry Pi, ODroid C1/C2, or PC into a retro-gaming machine. It builds upon Raspberry OS, EmulationStation, RetroArch and many other projects to enable you to play your favourite Arcade, home-console, and classic PC games with the minimum set-up. For power users it also provides a large variety of configuration tools to customise the system as you want.

RetroPie sits on top of a full OS, you can install it on an existing Raspberry OS environment, or start with the RetroPie image and add additional software later.

---
# Usage

**Note**: this script is far from being perfect! Feel free to adapt it to your needs. I'll provide no support for it.


Just copy/paste the below in a file named after `dosbox-staging.sh` that you must store at this location:

```
<home>/RetroPie-Setup/scriptmodules/emulators/
```

<details>
  <summary>Show me the script!</summary>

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
rp_module_desc="modern DOS/x86 emulator focusing on ease of use"
rp_module_help="ROM Extensions: .bat .com .exe .sh .conf\n\nCopy your DOS games to $romdir/pc"
rp_module_licence="GPL2 https://raw.githubusercontent.com/dosbox-staging/dosbox-staging/master/COPYING"
rp_module_repo="git https://github.com/dosbox-staging/dosbox-staging.git master"
rp_module_section="exp"

function depends_dosbox-staging() {
    getDepends build-essential cmake libasound2-dev libglib2.0-dev libopusfile-dev libpng-dev libsdl2-dev libsdl2-net-dev meson ninja-build
}

function sources_dosbox-staging() {
    gitPullOrClone
}

function build_dosbox-staging() {
    local params=(-Dbuildtype=release -Ddefault_library=static)

    # Fluidsynth (static)
    cd "$md_build/contrib/static-fluidsynth"
    make
    export PKG_CONFIG_PATH="${md_build}/contrib/static-fluidsynth/fluidsynth/build"

    cd "$md_build"
    meson setup "${params[@]}" build
    ninja -C build

    md_ret_require=(
        "$md_build/build/dosbox"
    )
}

function install_dosbox-staging() {
    md_ret_files=(
        'build/dosbox'
        'COPYING'
        'README'
    )
}

function configure_dosbox-staging() {
    local launcher_name="+Start DOSBox-Staging.sh"
    local config_filename="dosbox-staging.conf"

    mkRomDir "pc"
    rm -f "$romdir/pc/$launcher_name"
    if [[ "$md_mode" == "install" ]]; then
        cat > "$romdir/pc/$launcher_name" << _EOF_
#!/usr/bin/env bash
#
# if present
#   /home/$user/.config/dosbox/$config_filename
# will be used as primary config
#
params=("\$@")
if [[ -z "\${params[0]}" ]]; then
    params=(-c "@MOUNT C $romdir/pc -freesize 1024" -c "@C:")
elif [[ "\${params[0]}" == *.sh ]]; then
    bash "\${params[@]}"
    exit
elif [[ "\${params[0]}" == *.conf ]]; then
    params=(-userconf -conf "\${params[@]}")
else
    params+=(-exit)
fi

"$md_inst/dosbox" "\${params[@]}"
_EOF_
        chmod +x "$romdir/pc/$launcher_name"
        chown $user:$user "$romdir/pc/$launcher_name"

        local config_path=$(su "$user" -c "\"$md_inst/dosbox\" -printconf")
        if [[ -f "$config_path" ]]; then
            iniConfig " = " "" "$config_path"
            if isPlatform "rpi"; then
                iniSet "fullscreen" "true"
                iniSet "fullresolution" "desktop"
                iniSet "output" "texturenb"
                iniSet "core" "dynamic"
                iniSet "cycles" "25000"
            fi
        fi
    fi

    moveConfigFile "$home/.config/dosbox/$config_filename" "$md_conf_root/pc/$config_filename"

    addEmulator 0 "$md_id" "pc" "bash $romdir/pc/${launcher_name// /\\ } %ROM%"
    addSystem "pc"
}
```
</details>


Then launch **Retropie-Setup** as usual with the following command:

```
$ sudo ./RetroPie-Setup/retropie_setup.sh
```

From within the GUI navigate to `Manage Packages > Manage Experimental`. There you should see a `dosbox-staging` entry. Go for it and choose to `Install/Update from Source`. Compilation should go smooth (~7-8mn on a pi4) and you'll have latest Fluidsynth and Munt libraries built-in as well.

Alternatively you may choose the shortcut:

```
$ sudo ./RetroPie-Setup/retropie_packages.sh dosbox-staging
```

**Note**: the above script handles the addition of an entry to the `<Retropie>/configs/pc/emulators.cfg` file and also puts a wrapper in `<home>/RetroPie/roms/pc`, named after `+Start DOSBox-staging.sh`.

You will find the DOSBox Staging binary under:

```shell
/opt/retropie/emulators/dosbox-staging/COPYING
/opt/retropie/emulators/dosbox-staging/dosbox <- DOSBox Staging binary
/opt/retropie/emulators/dosbox-staging/README
/opt/retropie/emulators/dosbox-staging/retropie.pkg
```

You may now want to instruct Retropie to pick DOSBox Staging as default - in case you have other forks installed. To do that open the following file `<Retropie>/configs/pc/emulators.cfg` and modify it this way (note the `default =` keyword):

``` ini
dosbox = "bash /home/pi/RetroPie/roms/pc/+Start\ DOSBox.sh %ROM%"
dosbox-staging = "bash /home/pi/RetroPie/roms/pc/+Start\ DOSBox-staging.sh %ROM%"
default = "dosbox-staging"
```

---
# References
* https://retropie.org.uk/forum/topic/25041/dosbox-official-thread
* https://github.com/dosbox-staging/dosbox-staging/issues/733
* [Migration to Meson #854](https://github.com/dosbox-staging/dosbox-staging/issues/854)