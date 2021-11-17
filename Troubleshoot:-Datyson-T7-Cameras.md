Although the Datyson T7 camera (an OEM version of the ASI120) isn't officially supported, you _may_ get it to work by following these instructions.

* Upgrade the firmware with [ZWO's compatible firmware](https://astronomy-imaging-camera.com/software-drivers).
* Append `program_usb_boot_mode=0` to `/boot/config.txt`.

**NOTES:**
* The firmware updater must be run from Windows for USB 2 cameras.
* The updates requires you to install some other packages - a specific version of MSVCRT and a ZWO driver package.
