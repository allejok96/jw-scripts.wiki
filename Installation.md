First, get the scripts

    git clone https://github.com/allejok96/jw-scripts.git
    cd jw-scripts

If you simply want to install all scripts to `/usr/local` do:

    sudo ./install.sh

You don't need to install the scripts system wide to run them, as long as the `shared-functions` file is in your current working directory or specified in the environment variable `SHARED`.

**Requirements:**
* GNU sed
* curl or wget
* realpath (included in *coreutils* in some distros)