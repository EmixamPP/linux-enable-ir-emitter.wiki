## Requirements
* If you used chicony-ir-toggle : uninstall instruction [here](https://github.com/EmixamPP/linux-enable-ir-emitter/wiki/Issues#uninstall-chicony-ir-toggle)
* linux-enable-ir-emitter does not support version of `python3 < 3.6.2`
* linux-enable-ir-emitter does not support version of `opencv < 3.4.6`
* linux-enable-ir-emitter requires `C++17` standard libraries
* For Arch distro based `fmt` is required
* `video4linux` (v4l) kernel API is required (I think, but may be could it work without)

## The configuration has failed
Open an issue using the "Configuration has failed" template.

## The emitter does not work after successful configuration or after update.
1. Execute `sudo linux-enable-ir-emitter boot enable`
2. If 1. does not fix the problem, open an issue using the "Emitter does not work after successful configuration" template.

## Error with the systemd or udev boot service
Open an issue using the "Emitter does not work after successful configuration" template.

## Other bugs
Open an issue using the "Bug report" template.


## Uninstall chicony-ir-toggle
```shell
sudo rm /usr/local/bin/chicony-ir-toggle
sudo rm /lib/udev/rules.d/99-ir-led.rules
sudo rm /lib/systemd/system-sleep/ir-led.s
```