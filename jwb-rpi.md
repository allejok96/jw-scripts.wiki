This script can turn a Raspberry Pi into a 24-7 JW Broadcasting "TV station".

* Videos is played randomly in a loop
* New videos get downloaded regularly
* Position is saved when stopping and resumed next time
* When disk space limit is reached, old videos get deleted
* Videos belonging to preferred categories get kept longer

Naturally it can be used on any Linux box, but this guide is written for a Raspberry Pi.

## Configuration

All configuration is done inside the script, and is pretty self-explanatory.

*As the message there says, the script is not fool-proof and won't correct any mistakes you do in the configuration. Don't leave variables empty or set them to invalid values - I have no idea what could happen, and I'm to lazy to find out.*

## Installation and preparation

*Note: I haven't tested this out on an actual Pi yet, so there might be some misstakes*

---

Install your distro of choice to a SD-card. A lite version of [Raspbian](https://www.raspberrypi.org/downloads/raspbian/) is a good choice :)

Prepare your Raspberry Pi - connect it to the internet and a monitor, and plug in the SD-card.

Boot it, login, and install the required software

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
User=USERNAME

[Install]
WantedBy=multi-user.target
```

Enable the service

    sudo systemctl enable jwb-rpi

You probably want to download all videos from your *preferred categories*, this might take a while

    jwb-rpi --firsttime

Now you should have your own JW Broadcasting TV station. Reboot it and see if it works!

    reboot