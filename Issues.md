## Resolve commun issues
* If you had used chicony-ir-toggle before: execute `linux-enable-ir-emitter fix chicony`
* If the config file is corrupted: execute `linux-enable-ir-emitter fix config`

## The `sudo linux-enable-ir-emitter configuration` command failed
Open an issue with these information:
- your linux distro
- if you use an other device for the following command (-d option), specify which /dev/videoX is it.  
- the output of `linux-enable-ir-emitter --verbose configuration`  (in a markdown spoiler please)
- the ouput of `lsusb`
- the ouput of `v4l2-ctl --list-devices`
- the ouput of `v4l2-ctl -d /dev/videoX --list-formats-ext` (replace /dev/videoX with your device, and in a markdown spoiler please)

## The ir emitter do not work at boot or the `sudo linux-enable-ir-emitter boot enable` command failed
<details>
<summary> First, try this solution (click to expand)</summary>

Change `/usr/lib/systemd/system/linux-enable-ir-emitter.service` (or lib64) with :
```
[Unit]
Description=enable the infrared emitter
Requires=dev-video2.device
After=dev-video2.device multi-user.target suspend.target hibernate.target hybrid-sleep.target suspend-then-hibernate.target

[Service]
Type=oneshot
ExecStart=/usr/bin/linux-enable-ir-emitter run

[Install]
WantedBy=multi-user.target suspend.target hibernate.target hybrid-sleep.target suspend-then-hibernate.target
```

Create a new file `/etc/udev/rules.d/webcam.rules`
```
KERNEL=="video2", SYMLINK="video2", TAG+="systemd"
```

Execute `sudo linux-enable-ir-emitter boot enable`
</details>
Otherwise : open an issue with these information:

- your distro
- the output of `linux-enable-ir-emitter boot status`
- the output of `journalctl -xeu linux-enable-ir-emitter.service` (in a markdown spoiler please)
- specify if possible when the problem occurred 

## OpenCV Warning
These warnings are not "serious", to disable them: you need to add the line `export OPENCV_LOG_LEVEL=ERROR` to your home `.bashrc` file (for example).