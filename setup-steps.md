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
1) format fat32 without a label*
    - win: `fat32format` will format without a label
    - mac: `disk utility` will force you to set a label
        - you can use a windows computer "view properties" to remove the label
    - \* MAC NOTE: these instructions assume no label but you can make it work with a label
        - anywhere `/media/sdcard` is referenced, substitute `sdcard` with your card label
        - edit pybackup app config (see app tweaks page)
    - TODO verify sdcard is mounted as the label name, external apps still work
1) root folders
    - `apps`
    - `bios`
    - `backups`
    - `roms`
1) populate `roms` and `bios` folders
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
1) add standalone apps into `/media/sdcard/apps`
1) see app tweaks page for further customization

## install retroarch
1) retroarch.opk -> `/media/sdcard/apps`
1) .retroarch folder -> `/media/data/local/home`
1) polygraf .so files -> `/media/data/local/home/.retroarch/cores`
1) see app tweaks page for further customization

## install simplemenu
