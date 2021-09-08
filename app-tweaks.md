# standalone emulators and apps

## pcsx 4 all
- gpu settings
    - (hw) keep aspect: off
- core settings
    - hle emulated bios: off
    - skip bios logos: off
    - set bios file: to external bios file
    - menu toggle combo: none (power will still work)
- optional settings
    - dithering: on (looks better but may cause slowdown)
    - frameskip: Auto or 0 (for games that don't run well)

## regba
- display settings
    - image scaling: hardware
    - color correction: on
    - interframe blending: on (lcd ghosting)
    - frame skipping: Auto or 0
- input settings
    - l-analog in-game binding: gba d-pad
- hotkeys
    - fast forward while held: R2
- symlink to external bios file
    - `ln -s /media/sdcard/bios/gba_bios.bin ~/.gpsp/gba_bios.bin`

## pocket snes
- TODO

## streets of rage remake
- TODO key combination for opendingux mouse mode

## openXcom
- UFO files go in `/media/data/local/home/.openxcom/UFO`
- TFTD files go in `/media/data/local/home/.openxcom/TFTD`
- TODO symlink to external game files
- switch between them in the mods menu
    - currently TFTD has problems with an invalid image format

## easyrpg
- load `RPG_RT.exe` in game folders
- symlink to external rtp files
    - `ln -s /media/sdcard/bios/rtp/2000 ~/.easyrpg/rtp2k`
    - `ln -s /media/sdcard/bios/rtp/2003 ~/.easyrpg/rtp2k3`

# retroarch

## folder settings
TODO

## input settings
TODO

## prboom config
- turn off 'look in parent folders for iwads'
- configure controls for analog

## tyrquake config
- configure controls for analog
