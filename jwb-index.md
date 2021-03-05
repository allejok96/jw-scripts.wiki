There are three main phases when running `jwb-index`:

1. Requesting URL's and metadata from jw.org
2. Downloading files
3. Creating some kind of output to represent the files / URL's

You have to choose at least one of the [[Download|jwb-index#Downloading]] or [[Output Modes|jwb-index#Output Modes]].

## Preferences

Check the available languages codes:

    jwb-index -L

Pick your language. For Swedish, you'd specify:

    jwb-index --lang Z [options]

You can apply extra options, like 360P quality, and only including videos since 2019:

    jwb-index -Q 360 --since 2019-01-01 [options]

Also specify the directory you want to save you data to:

    jwb-index [options] /path/to/JW/output/directory

This is where generated output, or downloaded files will be stored. When using download in combination with some output modes, the script may put media files in a special sub-directory called `jwb-[LANGUAGE CODE]`.

For some output modes that generate a single text file, you may specify _that_ filename instead:

    jwb-index -m m3u MyPlayList.m3u

#### NTFS / FAT support

When the script creates files with human readable file names, they may contains characters that are illegal on some filesystems. To remove those unsafe characters:

    jwb-index -X [options]

## Categories

Videos at jw.org are divided into sections or "categories". Every category has an unique code name that can be seen in the last part of the URL. The code names are also shown in the output of the script. The default category is `VideoOnDemand`. It is the top category of the Videos page at jw.org. There are other hidden categories.

If you want only the Children's videos:

    jwb-index -c VODChildren [options]

Or if you want all Interviews plus all Morning worship:

    jwb-index -c VODIntExp,VODPgmEvtMorningWorship [options]

### Hidden categories

As you may remember, there was an audio only section at tv.jw.org. This category still exists in the API, even if it's not clearly seen on the website:

    jwb-index -c Audio [options]

Another special category is the Features videos page:

    jwb-index -c WebHomeSlider [options]

The `LatestVideos` category has a shortcut:

    jwb-index --latest [options]

### Excluding a category

Categories are indexed recursively. Excluding a category will exclude all sub-categories.

If you want to exclude, for example, all Music and feature length Movies:

    jwb-index --exclude VODMusicVideos,VODMovies [options]

By default “Sing Out Joyfully”—Meetings (`VODSJJMeetings`) are excluded. If you want it, you have to include it explicitly:

    jwb-index -c VODSJJMeetings [options]

## Downloading

> All examples in this section includes the `--latest` flag, as not specifying a category will result in a massive download.

To download, for example, the latest videos:

    jwb-index --latest -d

If you want human readable names (see also NTFS:

    jwb-index --latest -d --friendly

You can also download `.vtt` files:

    jwb-index --latest --download-subtitles 

### Speed limit

The download speed is by default throttled to 1 megabyte/s. To change it to 10 MB/s:

    jwb-index --latest -d --limit-rate 10M

To disable limit:

    jwb-index --latest -d --limit-rate 0

### File integrity check

By default the script only checks the size of downloaded files. You can check MD5 checksums, but that can be quite CPU intensive:

    jwb-index --latest -d --checksum

To check all local files and re-download broken or updated ones:

    jwb-index --latest -d --fix-broken

### Downloading under Windows

`FileNotFoundError: [WinError 2] The system cannot find the file specified`

This probably means that curl cannot be found in your PATH environment variable. First make sure you've downloaded curl. And then, to make life easier, you can specify the exact path to curl:

    jwb-index --latest -d --curl-path C:/path/to/curl.exe

If you for some reason cannot make curl work, you can switch to Python's urllib with the flag (this will also disable progress bar and bandwidth limit):

    jwb-index --latest -d --no-curl

### Automatic cleanup

READ CAREFULLY, OR YOU MIGHT LOOSE YOUR VIDEOS!

Let's say you store videos on a USB stick. As the stick fills up you want to delete old videos to make room for new ones. To keep 100 MB free, and automatically delete old videos when downloading, you'd specify:

    jwb-index --latest -d --free 100

Note that *any MP4-files stored in the output directory* risks getting deleted, as the script only looks at the file name and date when deciding what files to delete. So don't store anything there you don't want to loose.

#### Importing offline videos

There is a special flag that copies local videos to the data directory. This can be used together with automatic cleanup to essential merge two video directories, keeping only the newest files:

    jwb-index --free 500 --import /path/to/import/from /path/to/import/to

## Output Modes

Output modes makes use of the downloaded files or the metadata collected from jw.org. There are a few output modes and you can see them all using:

    jwb-index --help

Most output can be sorted. If you want newest first:

    jwb-index --sort newest [options]

### Writing to a file

Create a concatenated playlist of all videos in all indexed categories:

    jwb-index -m m3u

Create a playlist for every category:

    jwb-index -m m3u_multi

Create a browseable HTML structure:

    jwb-index -m html_tree

#### Appending

Normally, existing output files will be overwritten. If you want to extend them with new _unique_ videos, use:

    jwb-index --append ...

When using `--append` with `--sort=newest` it will actually _prepend_ the data.

### Creating a directory structure

This can be used with *Plex*:

    jwb-index -m filesystem

It creates a directory structure containing symbolic links to the videos (assuming the videos has been downloaded). Symbolic links are used to save disk space, since a video may appear in multiple categories. Your filesystem has to support symbolic links (see also [[NTFS / FAT support|jwb-index#ntfs--fat-support]]).

In Plex you have to add the JW video directory to "Other videos", and at the top of the screen select "Folder" view. You cannot let Plex index the directory of videos and auto-create collections, like it normally does, because it does not respect the way the videos are sorted, and it will just create a mess.

With time, some categories like Featured Videos will become cluttered, since links to valid videos are not removed. Once in a while you can remove all links and do a re-index:

    jwb-index -m filesystem --clean-symlinks

### Printing to the terminal

    jwb-index -m stdout

This can be used in a script to pipe URL's to another program.

### Running a program

If you want to stream videos directly using VLC you could do something like:

    jwb-index --latest --sort random -m run -- vlc --fullscreen

This special output mode starts a program with the video links as arguments. It works similar to the Unix command `xargs` (but works on Windows too).