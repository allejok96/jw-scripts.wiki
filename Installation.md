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

## Docker installation

    cd jw-scripts
    docker build -t jw-scripts .
    docker run -v /Users/yourusername/Downloads:/downloads -it jw-scripts

Thanks to [@andresavic](https://github.com/andresavic). 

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

Thanks to [@pattikay](https://github.com/pattikay). 

## Installation on MacOS

This is a problem with Python itself. From [Stackoverflow](https://stackoverflow.com/questions/42098126/mac-osx-python-ssl-sslerror-ssl-certificate-verify-failed-certificate-verify):
> `ssl.SSLError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed (_ssl.c:749)`
>
> When you run the python installer, they display this information to you. It is also documented in `/Applications/Python 3.6/ReadMe.rtf`, but it's very easily overlooked.
>
> Just browse to `Applications/Python 3.6` and double-click `Install Certificates.command`
>
> There is an [issue](http://bugs.python.org/issue29480) in the Python bug tracker about this.