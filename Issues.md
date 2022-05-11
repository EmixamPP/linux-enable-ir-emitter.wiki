## Resolve commun issues
* If you had used chicony-ir-toggle before: execute `linux-enable-ir-emitter fix chicony`
* If the driver file is corrupted: execute `linux-enable-ir-emitter fix driver`
* `linux-enable-ir-emitter` does not support version of `python3` < 3.6.2, please update it. (but opencv-python and pyyaml dependencies may be stricter on this point)

## The `sudo linux-enable-ir-emitter configuration` command failed
Open an issue using the "Configuration has failed" template.

## The ir emitter do not work at boot or the `sudo linux-enable-ir-emitter boot enable` command failed
Open an issue using the "Does not work at boot" template.

## OpenCV Warning
These warnings are not "serious", to disable them: you need to add the line `export OPENCV_LOG_LEVEL=ERROR` to your home `.bashrc` file (for example).

## Uninstall chicony-ir-toggle
```shell
rm -f /usr/local/bin/chicony-ir-toggle
rm -f /lib/udev/rules.d/99-ir-led.rules
rm -f /lib/systemd/system-sleep/ir-led.s
```