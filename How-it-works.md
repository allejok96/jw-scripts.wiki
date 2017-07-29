## What does it do?

The center piece `jwb-index` script:
1. Downloads and parses JSON files from jw.org recursively
1. Optionally downloads the videos in them using curl
1. Adds them to a playlist/html file/directory

## Rate limit

Downloading many (or all) videos could put an unnecessary load on the jw.org servers. Many sites would block this kind of automated downloading, but I have never experienced that with jw.org. Nevertheless I have set a default speed limit to prevent any problems for the organization.

## Is it legal?

Short answer: Yes. The terms states:

> You may not:
> * Create for distribution purposes, any software applications, tools, or techniques that are specifically made to collect, copy, download, extract, harvest, or scrape data, HTML, images, or text from this site. (**This does not prohibit the distribution of free, non-commercial applications designed to download electronic files** (for example, EPUB, PDF, MP3, AAC, MOBI, and **MP4 files**) from public areas of this site.)

https://www.jw.org/en/terms-of-use/ (2016-05-08)