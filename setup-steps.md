## tools needed
- [partition manager (win)](https://www.paragon-software.com/free/pm-express/)
- [fat32format (win)](http://ridgecrop.co.uk/index.htm?guiformat.htm)
- [usb image tool (win)](https://www.alexpage.de/usb-image-tool/)
- [ApplePi-Baker (mac)](https://www.tweaking4all.com/hardware/raspberry-pi/applepi-baker-v2/)
- any images or opk files from the [software list](https://github.com/plaidman/rg350p/wiki/software)

## primary SD card
1) install the base image
    - use `applePi baker` or `usb image tool`
1) expand ext4 partition
    - use `applePi baker` or `partition magic`

## secondary SD card
1) format fat32 without a label
    - use `fat32format` (windows only)
    - I haven't been able to figure out a mac solution
    - TODO test if this works with a label - it'll work except the symlinks need to be changed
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

## install retroarch
1) retroarch.opk -> `/media/sdcard/apps`
1) .retroarch folder -> `/media/data/local/home`
1) polygraf .so files -> `/media/data/local/home/.retroarch/cores`
    - TODO maybe move cores into secondary card?
    - might be easier to update those with the apps
1) follow configs in the app tweaks page

## install simplemenu
