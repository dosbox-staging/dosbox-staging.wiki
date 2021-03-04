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

#
# Version for v0.77 onwards: geared towards meson build toolchain
#
# Note: Won't work with dosbox-staging v0.76 or earlier
#
rp_module_id="dosbox-staging"
rp_module_desc="DOS emulator (enhanced DOSBox-Staging fork)"
rp_module_help="ROM Extensions: .bat .com .exe .sh .conf\n\nCopy your DOS games to $romdir/pc"
rp_module_licence="GPL2 https://github.com/dosbox-staging/dosbox-staging/blob/master/COPYING"
rp_module_section="exp"

function depends_dosbox-staging() {
    local depends=(build-essential automake libasound2-dev libpng-dev \
                 libsdl2-dev libsdl2-net-dev libopusfile-dev meson ninja-build)
    depends_dosbox "${depends[@]}"
}

function sources_dosbox-staging() {
    # Master branch
    gitPullOrClone "$md_build" "https://github.com/dosbox-staging/dosbox-staging.git"

    # Specific branch for pi4 (throttling)
    #gitPullOrClone "$md_build" "https://github.com/dosbox-staging/dosbox-staging.git" "kc/fps-pacing-1"
}

function build_dosbox-staging() {
    # should be obsolete once Fluidsynth 2.x exists as Raspberry OS package
    cd "$md_build/contrib/static-fluidsynth"
    make -j $(nproc)
    # use pkg-config
    export PKG_CONFIG_PATH="${md_build}/contrib/static-fluidsynth/fluidsynth/build"

    cd "$md_build"
    meson setup -Dbuildtype=release build
    ninja -C build
}

function install_dosbox-staging() {
    mkdir -p "$md_inst/bin"
    cp "$md_build/build/dosbox" "$md_inst/bin/"

    # should be obsolete once libmt32emu 2.x exists as Raspberry OS package
    cp "$md_build/build/subprojects/munt-libmt32emu_2_4_2/libmt32emu.so" "/usr/local/lib"
    ldconfig

    md_ret_require="$md_inst/bin/dosbox"
}

function configure_dosbox-staging() {
    local launcher_name="+Start DOSBox-staging.sh"
    local def="0"

    mkRomDir "pc"
    rm -f "$romdir/pc/$launcher_name"
    if [[ "$md_mode" == "install" ]]; then
        cat > "$romdir/pc/$launcher_name" << _EOF_
#!/bin/bash
#
# if present
#   /home/pi/.config/dosbox/dosbox-staging-git.conf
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

"$md_inst/bin/dosbox" "\${params[@]}"
_EOF_
        chmod +x "$romdir/pc/$launcher_name"
        chown $user:$user "$romdir/pc/$launcher_name"

        local config_path=$(su "$user" -c "\"$md_inst/bin/dosbox\" -printconf")
        if [[ -f "$config_path" ]]; then
                iniConfig "=" "" "$config_path"
                iniSet "fullscreen" "true"
                iniSet "fullresolution" "desktop"
                iniSet "output" "texturenb"
                iniSet "cycles" "25000"
                iniSet "mididevice" "fluidsynth"
        fi
    fi

   addEmulator "$def" "$md_id" "pc" "bash $romdir/pc/${launcher_name// /\\ } %ROM%"
   addSystem "pc"
}
```
</details>


Then launch **Retropie-Setup** as usual with the following command:

```
$ sudo ./RetroPie-Setup/retropie_setup.sh
```

From within the GUI navigate to `Manage Packages > Manage Experimental`. There you should see a `dosbox-staging` entry. Go for it and choose to `Install/Update from Source`. Compilation should go smooth (~7-8mn on a pi4) and you'll have latest Fluidsynth and Munt libraries built as well.

Alternatively you may choose the shortcut:

```
$ sudo ./RetroPie-Setup/retropie_packages.sh dosbox-staging
```

**Note**: the above script handles the addition of an entry to the `<Retropie>/configs/pc/emulators.cfg` file and also puts a launcher file in `<home>/RetroPie/roms/pc`, named `+Start DOSBox-staging.sh`.

You will find the DOSBox Staging binary in:

```
/opt/retropie/emulators/dosbox-staging/bin/
/opt/retropie/emulators/dosbox-staging/bin/dosbox <- DOSBox Staging binary
```

The Fluidsynth and Munt libraries will be copied over `/usr/local/lib`.

You may now want to instruct Retropie to pick DOSBox Staging as default. To do that first open the following file `<Retropie>/configs/pc/emulators.cfg` and modify it this way (note the `default =` keyword):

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