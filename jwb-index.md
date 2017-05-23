Download or index videos from tv.jw.org

## Examples 

Download all Children videos (so you can add them to your Plex library)

    jwb-index --mode filesystem --download --category VODChildren

Download the latest Swedish medium quality videos

    jwb-index --mode filesystem --download --latest --lang=Z --quality=480

Create a playlist that can be used to play videos in Kodi (don't do it, use the [add-on](http://ca0abinary.github.io/plugin.video.jwtv-unofficial/))

    jwb-index --mode m3u

## Modes

### filesystem

This is for you **Plex** users. This mode creates directories for all the categories, with symlinks to the videos. The actual videos are saved in the `jwb-LANG` directory. This is done to save disk space, since the same videos appear in multiple categories. This mode only works on filesystems that supports symbolic links (like most Unix filesystems).

If you use Plex, you should also use **`--download`**, or else the directories will contain just playlists with a single video link. As far as I know, Plex doesn't support streaming video files from the Internet. If I'm wrong, please correct me.

### m3u

This mode creates a m3u playlist containing the categories and videos. Browsing the playlist is similar to browsing the categories at JW Broadcasting. Only **Kodi** seems to be able to open these kinds of playlists (containing links to "sub-playlists").

### m3ucompat

This mode creates a playlist for every category and sub-category. There will be more of a mess to find the right one, but **most media players** will handle them just fine.

### urllist

This mode simply outputs URLs to stdout. The output can be piped into another command. 

### html

This mode generates HTML files with links to the videos.

I use this to get a list of the Bible books (see [[nwt-index]]) and put it in my phone. If I want to download a chapter, I click the link - much quicker than browsing the website.

## Downloading

If you add the `--download` flag, all videos will be downloaded to a subdirectory called `jwb-LANG`. The playlists etc. will link to the downloaded file instead of the online URL.

The size and checksums (if any) of the videos are verified and corrupted videos are deleted. Deleted videos won't get re-downloaded until the next time you run `jwb-index`.

The download speed is by default throttled to 1 megabyte/s to not use up the JW servers bandwidth. You can change this via the flag `--limit-rate`.

## ~~Scheduling~~
### This section does not work anymore

If you are using `jwb-index` in combination with Plex, you probably want the latest videos when they get released. To do a quick update, use the `--latest` flag. This will only check the category called "Latest Videos", but the videos found will be added to their "correct" categories.

The jw-scripts comes with an systemd unit that downloads the latest videos to /home/USERNAME/jwb/ every hour (you'll have to create that directory). Enable this by running:

    sudo systemctl enable jwb-index@USERNAME.timer

You can change the options by running:

    sudo systemctl edit jwb-index@

And enter all the options you want after the command (`%i` is replaced by USERNAME):

    [Service]
    ExecStart=
    ExecStart=/usr/local/bin/jwb-index --latest --download --mode filesystem /home/%i/jwb/

I recommend that you once in a while do a full re-index to pull in any new categories and put your videos in *all* their categories.

## Cleaning

When using the `filesystem` mode for a long time, things can get messy, since videos never can be deleted from categories such as "Featured Videos". To do a clean start before indexing, use the `--clean` flag. This will delete everything but the downloaded videos.