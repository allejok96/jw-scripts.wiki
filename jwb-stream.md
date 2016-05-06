Play a tv.jw.org streaming channel with your media player of choice.

A streaming channel at tv.jw.org is not a single stream, and that is what makes this complicated. There isn't really any "channels". Instead the embedded video player streams *individual video files* according to a timetable.

This script reads that "timetable" and plays the video files in the media player you select.

## Common options

1. Show language codes with **`--list-langs`**
1. Pick a language with **`--lang=`**
1. Set (max) quality with **`--quality`**
1. Choose a streaming channel with **`--channel=`**
1. Specify a program to play the streams (see *[Programs/Examples](#examples)*)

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

If you want to play the streams with mplayer, you would do:

    jwb-stream -- mplayer

The video URLs will be appended as arguemnts to mplayer.

(The double dashes tells `jwb-stream` that the rest of the arguments are for `mplayer`)

### Restarting

The videos in the "channel guide" / "timetable" lasts about 1.5 hours. If you want to continue to play the "streaming channel", use **`--forever`**. This will download the timetable again, when the program has finished, and restart the program with new videos.

This requires that the program exits when all videos has been played. VLC does not do that, unless you tell it to:

    jwb-stream --forever -- vlc --play-and-exit

If you have maximum bad luck, or fast forward some of the videos, the last videos may get repeated when the program restarts, since they haven't finished on the web version.

### Syncing

If you want the playback to be in sync with the web version, use `%s` in the arguments of the program. `%s` will be replaced by the starting position in seconds for the first video. (Confusing? See *Examples* below)

This means that the program will be run twice - first with *one* video where `%s` seconds are skipped, and next with the rest of the videos and `%s` set to 0. This also requires that the program exits when all videos are played (see *Restarting* above)

If you want to write a litteral `%s`, use `%%s`. Note that all double `%%` will be replaced by single `%`.

### Examples

Here are some examples of common media players (synced with the web version)

**mpv**

    jwb-stream -- mpv --start=%s

**VLC**

    jwb-stream -- vlc --play-and-exit --start-time=%s

**Omxplayer** (Raspberry Pi)

    jwb-stream -- omxplayer --pos %s

