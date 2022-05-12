## Resolve common issues
* If you had used chicony-ir-toggle : unsinstall instruction [here](https://github.com/EmixamPP/linux-enable-ir-emitter/wiki/Issues#uninstall-chicony-ir-toggle)
* If the driver file is corrupted: execute `linux-enable-ir-emitter fix driver`
* linux-enable-ir-emitter does not support version of `python3 < 3.6.2`, please update it. (but opencv-python and pyyaml dependencies may be stricter on this point)

## The `linux-enable-ir-emitter configuration` command failed
Open an issue using the "Configuration has failed" template.

## The ir emitter do not work at boot or the `linux-enable-ir-emitter boot enable` command failed
Open an issue using the "Does not work at boot" template.

## Uninstall chicony-ir-toggle
```shell
sudo rm -f /usr/local/bin/chicony-ir-toggle
sudo rm -f /lib/udev/rules.d/99-ir-led.rules
sudo rm -f /lib/systemd/system-sleep/ir-led.s
```