## Why do it
When you plug a camera in a Linux device, it is automatically assigned a `/dev/videoX` device symlink.
But this device will probably change if you unplug the camera and plug it again, or if you reboot the Linux device.

By configuring a udev rule, you can make sure that a given physical device gets assigned to a given device symlink, every time.

## Getting the required information for a USB camera
First, list the USB devices plugged on your computer.
```sh
lsusb
```
This will give you a list of the form:
```
Bus 002 Device 001: ID 1d6b:0003 Linux Foundation 3.0 root hub
Bus 001 Device 008: ID 046d:c52b Logitech, Inc. Unifying Receiver
Bus 001 Device 004: ID 8087:0aaa Intel Corp. 
Bus 001 Device 003: ID 5986:211c Acer, Inc HD Webcam
Bus 001 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
```
Now, plug in your camera.
Find the new entry that is your camera. It might look a little like this:
```
Bus 001 Device 012: ID 0c45:6366 Microdia USB 2.0 Camera
```
Next, we want to get the device ID of the camera.
Make sure to replace `<bus_number>` and `<device_number>` with the numbers shown in the command before.
In this case, the `<bus_number>` is `001` and the `<device_number>` is `012`.
```sh
# udevadm info -p $(udevadm info -q path -n /dev/bus/usb/<bus_number>/<device_number>)
udevadm info -p $(udevadm info -q path -n /dev/bus/usb/001/012)
```

Note the line that says `ID_SERIAL=<something>`.
```
E: ID_SERIAL=Sonix_Technology_Co.__Ltd._USB_2.0_Camera_SN0001
```
## Creating the udev rule file
Copy the value and add it to a file called `99-cameras-rovus.rules`.
For example, if you want to give it the `/dev/video3` device symlink, your file would look like this:
```
ATTRS{ID_SERIAL}=="Sonix_Technology_Co.__Ltd._USB_2.0_Camera_SN0001", SYMLINK+="video3"
```

Finally, add this file to your `/etc/udev/rules.d` folder (you will need `sudo`), and reload your rules with the following command:
```sh
sudo udevadm control --reload-rules && udevadm trigger
```