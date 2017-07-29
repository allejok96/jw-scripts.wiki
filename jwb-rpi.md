This script turns a Linux rig into a JW Broadcasting "TV channel". This is *not* for your Plex server. Rather this is used *instead* of Plex.

* Videos are played randomly in a loop
* Resumes playback when restarting
* New videos get downloaded regularly (jwb-index)
* Old videos get deleted when disk space is low (jwb-index)

## Installation and preparation

This guide is written for a Raspberry Pi, but naturally this can be used on any Linux box. If you're not using a Pi, you'll have to include another media player at the end of the `jwb-rpi` command  (see [jwb-stream](https://github.com/allejok96/jw-scripts/wiki/jwb-stream#examples) for examples).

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

## Service units

We need to create three systemd units. Customize the options to fit your needs.

**`/etc/systemd/system/jwb-index.service`**

    [Unit]
    Description=Download the latest JW videos

    [Service]
    ExecStart=/usr/local/bin/jwb-index --latest --download --free 100 /home/pi/jwb
    Type=oneshot
    User=pi

**`/etc/systemd/system/jwb-index.timer`**

    [Timer]
    OnCalendar=hourly
    Persistent=yes

    [Install]
    WantedBy=multi-user.target

**`/etc/systemd/system/jwb-rpi.service`**

    [Unit]
    Description=Play JW videos

    [Service]
    ExecStart=/usr/local/bin/jwb-rpi /home/pi/jwb
    User=pi

    [Install]
    WantedBy=multi-user.target

Enable the services, and start them.

    sudo systemctl enable jwb-index.timer jwb-rpi
    sudo systemctl start jwb-index.timer jwb-rpi

Now you should have your own JW Broadcasting TV station.