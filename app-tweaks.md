# standalone emulators and apps

### pcsx 4 all
<details>
<summary><h4>Click to expand!<h4></summary>

- gpu settings
    - (hw) keep aspect: off
- core settings
    - hle emulated bios: off
    - set bios file: to external bios file
    - menu toggle combo: none (power will still work)
- TODO symlink cheats folder?
</details>

### regba
<details>
<summary>Click to expand!</summary>

- display settings
    - image scaling: hardware
- symlink to external bios file
    - `ln -s /media/sdcard/bios/gba_bios.bin ~/.gpsp/gba_bios.bin`
</details>

### openXcom
<details>
<summary>Click to expand!</summary>

- UFO files go in `/media/data/local/home/.openxcom/UFO`
- TFTD files go in `/media/data/local/home/.openxcom/TFTD`
- TODO symlink to external game files
- switch between them in the mods menu
    - [currently TFTD has problems with an invalid image format](https://github.com/OpenDingux/buildroot/issues/66)
</details>

### easyrpg
<details>
<summary>Click to expand!</summary>

- load `RPG_RT.exe` in game folders
- symlink to external rtp files
    - `ln -s /media/sdcard/bios/rtp/2000 ~/.easyrpg/rtp2k`
    - `ln -s /media/sdcard/bios/rtp/2003 ~/.easyrpg/rtp2k3`
</details>

### streets of rage remake
<details>
<summary>Click to expand!</summary>

- video options
    - vsync: yes
    - shadows: rounded (may help stability)
</details>

# retroarch

### folder settings
- bios: 
- file browser: 
- cores?:
- cache?:
- cheats
- vsync: on

### input settings -> hotkeys

### prboom config
- turn off 'look in parent folders for iwads'
- configure controls for analog

### tyrquake config
- configure controls for analog
