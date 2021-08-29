## How to fix fix `Unable to open a file descriptor /dev/videoX`

1. Make sure that the `journalctl -u linux-enable-ir-emitter.service` command contains the error `Unable to open a file descriptor /dev/videoX`.

2. Change the content of `/usr/lib/systemd/system/linux-enable-ir-emitter.service` with :
```
[Unit]
[Unit]
Description=enable the infrared emitter
After=multi-user.target suspend.target hibernate.target hybrid-sleep.target suspend-then-hibernate.target

[Service]
Type=oneshot
ExecStartPre=/sbin/modprobe uvcvideo
ExecStart=/usr/bin/linux-enable-ir-emitter run

[Install]
WantedBy=multi-user.target suspend.target hibernate.target hybrid-sleep.target suspend-then-hibernate.target
```

3. Execute `sudo linux-enable-ir-emitter boot enable`.

4. Reboot.