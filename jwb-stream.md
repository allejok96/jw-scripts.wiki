Play a tv.jw.org streaming channel with your media player of choice.

A streaming channel at tv.jw.org is not a single stream, and that is what makes this complicated. There isn't really any "channels". Instead the embedded video player streams *individual video files* according to a timetable.

This script reads that "timetable" and plays the video files in the media player you select.

## Common options

1. Show language codes with **`--list-langs`**
1. Pick a language with **`--lang=`**
1. Set (max) quality with **`--quality`**
1. Choose a streaming channel with **`--channel=`**
1. Specify a program to play the streams (see examples below)

**Channels:**
* OurStudio (default)
* Children
* Teenagers
* Family
* ProgramsEvents
* OurActivities
* Ministry
* OurOrganization
* Bible
* Movies
* MusicVideos
* StreamingIntExp

## Programs

URLs gets fed as arguments to the program you specify. If you want to play the stream with VLC, you would do:

    jwb-stream -- vlc

The command above lasts about 1.5 hours. Use **`--forever`** to automatically restart the player with new videos. This requires the player to exit when playback is done. VLC does not do that, unless you tell it to:

    jwb-stream --forever -- vlc --play-and-exit

If you want the playback to be in sync with the online stream, use `%s` in the arguments. `%s` will be replaced by the starting position in seconds (on the first video). This also requires the player to exit when playback is done.

    jwb-stream -- vlc --play-and-exit --start-time=%s

If you want to write a literal `%s`, use `%%s`. Note that all double `%%` will be replaced by single `%`.

Other examples:

    jwb-stream -- mpv --start=%s

    jwb-stream -- omxplayer --pos %s

