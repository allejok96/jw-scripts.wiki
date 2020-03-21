Randomly stream videos from jw.org

The 

## Examples

**VLC**, English, best quality

    jwb-stream vlc --play-and-exit

**MPV**, Swedish, medium quality, full-screen

    jwb-stream --lang Z --quality 480 mpv -fs

**omxplayer** (Raspberry Pi), children channel, stream forever

    jwb-stream --category VODChildren --forever omxplayer

Note: instead of streaming forever, set up [[jwb-offline]] to download everything once and play forever.

## Channels

You find the channels in the output of jwb-index, but here are the main ones:

* VODOurStudio (default)
* VODChildren
* VODTeenagers
* VODFamily
* VODProgramsEvents
* VODOurActivities
* VODMinistry
* VODOurOrganization
* VODBible
* VODMovies
* VODMusicVideos
* VODStreamingIntExp