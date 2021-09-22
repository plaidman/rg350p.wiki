**PRIMARY GOAL**: to create an easy way to create .svm files and start them using the standalone ScummVM emulator. See `dev notes` below for more details.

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
- .svm files can be used to start the game directly, skipping the UI
- you may create your own .svm files for any game that's added to the UI
- the .svm file is a text file that contains a GameID as it shows in the UI `Edit Game` menu
    - e.g. `SamMax.svm` contains only the text 'samnmax'

# dev notes
- I tried to make it so this could be done without adding another icon into gmenu.
    - distribute an unsquashed .opk file with a specific .sh file
        - this is cumbersome for users (see xmame)
    - target a misnamed .desktop file with opkrun
        - it's impossible, opkrun only reads proper .desktop files
    - Ultimately I decided this goal was not worth it.
- I tried to make this work where the .svm files didn't need to have any contents, so they are easier to create, and closely follow RetroGameCorps instructions.
    - I tried running the game by the .svm path:
        - this method removes the game from the UI if it already exists, thus deleting any custom settings
    - I tried enforcing GameID.svm filename (e.g. samnmax.svm), to run it by GameID:
        - this method requires you to add it to the UI manually first (cumbersome)
        - it also requires you to have a specific, perhaps undesired, game name show in simplemenu
    - Smart-detection between these two options is very difficult to get right, and will probably not behave how 50% of people expect.
    - I ended up deciding to build an automated way to add games and create properly formatted .svm files.
        - this is a simple enough yet robust solution
        - it also allows you to customize how the game shows in simplemenu by naming it whatever you feel makes sense
