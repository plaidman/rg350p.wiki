# guides
- [adam readme](https://github.com/eduardofilo/RG350_adam_image/blob/master/README.md)
- [rgc 350 starter guide, for themes](https://retrogamecorps.com/2021/08/20/rg350-rg280-series-starter-guide/)
- [rgc simplemenu guide, for themes](https://retrogamecorps.com/2020/08/19/guide-simplemenu-on-the-rg350/#Configure)
- [Mario 64 Port, for key remap](https://retrogamecorps.com/2020/10/26/super-mario-64-port-for-rg350-devices/)
- [adam hotkey reference](https://github.com/plaidman/rg350p/blob/main/Adam.Image.Cheatsheet.v1.1a.pdf)

---

# tweaks

## prboom config
- turn off 'look in parent folders for iwads'
- configure controls for analog

## tyrquake config
- configure controls for analog

---

# FAQ

## ssh/sftp doesn't connect
- In the `usb mode` app choose RNDIS, then switch it back to ECM.
- You must connect through a USB C-to-A cable, not directly to the computer through USB C-to-C.

## how can I delete mac ._ files via ssh
- `find -type f -name '._*'` to verify files to delete
- `find -type f -name '._*' -print0 | xargs -0 rm -rf` to execute the delete
