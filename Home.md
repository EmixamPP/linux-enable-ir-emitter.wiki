### Flash info
* ```diff
- The PPA repository (.deb package) curently has a build issue on some older versions of the distributions. This will be fixed in the next release.
```
* The .deb package (i.e. PPA folder) needs contribution to make it cleaner.
* I'm looking for a Launchpad package maintainer. If you have the skills, feel free to volunteer. Thank you in advance.


### In this wiki you can find help for :
* Solve common issues or open a new issue : please consult the [Issues page](https://github.com/EmixamPP/linux-enable-ir-emitter/wiki/Issues)
* Exit code meaning : see the [Exit code page](https://github.com/EmixamPP/linux-enable-ir-emitter/wiki/Exit-code)
* Command line usage : see below 

### linux-enable-ir-emitter usage 
```
usage: linux-enable-ir-emitter [-h] [-v] [-V] [-d device] {run,configure,delete,boot} ...

Provides support for infrared cameras.

positional arguments:
  {run,configure,delete,boot}
    run                 apply drivers
    configure           generate ir emitter's driver
    delete              delete drivers
    boot                enable ir at boot

options:
  -h, --help            show this help message and exit
  -v, --verbose         print verbose information
  -V, --version         show version information and exit
  -d device, --device device
                        specify the infrared camera, by default is '/dev/video2'
```
```
usage: linux-enable-ir-emitter configure [-h] [-l k]

optional arguments:
  -h, --help            show this help message and exit
  -l k, --limit k       after k negative answer the pattern will be skiped, by default is 5. Use 256 for unlimited
```
```
usage: linux-enable-ir-emitter boot [-h] {enable,disable,status}

positional arguments:
  {enable,disable,status}
                        specify the boot action to perform

optional arguments:
  -h, --help            show this help message and exit
```