Copy new videos from one directory to another, deleting old videos to make room.

This is for use with `jwb-rpi` if the computer has no internet connection. On a computer with internet, download the videos with `jwb-index` to a USB stick. The put the stick into the offline computer and update the videos with this `jwb-import` script.

First see [[jwb-rpi]] on how to set up video playback on a Raspberry Pi.

## Examples

Copy videos from a USB to the video directory. Delete old videos so there is always 100 MB disk space free.

    jwb-import --free 100 /media/pi/usb /home/pi/jwb

## Automatic import with devmon

Using `devmon` you can run `jwb-import` automatically every time a USB media is inserted. `devmon` is a part of the `udevil` package. In Debian, `udevil` pulls down Zenity and GTK3, which you probably don't want. To circumvent this, run:

    sudo apt-get install --no-install-recommends udevil pmount udisks2

The following service and script is an example. You might have to tweak some lines to make it fit your needs. Right now it will import videos as the user `pi` to the directory `/jwb`. Videos must be stored at the root of the USB media, and be named ".mp4". Output will be sent to the console. After import is done, the media will be unmounted and video playback continues.

**`/etc/systemd/system/jwb-import-monitor.service`**
```ini
[Unit]
Description=Auto import JW videos

[Service]
ExecStart=/usr/bin/devmon --exec-on-drive "/usr/local/bin/jwb-import-auto %%f" --no-gui --no-mount

[Install]
WantedBy=multi-user.target
```

**`/usr/local/bin/jwb-import-auto`**
```sh
#!/bin/bash
# Args: DEVICE
mount "$1" /mnt
if [[ $(echo /mnt/*.mp4) = "/mnt/*.mp4" ]]; then
    # No videos found
    umount /mnt
    exit 0
fi
# Output everything to TTY
exec &>/dev/tty0
# Clear and wake up screen
clear; echo -e '\e[9;100]'
# Stop video playback so we can see
systemctl stop jwb-rpi
# Import, unmount, play
su -c "jwb-import --free 100 /mnt /jwb" pi  # you can set destination and user here
umount /mnt
systemctl start jwb-rpi
# Set screen timeout to 1 min
echo -e '\e[9;1]'
```