Videos at jw.org are divided into sections or "categories". Every category has an unique code name that can be seen in the last part of the URL. The default category is `VideoOnDemand`. It is the top category of the Videos page at jw.org. There are other hidden categories.


## Listing categories

You can list the main categories, or sub-categories:

    python jwb-index -C
    python jwb-index -C VODStudio


## Selecting a category

For example, index only the Children's videos (note the lower case `-c`):

    python jwb-index -c VODChildren [options]

You can select multiple categories:

    python jwb-index -c VODIntExp,VODPgmEvtMorningWorship [options]

For the latest videos there is a special flag:

    python jwb-index --latest

## Excluding a category

Categories are indexed recursively. Excluding a category will exclude all sub-categories.

If you want to exclude, for example, all Music and feature length Movies:

    python jwb-index --exclude VODMusicVideos,VODMovies [options]

By default “Sing Out Joyfully”—Meetings (`VODSJJMeetings`) are excluded. If you want it, you have to include it explicitly:

    python jwb-index -c VODSJJMeetings [options]

## Hidden categories

As you may remember, there was an audio only section at tv.jw.org. This category still exists in the API, even if it's not clearly seen on the website. Checkout it out:

    python jwb-index -C Audio

Another special category is `WebHomeSlider` which is front page "Features videos".