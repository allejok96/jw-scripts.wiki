Index sound recordings of the New World Translation from jw.org

## Quick start

1. Display available languages with **`--list-langs`**.
1. Pick a language with **`--lang=`**.
1. Pick a publication with **`--pub=`**.
1. Select an indexing mode with **`--mode=`** (see *Modes* below).
1. Optionally download the recordings with **`--download`**.

**Example:**

Create playlists of all bible books, that can be played on phones:

    nwt-index --mode=m3ucompat --silver ~/playlists

## Modes

Pick a mode with `--mode=`.

Currently there are four modes for saving the indexed data. Click on them to get more info.

* **[[m3u|jwb-index#m3u]]** - Works with Kodi, creates a playlist hierarchy
* **[[m3ucompat|jwb-index#m3ucompat]]** - Works with most players (like phones), creates multiple playlists
* **[[filesystem|jwb-index#filesystem]]** - Works with Plex (on a Unix system) when download is enabled
* **[[urllist|jwb-index#urllist]]** - Only output links to the MP3 files
* **[[html|jwb-index#html]]** - Generate HTML pages

## Publications

The default publication is the "old" New World Translation. The `--silver` flag sets the publication to the revised edition. 

You can pick a custom publication with `--pub=CODNAME`. The codename is usually found inside the cover in the printed publication or up in the corner when opening the publication in WOL. Do not append the language at the end of the codename.

Note: Codenames for the Watchtower or Awake! are written `w20120915` or `g201602`.