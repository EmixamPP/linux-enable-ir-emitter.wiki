## How to fix fix `Unable to open a file descriptor /dev/videoX`

1. Make sure that the `journalctl -u linux-enable-ir-emitter.service` command contains the error `Unable to open a file descriptor /dev/videoX`.

2. Change the content of `/usr/lib/systemd/system/linux-enable-ir-emitter.service` with :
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

2. Create a new file `/etc/udev/rules.d/webcam.rules`and write in it :
```
KERNEL=="video2", SYMLINK="video2", TAG+="systemd"
```

3. Execute `sudo linux-enable-ir-emitter boot enable`.

4. Reboot.