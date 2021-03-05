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