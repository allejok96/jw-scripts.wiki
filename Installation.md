## Installation on Linux

Requirements:
- python 3.5+
- curl (optionally use `--no-curl`)
- python-setuptools (for system installation)

Latest version can be [downloaded](https://github.com/allejok96/jw-scripts/archive/master.zip) or cloned using git:

    git clone https://github.com/allejok96/jw-scripts.git

For (potentially) stable versions, take a look at the [releases](https://github.com/allejok96/jw-scripts/releases) page.

You may run the scripts directly or do a system wide installation:
```sh
# Portable usage
cd jw-scripts
./jwb-index ...

# System wide installation (Unix)
cd jw-scripts
sudo python setup.py install
jwb-index ...
```

## Installation on Windows

### Portable installation

1. Install Python from the Windows Store or from [here](https://www.python.org/downloads/windows/).
1. Download and extract jw-scripts.
   - [Latest](https://github.com/allejok96/jw-scripts/archive/master.zip)
   - [Releases](https://github.com/allejok96/jw-scripts/releases)
1. Extract the ZIP.
1. ~Download curl~ (needed?)
1. Double click on `jwb-index-interactive.py`
1. Type arguments, for example:
    - `--download --category VODChildren`

Note: in interactive mode you cannot use `>` to write output to a file.

### System installation

1. Create a folder anywhere e.g. `C:\JWB\`.
1. Install [Python for Windows](https://www.python.org/downloads/windows/).
    - Make sure to check "Add Python to PATH" when installing.
1. Download jw-scripts and extract it to your JWB folder.
   - [Latest](https://github.com/allejok96/jw-scripts/archive/master.zip)
   - [Releases](https://github.com/allejok96/jw-scripts/releases)
1. Download [curl](https://curl.haxx.se/download.html).
    - Look for the Win64 binary waaay down at that page.
    - Extract it to your JWB folder.
    - Rename it to curl.
1. Open a command prompt and run:
    - `cd C:\JWB\jwb-scripts-master`
    - `python setup.py install`
1. To use jwb-index you must specify the path to curl. For example:
    - `jwb-index --download --category VODChildren --curl-path C:\JWB\curl\bin\curl.exe`

Tested on Windows 10. Thanks to [@pattikay](https://github.com/pattikay). 

## Installation on MacOS

This is a problem with Python itself. From [Stackoverflow](https://stackoverflow.com/questions/42098126/mac-osx-python-ssl-sslerror-ssl-certificate-verify-failed-certificate-verify):
> `ssl.SSLError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed (_ssl.c:749)`
>
> When you run the python installer, they display this information to you. It is also documented in `/Applications/Python 3.6/ReadMe.rtf`, but it's very easily overlooked.
>
> Just browse to `Applications/Python 3.6` and double-click `Install Certificates.command`
>
> There is an [issue](http://bugs.python.org/issue29480) in the Python bug tracker about this.

## Docker installation
```
cd jw-scripts
docker build -t jw-scripts .
docker run -v /Users/yourusername/Downloads:/downloads -it jw-scripts
```

Thanks to [@andresavic](https://github.com/andresavic). 