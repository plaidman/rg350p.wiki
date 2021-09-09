## why am I not using adam
- adam is opinionated about roms folder names, setting them on every boot
- adam is opinionated about simplemenu config
- if I'm going to reconfigure everything anyway, I might as well start from scratch
- doing it myself will teach me a lot more about opendingux than a prebuilt image

## fake08 vs tac08
- tac08 has better sound output and maintains the 1:1 ratio
- fake08 has better compatibility with newer games (celeste 2)

## blabla vs jdg PCSX4All
- jdgleaver seems to be speedier (soul reaver) and have more options for scaling
    - scaling options needs testing and confirmation when I get my 480 screen
- blabla might have better compatibility but I haven't experienced it with my tests
    - blabla is more active currently so may add more improvements

## regba vs vba-next
- vba-next doesn't work with zip files
- regba has better performance

## does the OD beta auto-expand the ext4 partition?
- no, that must be done manually

## are there any non-beta apps that are worth keeping after upgrading to beta
- no, they all don't work or are outdated

## must the external sd card be unnamed to work?
- my theory is that restriction is just for Adam so it can set up symlinks properly.
    - confirmed by eduardo
- will the apps in the /apps folder still show if it has a name other than sdcard?