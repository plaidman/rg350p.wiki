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
    - use `disk utility` or `fat32format`
    - see the [notes section](https://github.com/plaidman/rg350p/wiki/notes#why-do-i-need-to-use-an-unlabeled-sd-card) for details about using a labeled sd card
1) root folders
    - `apps`, `bios`, `backups`, `roms`
1) populate `roms` and `bios` folders
1) add opendingux beta .opk file to `apps`

## startup the device
1) run the `OS Update` app
    - it'll automatically reboot
    - first reboot may take a long time
1) set time with the clock app
1) set no-password mode in the password app
1) toggle usb mode to Ethernet -> ECM
1) adjust minimum volume
    - `sudo cp /etc/init.d/S90volume.sh /usr/local/etc/init.d/`
    - add `/usr/bin/amixer set Headphones 10` to the Start case
1) (optional) delete non-beta apps through ssh/sftp
    - everything from `/media/data/apps/`
    - delete `/media/data/local/share/xmame`
        - sudo password is `od`
    - delete `/media/data/local/share/OpenBOR`
        - sudo password is `od`
    - clean up `/media/data/local/home/.gmenu2x/sections/`
    - clean up hidden `.*` config folders in `/media/data/local/home/`
1) add standalone apps into `/media/data/apps/` or `/media/sdcard/apps/`
1) see [app tweaks](https://github.com/plaidman/rg350p/wiki/app-tweaks#standalone-emulators-and-apps) page for further customization

## install retroarch
1) retroarch.opk -> `/media/data/apps/`
1) .retroarch folder -> `/media/data/local/home/`
1) polygraf .so files -> `/media/data/local/home/.retroarch/cores/`
1) see [app tweaks](https://github.com/plaidman/rg350p/wiki/app-tweaks#retroarch) page for further customization

## install simplemenu
**NOTE** These steps are very dependent on binary/.opk/.sh/.fgl locations and names. please double check and verify that everything matches or it will break. Some of the default locations may have version numbers removed.
1) retroarch bin file -> `/media/data/local/bin`
    - `chmod +x retroarch_rg350_odbeta`
1) [retroarch.sh .so wrapper script](https://github.com/plaidman/rg350p/blob/main/simplemenu/retroarch.sh) -> `/media/data/local/bin`
    - `chmod +x retroarch.sh`
1) simplemenu .opk file -> `/media/data/apps`
1) run the simplemenu app once to create default configs
1) add a `links` folder to `/media/sdcard/`
    - add .fgl folders/files into the `links` folder, with [this file structure](https://github.com/plaidman/rg350p/tree/main/simplemenu/links)
1) remove all .ini files from `/media/data/local/home/.simplemenu/section_groups/`
1) add [systems.ini](https://github.com/plaidman/rg350p/blob/main/simplemenu/section_groups/systems.ini) file into `/media/data/local/home/.simplemenu/section_groups/`
1) add [loading.png](https://github.com/plaidman/rg350p/blob/main/simplemenu/loading.png) to `/media/data/local/share/opendingux/`
    - you may have to create the `opendingux` directory
    - file should be named `loading.png`
    - restart the device for the new loading screen to take effect
1) add themes to theme folders

## skraper to scrape for boxarts
1) use the wizard, then add any additional missing systems
1) game list -> gamelist type: `none`
1) media
    - delete 2nd media type
    - media type: `image`
    - output folder: %ROMROOTFOLDER%\media
    - resize width to: `300`
    - resize height to: `300`
    - keep image ratio
    - gamelist link: `no link`
1) miscellaneous -> regions: `us,wor,eu,jp,ss`