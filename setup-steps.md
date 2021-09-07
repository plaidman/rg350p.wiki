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
    - `cheats`
1) populate `roms`, `bios`, `cheats` folders
1) add opendingux beta .opk file to `apps`

## startup the device
1) run the `OS Update` app
    - it'll automatically reboot
    - first reboot may take a long time
1) toggle usb mode to Ethernet -> ECM
1) delete non-beta apps through ssh/sftp
    - everything from `/media/data/apps/`
    - delete `/media/data/local/share/xmame`
    - clean up `/media/data/local/home/.gmenu2x/sections/`
    - clean up hidden `.*` config folders in `/media/data/local/home`
1) add apps into `/media/sdcard/apps`
1) reboot device

## simplemenu

## retroarch