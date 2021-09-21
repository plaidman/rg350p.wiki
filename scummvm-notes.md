# retroarch
- `retroarch.sh scummvm whatever.scummvm` will load the game
    - whatever.scummvm contents must be the short name of the game
- `retroarch.sh scummvm` will load the UI directly
- don't need to add the game to the scummvm ui before playing it
    - though adding it beforehand may allow you to change scummvm-specific settings for it (untested)


# standalone testing

## resizing the opk
- `unsquashfs <opkfile>`, then `mksquashfs <directory> <opkfile>`
- you can remove plugins/whatever.so files, engine-data/whatever, or the ./fluidsynth module to reduce the file size
- you can move .so files into a different directory, and update the .scummvmrc file
    - but it doesn't reduce the loading time

## experiment with smenu loading the opk ui
- .fgl file can run the standard .opk directly
- if you want to `-m other.desktop` file, you must run opkrun with a .sh file, not a .fgl

## smenu load games directly
- GOAL: try to load a .svm file into the binary without adding another icon into gmenu
- setup a new asdf.desktop file to accept .svm files
    - gmenu shows two copies, and the correct one shows the rom select
    - smenu loads the game properly when selecting the .svm file
- change it to zsdf.desktop and see if .svm file still works
    - this will test the theory about alphabetical ordering for opkrun
    - it loads into the UI, not the game
- change it to asdf.blahtop and see if it's runnable in opkrun with -m
    - nope opkrun doesn't load a metadata file that isn't .desktop
- CONCLUSION: to make this work with smenu, we must create a new .desktop file that comes alphabetically before the UI one.

## creating the game detector script
when adding a game with --add, the output looks something like this:
```
Game Added:
  Target:   bladerunner-win
  GameID:   bladerunner:bladerunner
  Name:     Blade Runner (Windows/English)
  Language: English
  Platform: Windows
```
we can loop through directories, calling --add --recursive, then for each time we see "Game Added:" we can create a <name>.svm file with the contents of <target>

## other experimentation
- if a game is stored in the UI with different settings, and I give it a --path attribute, will it keep those settings?
    - it uses those settings once, but it seems to delete the game from the UI for some reason
- fix myst
    - TODO test citra's steps for myst
- things to add to app setup
    - keymapper, you can set the scummvm menu to HOME button
    - instructions for .svm files

