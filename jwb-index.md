Index videos at tv.jw.org and optionally download them

## Quick start

1. Display available languages with **`--list-langs`**.
1. Pick a language with **`--lang=`**.
1. Choose a (maximum) quality with **`--quality=`**. 240, 360, 480, 720 are available.
1. Normally subtitled videos are preferred over un-subtitled. You can revert this by using **`--no-subs`**.
1. Select an indexing mode with **`--mode=`** (see [*Modes*](#modes) below).
1. Optionally enable downloading with **`--download`** (see [*Downloading*](#downloading) below).

**Example:**

Create playlists with Swedish medium quality videos, suitable for most media players

    jwb-index --lang=Z --quality=480 --mode=m3ucompat

## Modes

Currently there are four modes for saving the indexed data.

### m3u

**Works with Kodi**

Creates a m3u playlist that contains links to the videos and to other subcategories. The subcategories are actually other playlists that are saved in a subdirectory called `jwb-LANGCODE`.

This way of linking together playlists seems to confuse most media players since they try to load ALL playlists when opening the first one. But this is an excellent choice if you are using Kodi because then you get an browsable list, similar to the way you browse tv.jw.org.

### m3ucompat

**Works with most media players**

Creates a bunch of m3u playlists in the selected directory. These playlists does not, in contrast to `m3u`, link to each other, so you will have to open the correct playlist by hand. But most media players will handle them just fine.

### filesystem

**Works with Plex** (when videos are downloaded)

This mode does not write any playlists. Instead it creates real directories containing the videos. Since the same videos appear in multiple categories, the directories contain *symlinks* to the real video, not the actual files (because that would be a waist of disk space). So this mode only works on filesystems that supports symbolic links (like most Unix filesystems).

You probably want to `--download` the videos when using this mode, or else the files will be m3u playlist containing a single link to the video - which defeats the purpose of this mode.

This mode was made for Plex, since Plex does not support direct playback of online videos (as far as I know), and cannot read playlist files.

### urllist

**Just output URLs**

This mode simply outputs the video URLs on stdout. No files playlists are saved. The output can be piped into another command. 

If you only want to see the *codenames* of all categories, do:

    jwb-index --mode=urllist >/dev/null

The codenames can be used with `--category=` to only parse that category and its subcategories.

### html

**Generate HTML files, can be useful on phones**

This mode generates a HTML file containing the links to the media. This can be useful for many things, but one thing I use it for is to index the bible recordings (see [[nwt-index]]) and put the list in my phone. When I want to download a chapter, I click the link - much quicker than browsing the website.

## Downloading

If you add the **`--download`** flag, all videos will be downloaded to the `jwb-LANGCODE` subdirectory, and the created playlists will reference to the downloaded file instead of the streaming URL. If a file is downloaded already, it will be used.

Every video is checked against a checksum (if provided) and corrupted videos gets deleted. Note that the videos won't get re-downloaded until the next time you run `jwb-index`.

The download speed is by default throttled to 1 megabyte/s to not use up the JW servers bandwidth. You can change this via the flag **`--limit-rate`**.

If you constantly get `Failed to download file`, but you can ping tv.jw.org, see *[[Certificate chain bug|jwb-rpi#certificate-chain-bug]]*.

## Scheduling

If you are using `jwb-index` in combination with Plex or Kodi, you probably want the latest videos when they get released. To do a quick update, you can use the **`--latest`** flag. You could add this to your crontab to update every hour:

    0 * * * * jwb-index --latest /path/to/playlist/dir

Of course you will have to add all the other options that you want, like language (see [*Quick start*](#quick-start) above).

Using the `--latest` flag places the latest videos in their corresponding categories in the hierarchy. This isn't the case when using the `m3ucompat` mode. In that case a playlist called `LatestVideos.m3u` will be created.

## Cleaning

When using the `filesystem` mode for a long time, things can get messy, since videos are added to categories but never deleted. To do a clean start before indexing, use the **`--clean`** flag.

This will delete all m3u playlists, symlinks, empty directories, but the downloaded video files will be kept.