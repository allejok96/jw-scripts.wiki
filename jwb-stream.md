Play a tv.jw.org streaming channel with your media player of choice.

A streaming channel at tv.jw.org is not a single stream, and that is what makes this complicated. There isn't really any "channels". Instead the embedded video player streams *individual video files* according to a timetable. This script reads that "timetable" and plays the video files in the media player you select.

## Examples

**VLC**, English, best quality

    jwb-stream vlc --play-and-exit --start-time={}

**MPV**, Swedish, medium quality

    jwb-stream --lang Z --quality 480 mpv --start {}

**omxplayer**, children channel (Raspberry Pi)

    jwb-stream --channel Children omxplayer --pos {}

Note that the `{}` gets replaced by the amount of seconds to skip in the first video. For the rest of the videos `{}` becomes `0`.

## Channels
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