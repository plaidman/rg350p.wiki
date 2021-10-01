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
- fix for some games using dynarec (vagrant story)
    - create a save point before the crash
    - switch to core type: int
    - load save point
    - get past crash
    - create another save point
    - return back to core type: rec
    - load the new save point
---
</details>

<details>
<summary><b><u>
  open xcom
</u></b></summary>

- install game files on sd card
    - `/media/sdcard/roms/xcom/ufo`
    - `/media/sdcard/roms/xcom/tftd`
- symlink to external game files
    - `ln -s /media/sdcard/roms/xcom/ufo ~/.openxcom/UFO`
    - `ln -s /media/sdcard/roms/xcom/tftd ~/.openxcom/TFTD`
- switch between them in the mods menu
---
</details>

<details>
<summary><b><u>
  easyrpg
</u></b></summary>

- in file selector, choose `RPG_RT.exe`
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

- TODO: update .ini and upload to github
- if your sdcard has a label
    - edit `/media/data/local/home/.py_backup/config.ini`
    - change the `destination_directory` to where your SD card is mounted
---
</details>

<details>
<summary><b><u>
  super mario 64 port
</u></b></summary>

- update `~/.sm64-port/sm64config.txt`
    - fullscreen true
    - key_a 312
    - key_b 42
    - key_r 15
    - key_z 14
---
</details>

# retroarch

## mandatory settings

<details>
<summary><b><u>
  input settings -> hotkeys
</u></b></summary>

- confirm quit: on
- menu toggle: none (power will work)
- hotkey enable: select
- fast forward (hold): R-stick right
- slow motion (toggle): R1
- load state: L2
- save state: L1
- quit: start
- rewind: R-stick left
- show fps: R3
---
</details>

<details>
<summary><b><u>
  directory settings
</u></b></summary>

- system/bios: `/media/sdcard/bios`
- file browser: `/media/sdcard/roms`
- cache: `/tmp`
---
</details>

## optional settings

<details>
<summary><b><u>
  ui colors
</u></b></summary>

- show advanced settings: on
- appearance
    - menu color theme: `solarized dark`, `tango dark`, `gruvbox dark`
---
</details>

<details>
<summary><b><u>
  show fps
</u></b></summary>

- on-screen notifications: on
- notitification visibility
    - display framerate: on
---
</details>

<details>
<summary><b><u>
  enable rewind support
</u></b></summary>

- frame throttle
    - rewind support: on
    - rewind frames: 20
---
</details>

## core settings

<details>
<summary><b><u>
  prboom
</u></b></summary>

- requires a [bios file](https://docs.libretro.com/library/prboom/)
- turn off 'look in parent folders for iwads'
- configure controls for analog
- swap fire button to R1
- turn on rumble
- sigil & doom must be in a folder by themselves
    - otherwise sigil will try to load plutonium as its iwad
---
</details>

<details>
<summary><b><u>
  tyrquake
</u></b></summary>

- configure controls for analog
---
</details>

<details>
<summary><b><u>
  reminiscence
</u></b></summary>

- load .lev files
---
</details>

<details>
<summary><b><u>
  fceumm
</u></b></summary>

- advanced system options: on
    - restart the core
- overclock: on
- crop overscan: on
---
</details>

<details>
<summary><b><u>
  mame 2003 and plus
</u></b></summary>

- tate mode right analog stick
---
</details>

<details>
<summary><b><u>
  gambatte
</u></b></summary>

- gb colorization: auto
- internal palette: gb - pocket
---
</details>

<details>
<summary><b><u>
  scummvm
</u></b></summary>

- [libretro docs](https://docs.libretro.com/library/scummvm/)
    - requires a bios file
    - some recommended initial main menu config
    - some recommended setup per game
---
</details>
