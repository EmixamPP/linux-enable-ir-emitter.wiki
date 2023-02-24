## System requirements
* if you used chicony-ir-toggle, please remove it (manual uninstallation instructions below)
* `python3 >= 3.6.2`
* `video4linux` as video capture devices framework
* `systemd` as service manager
* `glibc`, `libstdc++`, `libgcc`, `zlib`

## Manual build requirements
* `meson >= 0.63.0`
* `cmake`
* `C++17` and `C++11` standard libraries

## Hardware requirements
* An infrared camera with at least one emitter.
* A camera compatible with the UVC standard. Typically, it has to be a USB camera. (laptop camera are mostly USB)