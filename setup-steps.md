## primary SD card
1) install the base image
    - [350m](https://github.com/retrogamehandheld/rg350m/wiki/Firmware-and-software-updates)
    - [350/p](https://github.com/retrogamehandheld/RG-350/wiki/Firmware-and-Software-Updates)
1) expand ext4 partition
    - TODO link here

## secondary SD card
1) format fat32 without a label
    - [fat32format](http://ridgecrop.co.uk/index.htm?guiformat.htm)
1) root folders
    - `apps`
    - `bios`
    - `backups`
    - `roms`
    - TODO others?
1) populate `roms` and `bios` folders
1) populate `apps` folder
    - opendingux beta
    - // simplemenu
    - // retroarch installer
    - // emulators
    - // native games

## startup the device
1) run the `OS Update` app
    - it'll automatically reboot
    - first reboot may take a long time
1) toggle ethernet type
    - set to `RNDIS` then back to `ECM`
1) delete non-beta apps through ssh
    - everything from /media/data/apps except
        - `ffplay-gcw0.opk`
        - `performance.opk`
        - `gmu.opk`
    - delete `/media/data/local/share/xmame`
    - clean up `~/.gmenu2x/sections`

- does ffplay get deleted with ffplay-sub? try moving that opk file to ~ and see what else gets deleted

## simplemenu

## retroarch