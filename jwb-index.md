Download or index videos and mp3 files from jw.org

## Examples 

Show all language codes

    jwb-index --languages

Download all Children videos, so you can add them to your Plex library (see "Modes" below)

    jwb-index --mode filesystem --ntfs --download --category VODChildren

Make a playlist with the latest Swedish medium quality videos

    jwb-index --mode m3u --latest --lang=Z --quality=480

Download all videos since 2017, or until there is 1GB free space left (see "Disk Usage" below!)

    jwb-index --download --friendly --since 2017-01-01 --free 1000 /media/usb

Check and re-download broken videos

    jwb-index --download --checksum --fix-broken --category VODStudio

## Categories

The category codenames can be seen in the address bar when browsing videos at jw.org. The codenames also appears in the beginning of the output every time `jwb-index` is run. Some examples are `VODStudio`, `StudioMonthlyPrograms` and `VODProgramsEvents`.

Limit the indexing to one or more categories by using `--category CODENAME,CODENAME ...`. Categories are indexed recursively.

### Audio and other stuff

The default category is `VideoOnDemand`, which is the top one containing videos. But since the removal of tv.jw.org, some categories are no longer clearly visible on the website. Some of them are:

- `Audio`
- `WebHomeSlider` (featured videos)
- `LatestVideos`

If you for example want to see all Audio subcategories, run:

    jwb-index --mode stdout --category Audio >/dev/null

### Excluded categories
You can exclude a category with the `--exclude` flag. By default the meeting music videos, `VODSJJMeetings`, are excluded. If you want to include them, use `--category VODSJJMeetings ...`.

## Downloading

If you add the `--download` flag, videos will be downloaded. Playlists, or other generated output, will point to the downloaded file instead of the online URL. When combined with `--mode=` the downloaded files will be placed in a sub-directory.

Size, and optionally MD5 checksum, is verified. Corrupted videos may be re-downloaded with `--fix-broken`.

If you want human readable filenames, use `--friendly`.

If you want the .vtt subtitle files, you may use `--download-subtitles`.

### Disk usage
READ CAREFULLY, OR YOU MIGHT LOOSE YOUR VIDEOS!

Use the flag `--free` to set how much disk space (in megabytes) to keep free. If the disk space gets low, old videos will start being deleted to make room for newer ones.

*Any MP4-files stored in the output directory* risks getting deleted when the `--free` flag is used. Nothing except the date of the files are taken into consideration when deciding which files to delete. So don't store anything there you don't want to loose.

### Speed limit
The download speed is by default throttled to 1 megabyte/s to not use up the JW servers bandwidth. You can change this via the flag `--limit-rate`. The setting will be passed to curl. From the curl manpage:
> The  given speed is measured in bytes/second, unless a suffix is
> appended.  Appending  'k'  or  'K'  will  count  the  number  as
> kilobytes,  'm' or M' makes it megabytes, while 'g' or 'G' makes
> it gigabytes. Examples: 200K, 3m and 1G.

`0` will turn it off completely.

### Downloading under Windows
`FileNotFoundError: [WinError 2] The system cannot find the file specified`

This probably means that curl cannot be found in your PATH environment variable. First make sure you've downloaded curl. And then, to make life easier, you can specify the exact path to curl using the `--curl-path` flag.

If you for some reason cannot make curl work, you can switch to Python's urllib with the flag `--no-curl`. This will also disable the progress bar and bandwidth limit supplied by curl.

## Scheduling

If you are running `jwb-index` frequently to get the latest videos, you might want to use the `--latest` flag. This will create a category called "Latest Videos". If you are on Linux, you might add something like this to your crontab:

    # Download latest videos hourly
    0 * * * * jwb-index --mode filesystem --download --latest /home/user/broadcasting/
    # Do a full index daily
    15 0 * * * jwb-index --mode filesystem --clean-symlinks /home/user/broadcasting/

The `--clean-symlinks` flag will clean out old symlinks before indexing, so the "Latest Videos" directory won't contain ALL videos after a while.

Another alternative is systemd units. You can find some examples at the [[jwb-offline]] page.

## Modes

### filesystem
This is for you **Plex** users. This mode creates directories for all the categories, with symlinks to the videos. You probably also want to use `--download`, or else the directories will be empty. The actual videos are saved in the `jwb-LANG` directory. This is done to save disk space, since the same videos appear in multiple categories. This mode only works on filesystems that supports symbolic links.

In Plex you have to add the JW video directory to "Other videos", and at the top of the screen select "Folder" view. You cannot let Plex index the directory of videos and auto-create collections, like it normally does, because it does not respect the way the videos are sorted, and it will just create a mess.

### m3u
This mode creates a m3u playlist tree. This is useful if you want to be able to browse and play videos on demand, instead of having to download all of them.

Only **Kodi** (and *some* media players) seems to be able to open a playlist hierarchy like this, without hanging.

### m3ucompat
Same as m3u, but the playlists will not have a "tree" layout. It will be more messy browsing, but **most media players** will handle them just fine.

### stdout
This mode simply outputs URLs (or filenames) to stdout. The output can be piped into another command. 

### html
This mode generates simple HTML files with links to the videos.

