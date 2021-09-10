# standalone emulators and apps

<details>
<summary><b><u>
  pcsx4all
</u></b></summary>

- gpu settings
    - (hw) keep aspect: off
- core settings
    - hle emulated bios: off
    - set bios file: to external bios file
    - menu toggle combo: none (power will still work)
- optional
    - TODO: dithering and frameskip
---
</details>

<details>
<summary><b><u>
  regba
</u></b></summary>

- display settings
    - image scaling: hardware
- optional
    - TODO: hotkeys and analog sticks
- symlink to external bios file
    - `ln -s /media/sdcard/bios/gba_bios.bin ~/.gpsp/gba_bios.bin`
---
</details>

<details>
<summary><b><u>
  open xcom
</u></b></summary>

- UFO files go in `/media/data/local/home/.openxcom/UFO`
- TFTD files go in `/media/data/local/home/.openxcom/TFTD`
- TODO symlink to external game files
- switch between them in the mods menu
    - [currently TFTD has problems with an invalid image format](https://github.com/OpenDingux/buildroot/issues/66)
---
</details>

<details>
<summary><b><u>
  easyrpg
</u></b></summary>

- load `RPG_RT.exe` in game folders
- symlink to external rtp files
    - `ln -s /media/sdcard/bios/rtp/2000 ~/.easyrpg/rtp2k`
    - `ln -s /media/sdcard/bios/rtp/2003 ~/.easyrpg/rtp2k3`
---
</details>

<details>
<summary><b><u>
  streets of rage remake
</u></b></summary>

- video options
    - vsync: yes
- optional
    - shadows: rounded (may help stability)
---
</details>

<details>
<summary><b><u>
  pybackup
</u></b></summary>

- if your sdcard has a label
    - edit `/media/data/local/home/.py_backup/config.ini`
    - change the `destination_directory` to where your SD card is mounted
---
</details>

<details>
<summary><b><u>
  super mario 64 port
</u></b></summary>

- sm64config.txt
    - fullscreen true
    - key_a 312
    - key_b 42
    - key_r 15
    - key_z 14
---
</details>

# retroarch

## mandatory settings

### directory settings
- system/bios: `/media/sdcard/bios`
- file browser: `/media/sdcard/roms`
- cache: `/tmp`

### input settings -> hotkeys
- TODO

## optional settings

### better ui colors
- show advanced settings: on
- appearance
    - menu color theme: `solarized dark`, `tango dark`, `gruvbox dark`

### show fps
- on-screen notifications: on
- notitification visibility
    - display framerate: on

### enable rewind support
- frame throttle
    - rewind support: on
    - rewind frames: 20

## core settings

### prboom config
- turn off 'look in parent folders for iwads'
- configure controls for analog
- swap fire button to R1
- turn on rumble
- tnt & plutonium can't go in the same directory as sigil & doom
    - otherwise sigil will try to load plutonium as its iwad

### tyrquake config
- configure controls for analog

### reminiscence
- load .lev files

### mame2003 and plus
- make a tate mode controller profile