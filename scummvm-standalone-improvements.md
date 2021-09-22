# .opk updates
These changes are planned to go in citral's ScummVM port eventually. In the mean time, if you are comfortable with squashfs tools, you can do these changes yourself.

### startGame.gcw0.desktop
- copy `default.gcw0.desktop` to `startGame.gcw0.desktop`
- change `Exec` value from `./scummvm` to `./scummvm.sh %f`
    - everything else on that line should stay the same

### startUI.gcw0.desktop
- rename file from `default.gcw0.desktop` to `startUI.gcw0.desktop`
- change `Name` value to `ScummVM UI`

### scummvm.sh
- copy the file from [here](https://github.com/plaidman/rg350p/blob/main/scummvm.sh)

# other configurations and features

### simplemenu section_group.ini
```
[SCUMMVM]
execs = /path/to/apps/scummvm_whatever.opk
romDirs = /path/to/roms/scummvm/
romExts = .svm
```

### game autodetection
- place an empty text file `detect.svm` in the same folder as all your games, e.g.
```
- roms/
    - scummvm/
        - detect.svm
        - Sam and Max/
            - (sam & max files)
        - Blade Runner/
            - (blade runner files)
```
- start the detect.svm file with ScummVM
    - in simplemenu: it will show as `detect`
    - in gmenu: use the non-ui icon and navigate to `detect.svm`
- the loading screen will show for a few moments
    - if you have many large games, this will take longer
    - the games will be detected and added to the UI
    - .svm files will be automatically created for each of the games

### individual game .svm files
- .svm files will be used to start the game directly, skipping the UI
- you may create your own .svm files for any game that's added to the UI
- the .svm file is a text file that contains only the game's ID as it shows in the UI `Edit Game` menu
    - e.g. `SamMax.svm` contains only the text 'samnmax'
