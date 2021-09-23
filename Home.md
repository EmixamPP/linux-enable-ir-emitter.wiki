### In this wiki you can find help for :
* Solve common issues or open a new issue : please see the [Issues page](https://github.com/EmixamPP/linux-enable-ir-emitter/wiki/Issues)
* understand how to configure the infrared emitter yourself : see the [Manual configuration page](https://github.com/EmixamPP/linux-enable-ir-emitter/wiki/Manual-configuration)
* exit code meaning : see the [Exit code page](https://github.com/EmixamPP/linux-enable-ir-emitter/wiki/Exit-code)

### linux-enable-ir-emitter usage 
```
usage: linux-enable-ir-emitter [-h] [-d device] [-v] [-V] {run,configure,manual,boot,test,fix} ...

Provides support for infrared cameras.

positional arguments:
  {run,configure,manual,boot,test,fix}
    run                 apply the actual configuration
    configure           automatic ir configuration
    manual              manual ir configuration
    boot                enable ir at boot
    test                try to trigger the ir emitter
    fix                 fix well know problems

optional arguments:
  -h, --help            show this help message and exit
  -d device, --device device
                        specify your infrared camera '/dev/videoX', by default is '/dev/video2'
  -v, --verbose         print verbose information
  -V, --version         show version information and exit
```
```
usage: linux-enable-ir-emitter configure [-h] [--limit X]

optional arguments:
  -h, --help  show this help message and exit
  -l k, --limit k   After k negative answer the configurator will skip the pattern, by default is 5
```
```
usage: linux-enable-ir-emitter fix [-h] {config,chicony}

positional arguments:
  {config,chicony}  specify the target to fix: {reset the config, uninstall chicony-ir-toggle}

optional arguments:
  -h, --help        show this help message and exit
```
```
usage: linux-enable-ir-emitter boot [-h] {enable,disable,status}

positional arguments:
  {enable,disable,status}
                        specify the boot action to perform

optional arguments:
  -h, --help            show this help message and exit
```