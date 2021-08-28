## Welcome to the linux-enable-ir-emitter wiki!
### linux-enable-ir-emitter help 
```
usage: linux-enable-ir-emitter [-h] [-p video_path] command [boot_status]

Provides support for infrared cameras.

positional arguments:
  command               can be one of the following : run, quick, full, manual, boot, test :
                          run the actual config
                          quick ir configuration
                          full ir configuration
                          manual ir configuration
                          enable ir at boot, required [boot_status]
                          try to trigger the ir emitter
  boot_status           can be one of the following : enable, disable, status
                          to specify the [command boot]

optional arguments:
  -h, --help            show this help message and exit
  -p video_path, --video_path video_path
                        specify the path to the infrared camera, by default is '/dev/video2'
```

### In this wiki you can find help for :
* the `linux-enable-ir-emitter full` command : see the [Semi-automatic configuration page](https://github.com/EmixamPP/linux-enable-ir-emitter/wiki/Semi-automatic-configuration)
* the `linux-enable-ir-emitter manual` command : see the [Manual configuration page](https://github.com/EmixamPP/linux-enable-ir-emitter/wiki/Manual-configuration)
* understand how to configure the infrared emitter yourself : see the [Manual configuration page](https://github.com/EmixamPP/linux-enable-ir-emitter/wiki/Manual-configuration)
* linux-enable-ir-emitter does not work at boot time : see the [Fix boot page](https://github.com/EmixamPP/linux-enable-ir-emitter/wiki/Fix-boot)