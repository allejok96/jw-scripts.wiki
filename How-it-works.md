### So what does it do?

It downloads JSON files from jw.org, finds the video links and titles in them and downloads them and/or adds them to a playlist.
Since there are multiple categories at tv.jw.org, this is done recursively for every category.

### Is it legal?

Short answer: Yes. The terms states:

> You may not:

> * Create for distribution purposes, any software applications, tools, or techniques that are specifically made to collect, copy, download, extract, harvest, or scrape data, HTML, images, or text from this site. (**This does not prohibit the distribution of free, non-commercial applications designed to download electronic files** (for example, EPUB, PDF, MP3, AAC, MOBI, and **MP4 files**) from public areas of this site.)

> https://www.jw.org/en/terms-of-use/ (2016-05-08)

**But what about those JSON files you are talking about? Isn't that data extraction?**

The JSON filesy are used to feed information to the JW broadcasting wesite or parts of the jw.org website. I haven't done any research, but they seem to be used by the JW Library app and the Roku app too. They are a one-stop place to change all these apps and websites.

The JW script use these files in the same (but way more innefficient) way that the sites and apps would.

### Batch downloading

There is only one thing that could be a problem, and that is the *automatic downloading of all videos*. The terms says nothing about this particular feature, but used carelessly by many people it could create an unnecessary amount of traffic to the jw.org servers. That is why I have set a default download speed limit.

### Here's for all you technical folks!

What the script does, step for step:

1. There are JSON files at [mediator.jw.org](http://mediator.jw.org/v1/categories/E/VideoOnDemand?detailed=1) that contain all the data we need about the videos and so on.
1. These are downloaded, and formatted by `sed` in a brute force way.
1. Each line is parsed - in order - and action is taken if something interesting is found.
1. Note: *in order*. That means that if the order changes, everything breaks!

**Video found:**

1. Videos are downloaded (if enabled).
1. Checksum is checked (if supplied) and video deleted if check fails.
1. Video gets added to a playlist *or* a link to it is created in the directory of the category.

**Category found:**

1. Link to the category's playlist/directory gets added to current category's playlist/directory.
1. Script runs itself with the flag `--category=CODENAME`, where `CODENAME` is the new category.