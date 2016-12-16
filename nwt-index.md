Download or index sound recordings of publications from JW.ORG

## Examples

Create a playlist of the Bible that can be used in Kodi

    nwt-index --mode m3u

Create playlists of all bible books (so you can play them on your phone)

    nwt-index --mode=m3ucompat --silver ~/playlists

Generate a HTML file with links to the bible recordings (so you quickly can download a chapter to your phone)

    nwt-index --mode html --silver

Download the Swedish recordings of "God's Kingdom Rules"

    nwt-index --mode urllist --pub kr --lang Z --download

## Publications

The default publication is the "old" New World Translation. The `--silver` flag sets the publication to the revised edition. 

You can pick a custom publication with `--pub=CODNAME`. The codename is usually found inside the cover on the printed publication or in the upper corner in WOL. Do not append the language at the end of the codename.

Codenames for the Watchtower and Awake! are written like `w20120915` and `g201602`.

## Modes

See [[jwb-index|jwb-index#modes]]. The only difference is that `jwb-index` handles video files instead of audio files like `nwt-index` does.