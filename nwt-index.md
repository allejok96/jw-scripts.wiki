Index sound recordings of the New World Translation from jw.org

## Quick start

1. Display available languages with **`--list-langs`**.
1. Pick a language with **`--lang=`**.
1. If your language has the revised edition, use **`--silver`**
1. Select an indexing mode with **`--mode=`** (see *Modes* below).
1. Optionally download the recordings with **`--download`**.

**Example:**

Create playlists that can be played on phones, for all bible books:

    nwt-index --mode=m3ucompat --silver ~/playlists

## Modes

Pick a mode with `--mode=`.

Currently there are four modes for saving the indexed data. You can read more about these modes [[here|jwb-index#modes]].

* `m3u` - Works with Kodi, creates a playlist hierarchy
* `m3ucompat` - Works with most players (like phones), creates multiple playlists
* `filesystem` - Works with Plex (on a Unix system) when download is enabled
* `urllist` - Only output links to the MP3 files
