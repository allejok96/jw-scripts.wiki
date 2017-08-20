This script turns a Linux rig into a JW Broadcasting "TV channel". This is *not* for your Plex server. Rather this is used *instead* of Plex.

* Videos are played randomly in a loop
* Resumes playback when restarting
* New videos get downloaded regularly ([[jwb-index]])
* Old videos get deleted when disk space is low ([[jwb-index]])

## Installation and preparation

This guide is written for a Raspberry Pi, but naturally this can be used on any Linux box.

If you're not using a Pi, you'll have to append a media player as an argument to `jwb-rpi`  (see [[jwb-stream]]).

---

Install your distro of choice to a SD-card. A lite version of [Raspbian](https://www.raspberrypi.org/downloads/raspbian/) is a good choice :)

Maybe add a partition on the SD-card for storing the videos, before you plug it into the Pi... Or add some external storage.

If you don't have the Pi connected to a keyboard and are planing on using SSH, create a file in the boot partition called `ssh`.

Boot the Pi and login. User: `pi` Password: `raspberry` Hostname: `raspberrypi` (if you are SSH'ing)

Install the required software

    sudo apt-get update
    sudo apt-get install omxplayer git python3 python3-setuptools curl

Download and install the JW scripts

    git clone https://github.com/allejok96/jw-scripts.git
    cd jw-scripts
    sudo python3 setup.py install

Now you can start to fill up the collection of videos:

    jwb-index --since 2017-01-01 --free 100 --download --limit-rate 0 /home/pi/jwb

## Playback service

Create the service file for video playback.

**`/etc/systemd/system/jwb-rpi.service`**
```ini
[Unit]
Description=Play JW videos

[Service]
ExecStart=/usr/local/bin/jwb-rpi /home/pi/jwb
User=pi

[Install]
WantedBy=multi-user.target
```

And enable it.

    sudo systemctl enable jwb-rpi

Now, if your Pi won't be having a internet connection, go to [[jwb-import]].

## Download service

Create the service file and tweak the options as you like (see [[jwb-index]]).

**`/etc/systemd/system/jwb-index.service`**
```ini
[Unit]
Description=Download the latest JW videos

[Service]
ExecStart=/usr/local/bin/jwb-index --latest --download --free 100 --no-warning /home/pi/jwb
User=pi
```

**`/etc/systemd/system/jwb-index.timer`**
```ini
[Timer]
OnCalendar=daily
Persistent=yes

[Install]
WantedBy=multi-user.target
```

And enable that too.

    sudo systemctl enable jwb-index.timer

Now you should have your own "JW Broadcasting TV station".