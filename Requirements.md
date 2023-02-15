## System requirements
* if you used chicony-ir-toggle, please remove it (manual uninstallation instructions below)
* `python3 >= 3.6.2`
* `video4linux` (v4l) kernel API
* `systemd`

## Manual build requirements
* `meson`
* `opencv >= 3.4.4`
* at least `C++17` and `C11` standard libraries
* For Arch distro based `fmt`, `jsoncpp`, `vtk`, `glew`, `hdf5` are apparently required (OpenCV missing dependencies)