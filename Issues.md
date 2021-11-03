## Resolve commun issues
* If you had used chicony-ir-toggle before: execute `linux-enable-ir-emitter fix chicony`
* If the driver file is corrupted: execute `linux-enable-ir-emitter fix config`

## The `sudo linux-enable-ir-emitter configuration` command failed
Open an issue using the "Configuration has failed" template.

## The ir emitter do not work at boot or the `sudo linux-enable-ir-emitter boot enable` command failed
<details>
<summary> First, try this solution (click to expand)</summary>

Change `/usr/lib/systemd/system/linux-enable-ir-emitter.service` (or lib64). This is example for /dev/video2, change "dev-video2" if you use an other one.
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

Create a new file `/etc/udev/rules.d/webcam.rules`. This is example for /dev/video2, change "video2" if you use an other one.
```
KERNEL=="video2", SYMLINK="video2", TAG+="systemd"
```

Execute `sudo linux-enable-ir-emitter boot enable`
</details>
Otherwise : open an issue using the "Does not work at boot" template.

## OpenCV Warning
These warnings are not "serious", to disable them: you need to add the line `export OPENCV_LOG_LEVEL=ERROR` to your home `.bashrc` file (for example).