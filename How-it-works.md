## What does it do?

The scripts parses JSON files found at jw.org, optionally downloads the videos in them and/or adds them to a playlist. This is done recursively for every category.

#### Batch downloading

Downloading many (or all) videos could put an unnecessary load on the jw.org servers. Many sites would block this kind of automated downloading, but I have never experienced that with jw.org. Nevertheless I have set a default speed limit to prevent any problems for the organization.

## Is it legal?

Short answer: Yes. The terms states:

> You may not:

> * Create for distribution purposes, any software applications, tools, or techniques that are specifically made to collect, copy, download, extract, harvest, or scrape data, HTML, images, or text from this site. (**This does not prohibit the distribution of free, non-commercial applications designed to download electronic files** (for example, EPUB, PDF, MP3, AAC, MOBI, and **MP4 files**) from public areas of this site.)

> https://www.jw.org/en/terms-of-use/ (2016-05-08)

**But what about those JSON files you are talking about? Isn't that data extraction?**

The JSON files are used to feed information to the JW broadcasting website, the Roku app and parts of the jw.org website. They are a one-stop place to change what's shown in these apps and websites.

The JW script uses these files in the same (but more inefficient) way that the sites and apps would.



## How does the script _really_ work?

This is for all you technical folks that tried to read the bash but then got a headache.

1. There are JSON files at [mediator.jw.org](http://mediator.jw.org/v1/categories/E/VideoOnDemand?detailed=1) that contain all the data we need about the videos and so on.
1. These are downloaded, and formatted by `sed` in a dirty, dirty way (so dirty).
1. Each line is parsed - in order - and action is taken if something interesting is found.
1. Note: I said *in order*. That means that if the order changes, everything breaks!

**Video found:**

1. Videos are downloaded (optional).
1. Checksum is checked (optional) and video deleted if check fails.
1. Video gets added to a playlist/directory/html/stdout.

**Category found:**

1. Link to the new category gets added to current category's playlist/directory.
1. A new instance of the script is started with the flag `--category=NEW-CATEGORY`.