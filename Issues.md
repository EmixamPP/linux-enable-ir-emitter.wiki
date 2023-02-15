## Requirements
See [Requirements wiki page](https://github.com/EmixamPP/linux-enable-ir-emitter/wiki/Requirements)

## The configuration has failed or does not end (*but not due to missing library*)
If you had the message `INFO: Please keep this debug in case of issue`, please follow these instructions first:
1. Note the next line, i.e. `DEBUG: unit: X, selector: X, control: X`, it will be requested in the issue
2. Shutdown your computer
3. Remove the AC adapter and if possible the battery
4. Wait one minute
5. Boot

Open an issue using the "Configuration has failed" template.

## The emitter does not work after successful configuration or after update.
1. If you use Howdy, be sure it uses the camera that you configured (/dev/video2 by default).
2. Execute `sudo linux-enable-ir-emitter boot enable`.
3. If 1. does not fix the problem, open an issue using the "Emitter does not work after successful configuration" template.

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