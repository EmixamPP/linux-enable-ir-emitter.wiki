### linux-enable-ir-emitter usage 
```
usage: linux-enable-ir-emitter [-h] [-V] [-p video_path] {run,quick,full,manual,boot,test,fix} ...

Provides support for infrared cameras.

positional arguments:
  {run,quick,full,manual,boot,test,fix}
    run                 run the actual config
    quick               quick ir configuration
    full                full ir configuration
    manual              manual ir configuration
    boot                enable ir at boot
    test                try to trigger the ir emitter
    fix                 fix well know problems

optional arguments:
  -h, --help            show this help message and exit
  -V, --version         show program's version number and exit
  -p video_path, --video_path video_path
                        specify the path to the infrared camera, by default is '/dev/video2'
```

### In this wiki you can find help for :
* Solve common issues or open a new issue : please see the [Issues page](https://github.com/EmixamPP/linux-enable-ir-emitter/wiki/Issues)
* the `linux-enable-ir-emitter full` command : see the [Semi-automatic configuration page](https://github.com/EmixamPP/linux-enable-ir-emitter/wiki/Semi-automatic-configuration)
* the `linux-enable-ir-emitter manual` command : see the [Manual configuration page](https://github.com/EmixamPP/linux-enable-ir-emitter/wiki/Manual-configuration)
* understand how to configure the infrared emitter yourself : see the [Manual configuration page](https://github.com/EmixamPP/linux-enable-ir-emitter/wiki/Manual-configuration)
* exit code meaning : see the [Exit code page](https://github.com/EmixamPP/linux-enable-ir-emitter/wiki/Exit-code)