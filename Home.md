# guides
- [adam readme](https://github.com/eduardofilo/RG350_adam_image/blob/master/README.md)
- [rgc 350 starter guide, for themes](https://retrogamecorps.com/2021/08/20/rg350-rg280-series-starter-guide/)
- [rgc simplemenu guide, for themes](https://retrogamecorps.com/2020/08/19/guide-simplemenu-on-the-rg350/#Configure)
- [Mario 64 Port, for key remap](https://retrogamecorps.com/2020/10/26/super-mario-64-port-for-rg350-devices/)
- [adam hotkey reference](https://github.com/plaidman/rg350p/blob/main/Adam.Image.Cheatsheet.v1.1a.pdf)

---

# tweaks

## delete mac ._ files via ssh
- `find -type f -name '._*'` to verify files to delete
- `find -type f -name '._*' -print0 | xargs -0 rm -rf` to execute the delete

## prboom config
- turn off 'look on parent folders for iwads'
- configure controls for analog

## tyrquake config
- configure controls for analog

---

# FAQ

## ssh/sftp doesn't connect
- In the `usb mode` app choose RNDIS, then switch it back to ECM.
- You must connect through a USB C-to-A cable, not directly to the computer through USB C-to-C.

## why am I not using adam
- adam is opinionated about roms folder names, setting them on every boot
- adam is opinionated about simplemenu config
- if I'm going to reconfigure everything anyway, I might as well start from scratch
- doing it myself will teach me a lot more about opendingux than a prebuilt image

---

# software

|name|version|notes|
|:---|:------|:----|
|[RG3350/p Base Image](https://github.com/retrogamehandheld/RG-350/wiki/Firmware-and-Software-Updates)|23-Oct-2019||
|[RG3350m Base Image](https://github.com/retrogamehandheld/rg350m/wiki/Firmware-and-software-updates)|||
|[OpenDingux Beta](http://od.abstraction.se/opendingux/latest/)|04-Sep-2021||
|[SimpleMenu](https://github.com/fgl82/simplemenu)|||
|[RA Installer](https://github.com/eduardofilo/RG350_auto_ra_installer)||use both official and poligraf|
|[FBA](https://github.com/plrguez/fba-sdl/releases/latest)|||
|[PCSX4All JDG](https://github.com/jdgleaver/RG350_pcsx4all/releases/latest)|||
|[PCSX4All blabla](https://gitlab.com/gameblabla/gameblabla-releases/-/blob/master/opk/gcw0/pcsx4all_gcw0.opk)|||
|[PocketSNES](https://github.com/m45t3r/PocketSNES/releases/latest)|||
|[ReGBA](https://github.com/jdgleaver/ReGBA/releases/latest)|||
|[Tac08](https://0xcafed00d.itch.io/tac08-rg350)|||
|[Fake-08](https://gitlab.com/gameblabla/gameblabla-releases/-/blob/master/opk/gcw0/fake08_gcw0.opk)|||
|[VbEmu](https://gitlab.com/gameblabla/gameblabla-releases/-/blob/master/opk/gcw0/vbemu_gcw0.opk)|||
|[Commander](https://github.com/od-contrib/commander)|||
|[PyBackup](https://github.com/eduardofilo/RG350_py_backup)|||
|[Mario 64 Port](https://retrogamecorps.com/2020/10/26/super-mario-64-port-for-rg350-devices/)|01-Sep-2021||
|[Streets of Rage Remake](https://drive.google.com/open?id=1cKkZOzmYBQoocJadpLo2i8eDItSNAwCU)|v5.1||
|OpenBOR|||
|[EasyRPG](https://gitlab.com/gameblabla/gameblabla-releases/-/blob/master/opk/gcw0/EasyRPG_gcw0_rg350.opk)|||
|[Comic Book Theme 240p](https://github.com/retrogamecorps/ComicBook320x240)|||
|[Comic Book Theme 480p](https://github.com/retrogamecorps/ComicBook)|||
|[SimUI Theme](https://github.com/dkodr/SimUI)|||
|[Unified Theme](https://github.com/CatofEternalSadness/Unified-Theme)|||
|[Megapixels Theme](https://github.com/jctots/sm-theme-megapixels)|||
|[RGQuake](https://github.com/goldmojo/rgquake)|||
||||
