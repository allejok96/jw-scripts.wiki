Instead of indexing the whole video library of jw.org every time, you can do it once and the set up a schedule to grab the latest videos regularly. For different output modes there different things to consider, so here are some examples.

### Filesystem mode

Let's say you download some videos to your **Plex** collection, like this:

    jwb-index --download -m filesystem --since 2020-01-01

To add new videos to _existing_ categories, you can run this daily:

    jwb-index --download -m filesystem --update

Every once in a while you have to do a full re-index (no need for download):

    jwb-index -m filesystem --clean-symlinks

This will create links to new categories and it will also remove old video links from things like "Featured videos"

### Single file modes

This applies to `m3u`, `html` and `txt`.

Let's say we index all broadcasting into a playlist:

    jwb-index -m m3u --sort=newest playlist.m3u

To extend the playlist with new videos, we can run this regularly:

    jwb-index -m m3u --append --latest --sort=newest playlist.m3u

The output file will be read before writing and only new videos will be added. For this to work the file must follow a strict format. If edited, the process may fail.

### Multi file modes

This applies to `m3u_multi`, `m3u_tree` and `html_tree`.

Let's say we create a HTML structure of all videos:

    jwb-index -m html_tree

To add the latest videos to the relevant *existing* pages, we can run this daily:

    jwb-index -m html_tree --update

This is the same as running `--append --latest --sort=newest`, but for multi-file modes this has the special effect of finding the correct output file based on what category the video is linked to.

From time to time new categories are added to jw.org. To add these categories to your HTML files you have to do a full re-index.