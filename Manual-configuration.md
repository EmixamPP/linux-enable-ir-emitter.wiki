## `linux-enable-ir-emitter manual` command

```diff
- Caution: any manual modification of this file may corrupt the program! You must therefore be very careful.
```

A `.yalm` file is opened in the nano editor.

If a configuration has already been saved, you can view or modify it.

Otherwise you can write it yourself using the following structure, e.g. with my configuration: 
```
!!python/object:sources.IrConfiguration.IrConfiguration
_data:
- '0x1'
- '0x3'
- '0x2'
- '0x0'
- '0x0'
- '0x0'
- '0x0'
- '0x0'
- '0x0'
_selector: '0x6' 
_unit: '0xe'
_videoPath: /dev/video2
```

## Manual setting up : How to determine the values to put in the file
1. Run the command `lsusb` to find your camera bus and write it down for later (step 6).
2. List your camera path with `v4l2-ctl --list-devices` and try to find the ir camera (greyscale image), e.g. with `ffplay /dev/videoX` (ffmpeg package).
When you have found the path (/dev/videoX) corresponding to the ir camera, write it down later (step 10).
3. Install Windows in a VM and allow Windows access to the camera. (Dual boot can also do the trick, but it is less practical)
4. Install Wireshark on your distro (or on Windows).
5. Run the command `sudo modprobe usbmon` to allow Wireshark to observe the bus and start it with sudo : `sudo wireshark`.
6. In Wireshark, go to the usbmon corresponding to the number of the bus. After that, use the filter `usb.transfer_type == 0x02 && usb.bmRequestType == 0x21` (to only display camera control packets).
7. In the VM, go in the security options tab of the Windows settings and click on launch an improvement of the recognition of Windows Hello. A pop up is displayed and asks if we want to start the test, you can go back to Wireshark without having to go any further.
8. You can stop the reccording in Wireshark. Now you will have to find the right wValue and wIndex associated with the emitter in Wireshark. For this you will have to test each different proposal of the Wireshark logs.
9. Open the Setup Data section, and note for the next step : 
* the two first hexadecimal symbol of wValue (0x..) 
* the two first hexadecimal (convert the decimal value to hex if it is not displayed) symbol of wIndex (0x..) 
* for the data fragment : once every two integers add a space with a '0x' beforwe the two together (0x.. 0x.. ...)
10. Execute 'linux-enable-ir-emitter manual' : modify the dummy file with your information (all value in hexadecimal with quotes).
11. Disconnect the camera from the vm and run `linux-enable-ir-emitter run`.
12. If you don't have an error code, execute `linux-enable-ir-emitter test` and observe the ir blaster to see if it flashes
13. If not go back to step 8 to test the next entry.

