
> All examples in this section includes the `--latest` flag, as not specifying a category will result in a massive download.

To download the latest videos:

    python jwb-index --latest -d

If you want human readable names (see also [[NTFS compatibility]]):

    python jwb-index --latest -d --friendly -X

You can also download `.vtt` files:

    python jwb-index --latest --download-subtitles 

## Speed limit

The download speed is by default throttled to 1 megabyte/s. To change it to 10 MB/s:

    python jwb-index --latest -d --limit-rate 10M

To disable limit:

    python jwb-index --latest -d --limit-rate 0

I put the limit there so this script won't become such a bandwith hog to jw.org. I don't know if that makes any sense, but at least it feels better in theory.

## File integrity check

By default the script only checks the size of downloaded files. You can check MD5 checksums, but that can be quite CPU intensive:

    python jwb-index --latest -d --checksum

To check all local files and re-download broken or updated ones:

    python jwb-index --latest -d --fix-broken

## Downloading under Windows

`FileNotFoundError: [WinError 2] The system cannot find the file specified`

This probably means that curl cannot be found in your PATH environment variable. First make sure you've downloaded curl. And then, to make life easier, you can specify the exact path to curl:

    python jwb-index --latest -d --curl-path C:/path/to/curl.exe

If you for some reason cannot make curl work, you can switch to Python's urllib with the flag (this will also disable progress bar and bandwidth limit):

    python jwb-index --latest -d --no-curl