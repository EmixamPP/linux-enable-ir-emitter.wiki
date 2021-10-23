### In this wiki you can find help for :
* Solve common issues or open a new issue : please see the [Issues page](https://github.com/EmixamPP/linux-enable-ir-emitter/wiki/Issues)
* understand how to configure the infrared emitter yourself : see the [Manual configuration page](https://github.com/EmixamPP/linux-enable-ir-emitter/wiki/Manual-configuration)
* exit code meaning : see the [Exit code page](https://github.com/EmixamPP/linux-enable-ir-emitter/wiki/Exit-code)

### linux-enable-ir-emitter usage 
```
usage: linux-enable-ir-emitter [-h] [-v] [-V] {run,configure,manual,boot,test,fix} ...

Provides support for infrared cameras.

positional arguments:
  {run,configure,manual,boot,test,fix}
    run                 apply the driver
    configure           automatic ir configuration
    manual              manual ir configuration
    boot                enable ir at boot
    test                try to trigger the ir emitter
    fix                 fix well know problems

optional arguments:
  -h, --help            show this help message and exit
  -v, --verbose         print verbose information
  -V, --version         show version information and exit
```
```
usage: linux-enable-ir-emitter configure [-h] [-d device] [-l k]

optional arguments:
  -h, --help            show this help message and exit
  -d device, --device device
                        specify your infrared camera '/dev/videoX', by default is '/dev/video2'
  -l k, --limit k       after k negative answer the pattern will be skiped, by default is 5. Use 256 for unlimited
```
```
usage: linux-enable-ir-emitter fix [-h] {driver,chicony}

positional arguments:
  {driver,chicony}  specify the target to fix: {reset the driver, uninstall chicony-ir-toggle}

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