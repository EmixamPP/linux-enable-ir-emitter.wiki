## Common issues
* If you used chicony-ir-toggle : uninstall instruction [here](https://github.com/EmixamPP/linux-enable-ir-emitter/wiki/Issues#uninstall-chicony-ir-toggle)
* linux-enable-ir-emitter does not support version of `python3 < 3.6.2` and `opencv < 3.4.6`, please update it. And requires C++17 standard libraries. 

## The `linux-enable-ir-emitter configuration` command failed
Open an issue using the "Configuration has failed" template.

If you had the error : "Impossible to reset the control.", please provide the debug information displayed after the message.

## The ir emitter do not work at boot or error with the systemd/udev boot service.
Open an issue using the "Does not work at boot" template.

## Other bugs
Open an issue using the "Bug report" template.

## Uninstall chicony-ir-toggle
```shell
sudo rm /usr/local/bin/chicony-ir-toggle
sudo rm /lib/udev/rules.d/99-ir-led.rules
sudo rm /lib/systemd/system-sleep/ir-led.s
```