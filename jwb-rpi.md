This script can turn a Linux rig into a 24-7 JW Broadcasting "TV station".

* Videos is played randomly in a loop
* New videos get downloaded regularly
* Position is saved when stopping and resumed next time
* When disk space limit is reached, old videos get deleted
* Videos belonging to preferred categories get kept longer

## Configuration

All configuration is done inside the script, and is pretty self-explanatory.

*As the message there says, the script is not fool-proof and won't correct any mistakes you do in the configuration. Don't leave variables empty or set them to invalid values - I have no idea what could happen, and I'm to lazy to find out.*

## Installation and preparation

This guide is written for a Raspberry Pi, but naturally this can be used on any Linux box. If you're not using a Pi, you'll have to change the line starting with `omxplayer` to another media player.

---

Install your distro of choice to a SD-card. A lite version of [Raspbian](https://www.raspberrypi.org/downloads/raspbian/) is a good choice :)

Maybe add a partition on the SD-card for storing the videos, before you plug it into the Pi... Or add some external storage.

Boot the Pi and login. User: `pi` Password: `raspberry` Hostname: `raspberrypi` (if you are SSH'ing)

Install the required software

    sudo apt-get update
    sudo apt-get install omxplayer git

Download the JW scripts

    git clone https://github.com/allejok96/jw-scripts.git
    cd jw-scripts

Tweak the configuration (at least comment out `unconfigured=1`)

    nano jwb-rpi

Install the scripts

    sudo ./install.sh

Create a systemd service to start jwb-rpi at boot

    sudo nano /etc/systemd/system/jwb-rpi.service

and put this in the file:

```
[Unit]
After=network.target
Description=JW Broadcasting player

[Service]
ExecStart=/usr/local/bin/jwb-rpi
# Your username here
User=pi
StandardOutput=tty
StandardError=journal
Restart=always

[Install]
WantedBy=multi-user.target
```

Enable the service

    sudo systemctl enable jwb-rpi

You probably want to download *all* videos from your "preferred categories" (this might take a while)

    jwb-rpi --firsttime

Now you should have your own JW Broadcasting TV station. Reboot it and see if it works!

    reboot

## Certificate chain bug

As of 2016-05-14 there is a [bug](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=812488) in Debian/Raspbian which causes HTTPS connections to certain sites to fail.

```
$ jwb-index --download
...
Downloading: jwb_s-Sub_E_201605_01_r720P.mp4
Failed to download file
...

$ curl https://tv.jw.org
curl: (60) SSL certificate problem: unable to get local issuer certificate
...
```

`wget` doesn't seem to have this problem, so a quick fix would be to force `jwb-rpi` to use `wget`.

    export hascurl=0
    jwb-rpi

and in `jwb-rpi.service`:

    [Service]
    Environment=hascurl=0
    ...

If you want to solve this problem system wide, you could downgrade the `ca-certificates` package to an older, working version [ [1] ](https://github.com/4commerce-technologies-AG/meteor/issues/37).

    wget http://ftp.us.debian.org/debian/pool/main/c/ca-certificates/ca-certificates_20130119+deb7u1_all.deb
    # Make sure package has downloaded correctly before running following
    sudo dpkg -P --force-all ca-certificates
    sudo dpkg -i ca-certificates_20130119+deb7u1_all.deb
