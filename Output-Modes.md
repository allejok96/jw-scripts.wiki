Output modes makes use of the downloaded files or the metadata collected from jw.org. There are a few output modes and you can see them all using:

    jwb-index --help

### Sorting

Most output can be sorted. You can sort by date, name or random. If you want newest first:

    jwb-index --sort newest [options]

## Writing to a file

Create a concatenated playlist of all videos in all indexed categories:

    jwb-index -m m3u

Create a playlist for every category:

    jwb-index -m m3u_multi

Create a browseable HTML structure:

    jwb-index -m html_tree

### Appending

Normally, existing output files will be overwritten. If you want to extend them with new _unique_ videos, use:

    jwb-index --append ...

When using `--append` with `--sort=newest` it will actually _prepend_ the data.

## Creating a directory structure

This can be used with **Plex**:

    jwb-index -m filesystem

It creates a directory structure containing symbolic links to the videos (assuming the videos has been downloaded). Symbolic links are used to save disk space, since a video may appear in multiple categories. Your filesystem has to support symbolic links.

In Plex you have to add the JW video directory to "Other videos", and at the top of the screen select "Folder" view. You cannot let Plex index the directory of videos and auto-create collections, like it normally does, because it does not respect the way the videos are sorted, and it will just create a mess.

With time, some categories like Featured Videos will become cluttered, since links to valid videos are not removed. Once in a while you can remove all links and do a re-index (see also [[Scheduling]]):

    jwb-index -m filesystem --clean-symlinks

## Printing to the terminal

This can be used in a script to pipe URL's to another program.

    jwb-index -m stdout

## Running a program

This special output mode starts a program with the video links as arguments. It works similar to the Unix command `xargs` (but works on Windows too).

If you want to stream the latest videos using VLC you could do something like:

    jwb-index --latest -m run -- vlc --fullscreen

Or why not play some music?

    jwb-index -c AudioOriginalSongs,SJJChorus,SJJInstrumental --sort random -m run vlc