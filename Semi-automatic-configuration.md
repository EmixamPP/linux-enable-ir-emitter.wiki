## `linux-enable-ir-emitter full` command
Please, read the entire tutorial before you start.

### Dependency requierement 
If you use the [AUR package](https://aur.archlinux.org/packages/linux-enable-ir-emitter/) (Arch distro based), please install the optional `python-pyshark` dependency.

Otherwise, please install the dependency wireshark :
  - `sudo dnf install wireshark-cli` for Fedora distro based.
  - `sudo apt install tshark` for Debian distro based.
  -  Otherwise install `wireshark` and it should work in any case.

then clone this git and execute `sudo bash installer.sh optional`.

### You have to follow this tutorial carefully :
1. Install VMWare free software [official link here](https://my.vmware.com/en/web/vmware/downloads/info/slug/desktop_end_user_computing/vmware_workstation_player/16_0#product_downloads) (for Arch distro based [folow this tuto](https://computingforgeeks.com/install-vmware-workstation-on-arch-linux-manjaro/)) (other virtualisation software may also be suitable but I will not be able to provide help) and a Windows 10 VM [official iso link here](https://www.microsoft.com/fr-fr/software-download/windows10).
2. Run the VM and connect the camera to the guest OS : "Virtual Machine" -> "Removable Devices" -> "Camera" -> "Connect (Disconnect from host)".
3. Execute `sudo linux-enable-ir-emitter full` and press enter. From now on, you have 45 seconds to complete the steps up to step 7 (don't worry, this is quite enough). 
4. Go to this Windows settings panel : 
![](https://zupimages.net/up/21/26/uivg.png)
5. Open the dialog and (push "Get started") run for a few seconds the recognition (press cancel for stop the recognition).
![](https://zupimages.net/up/21/26/gluy.png)
6. Reconnect the camera to the host OS : "Virtual Machine" -> "Removable Devices" -> "Camera" -> "Disconnect (Connect to host)".
7. Go back to the terminal, wait until the end of the 45 secondes. A new message will appear and press enter again.
8. Observe the infrared emitter and answer the questions of the terminal.
9. If a configuration has been found, execute `linux-enable-ir-emitter quick` to finish the setup.
10. If none were found, try everything again from the beginning by rereading all the steps. Feel free to open an issue if you need my help :smiley:. 