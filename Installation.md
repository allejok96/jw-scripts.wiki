## Installation on Linux

Requirements:
- python 3.4+
- python-setuptools
- curl
- python-urllib3 (automatically installed)

```
git clone https://github.com/allejok96/jw-scripts.git
cd jw-scripts
sudo python3 setup.py install
```

For Raspberry Pi specific instructions and example services, see [[jwb-rpi]] and [[jwb-import]].

## Installation on Windows 10

1. Create a folder anywhere e.g. `C:\JWB\`.
1. Install [Python for Windows](https://www.python.org/downloads/windows/).
    - Make sure to check "Add Python to PATH" when installing.
1. Download [jw-scripts as a ZIP](https://github.com/allejok96/jw-scripts/archive/master.zip).
    - Extract it to your JWB folder.
1. Download [curl](https://curl.haxx.se/download.html).
    - Look for the Win64 binary waaay down at that page.
    - Extract it to your JWB folder.
    - Rename it to curl.
1. Open a command prompt and run:
    - `cd C:\JWB\jwb-scripts-master`
    - `python setup.py install`
1. To use jwb-index you must specify the path to curl. For example:
    - `jwb-index --download --category VODChildren --curl-path C:\JWB\curl\bin\curl.exe`

Thanks to [@pattikay](https://github.com/pattikay) for providing instructions. 