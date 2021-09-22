## why do I need to use an unlabeled SD card
Adam image comes preconfigured with the assumption that the SD card will be mounted at `/media/sdcard`. This will only be true if the sd card has no label. Otherwise it will be mounted at `/media/<LABEL>`. Then simplemenu won't be able to find roms, pybackup won't work, etc. You *can* run od beta without an unlabeled SD card by following these rules while following my setup guide:
- anywhere `/media/sdcard` is referenced, substitute `sdcard` with your card label
- edit pybackup config (see [app tweaks](https://github.com/plaidman/rg350p/wiki/app-tweaks#standalone-emulators-and-apps) page)

## why am I not using adam
Adam image is opinionated about a lot of things like folder names (which are a hassle with skraper) and simplemenu configs. I would end up reconfiguring a lot of things myself, so I might as well start fresh. Also by doing things myself I learn how OD beta (and adam itself) work at a deeper level.

## scummvm
- retroarch
    - games can be loaded directly with simplemenu with a .scummvm file with the appropriate content
    - UI can also be loaded directly
    - don't need to add the game to the scummvm ui before playing it
        - though adding it beforehand may allow you to change scummvm-specific settings for it
- standalone testing
    - resize the opk
        - unsquashfs, then mksquashfs to be sure this works
            - it does!
        - you can unsquashfs the .opk to reduce the size and loading time
            - you can remove plugins/*.so files, engine-data/whatever or the ./fluidsynth module to reduce the file size
        - move .so files into a different directory, and update the .scummvmrc file to see if it works
            - it works, but it doesn't reduce the loading time
    - experiment with sm loading the opk ui
        - setup .fgl file to run the standard .opk directly
            - it works!
        - setup .fgl file to run the standard .opk through opkrun
            - it doesn't work with .fgl file! =(
            - but it does work if you use a .sh file instead
        - setup .fgl file to run the standard .opk through opkrun and `-m default.gcw0.desktop`
            - works with .sh file, not .fgl
    - sm load games directly
        - test .svm and .scummvm files (with short name contents) in `retroarch.sh scummvm`
            - both works!
        - switch scummvm to use the .opk file
            - loads the UI
        - setup a new asdf.desktop file to accept .scummvm files
            - gmenu shows two copies, and it correctly shows the rom select
        - set up the scummvm.sh file to handle a game file
            - if using standalone, game file must contain the game ID, e.g. `bladerunner-win`
            - if using retroarch, game file must contain the shortname, e.g. `bladerunner`
        - change it to zsdf.desktop and see if .scummvm file still works
            - this will test the theory about alphabetical ordering for opkrun
            - it loads into the UI, not the game
        - change it to asdf.blahtop and see if it's runnable in opkrun with -m
            - nope opkrun doesn't load a metadata file that isn't .desktop
        - what happens if I give a rom name to a desktop file that doesn't have %f?
            - it acts as though the file wasn't passed in
        - if a game is stored in the UI with different settings, and I give it a --path attribute, will it keep those settings?
            - --path doesn't seem to work afaik, it loads the UI
        - TODO check if Russ' scummvm instructions work with RA scummvm
    - fix myst
        - TODO test citra's steps for myst
    - things to add to app setup
        - keymapper, you can set the scummvm menu to HOME button
        - scummvm.sh file
        - instructions for .svm or .scummvm files
    

## fake08 vs tac08
- tac08 has better sound output and maintains the 1:1 ratio
- fake08 has better compatibility with newer games (celeste 2)

## blabla vs jdg PCSX4All
- jdgleaver seems to be speedier (soul reaver) and have more options for scaling
    - scaling options needs testing and confirmation when I get my 480 screen
- blabla might have better compatibility but I haven't experienced it with my tests
    - blabla is more active currently so may add more improvements

## gba core comparison
- vba-next standalone doesn't work with zip files
- regba standalone has better performance
- gpsp retroarch seems to have equal performance to regba, but has the benefit of RA things
- mgba retroarch is slower than gpsp but may have better compatibility

## does the OD beta auto-expand the ext4 partition?
No, that's only a feature in the adam image. ext4 expansion must be done manually.

## are there any non-beta apps that are worth keeping after upgrading to beta
None of the stock apps work in beta, or at best they are very outdated.
