Videos at jw.org are divided into sections or "categories". Every category has an unique code name that can be seen in the last part of the URL. The default category is `VideoOnDemand`. It is the top category of the Videos page at jw.org. There are other hidden categories.

List the main categories, or the sub-categories of one of them:

    jwb-index -C
    jwb-index -C VODStudio

To select a category for indexing use lower case `-c`. For example, index only the Children's videos:

    jwb-index -c VODChildren [options]

Or if you want multiple categories:

    jwb-index -c VODIntExp,VODPgmEvtMorningWorship [options]

## Hidden categories

As you may remember, there was an audio only section at tv.jw.org. This category still exists in the API, even if it's not clearly seen on the website. Checkout it out:

    jwb-index -C Audio

There are other special categories like:
- `WebHomeSlider` - Featured videos page
- `LatestVideos` - You can use `--latest` as a short hand for this.

## Excluding a category

Categories are indexed recursively. Excluding a category will exclude all sub-categories.

If you want to exclude, for example, all Music and feature length Movies:

    jwb-index --exclude VODMusicVideos,VODMovies [options]

By default “Sing Out Joyfully”—Meetings (`VODSJJMeetings`) are excluded. If you want it, you have to include it explicitly:

    jwb-index -c VODSJJMeetings [options]