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

1. Create a folder in C drive e.g. `C:\JWBroadcast\`
1. Install [git](https://git-scm.com/download/win) (optionally you can install inside the folder in 1. above [posh-git](https://github.com/dahlbyk/posh-git))
1. Install Python for Windows - make sure to add environment variable to python path.
1. Install [simplejson](https://github.com/simplejson/simplejson) inside the folder in 1. above
1. Install jw-scripts inside the folder in 1. above
    - You will need to set the Execution policy to allow scripts to be run by admin account
    - `git clone https://github.com/allejok96/jw-scripts.git`
    - `cd jw-scripts`
    - Run from command prompt / powershell `python setup.py install`
    - You can change the working directory in jwb-index "c:\\JWBroadcast\\"
1. Download [curl](https://curl.haxx.se/download.html) and copy and unzip the 7/zip file to the folder in 1. above. Rename it to curl.
1. Add environment variable path to curl\bin folder in 6 above.
1. Open Windows PowerShell or command prompt with admin account (not sure why it didn't work with normal account)
1. Run jwb-index. For example: `jwb-index --download --category VODChildren`

Thanks to [@pattikay](https://github.com/pattikay) for providing instructions. 