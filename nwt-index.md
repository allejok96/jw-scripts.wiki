Download or index sound recordings of publications from JW.ORG

## Examples

Create a playlist of the Bible that can be used in Kodi

    nwt-index --mode m3u

Create playlists of all bible books that can be played with your phone

    nwt-index --mode m3ucompat --silver ~/playlists

Create a HTML file with links to the bible recordings

    nwt-index --mode html --silver

Download the Swedish recordings of "God's Kingdom Rules"

    nwt-index --pub kr --download --lang Z

Download the Swedish recordings of the May 2017 Watchtower (study edition)

    nwt-index --pub w201705 --download

## Publications

The default publication is the "old" New World Translation. The `--silver` flag sets the publication to the revised edition. 

You can pick a custom publication with `--pub CODNAME`. The codename is usually found inside the cover on the printed publication or in the upper corner in WOL. Do not append the language at the end of the codename.

Codenames for the Watchtower and Awake! are written like `w20120915` and `g201602`.

## Modes

See [[jwb-index|jwb-index#modes]].