Instead of indexing the whole video library of jw.org every time, you can do it once and the set up a schedule to grab the latest videos regularly. For different output modes there different things to consider, so here are some examples.

## Filesystem mode

Let's say you have a **Plex** collection, and want to have the latest videos. Here is what you can do:

```sh
# First time
jwb-index --download -m filesystem --since 2020-01-01
# Daily
jwb-index --download -m filesystem --update
# Weekly
jwb-index -m filesystem --clean-symlinks
```
The daily update will grab all latest videos and put them in the correct category. But if the category is previously unknown, there won't be any links to it and you won't see it in your collections. So that is why you need to re-index every once in a while. The re-index will also remove old links from things like "Featured videos".

## Single file modes

> This applies to `m3u`, `html` and `txt`.

Let's say you want a playlist containing all family and children videos. Here is how to keep it up to date:

```sh
# First time
jwb-index -m m3u -c VODFamily,VODChildren playlist.m3u --sort=newest
# Daily
jwb-index -m m3u -c VODFamily,VODChildren playlist.m3u --update
```

You don't need to specify `--sort=newest` on the second command, since that is implied by `--update`.

Only new videos belonging to the specified categories (or their sub-categories) will be added to the playlist. For this to work the file must follow a strict format. If the playlist is incorrectly edited, the process may fail.

## Multi file modes

> This applies to `m3u_multi`, `m3u_tree` and `html_tree`.

Let's say we want to keep a HTML structure of all videos. Here is how to do it:

```sh
# First time
jwb-index -m html_tree
# Daily
jwb-index -m html_tree --update
# Weekly
jwb-index -m html_tree
```

The principle is the same as in single file modes, except that here it will guess which output file to write to. That is why you can't mix different languages in the same directory when using `m3u_multi` for example.

You also have to do a re-index once in a while to get new categories into the system.