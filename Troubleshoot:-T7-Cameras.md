Although the T7 camera (an OEM version of the ASI120, available from many resellers) isn't officially supported, you _may_ get it to work by following these instructions.

* Upgrade the firmware with [ZWO's compatible firmware](https://astronomy-imaging-camera.com/software-drivers). Without this firmware the camera will not work on linux.
* You may need to append `program_usb_boot_mode=0` to `/boot/config.txt`. As this changes some one-time-programmable EPROM, do not set this unless absolutely necessary.

**NOTES:**
* The firmware updater must be run from Windows in order to update USB 2 cameras. ZWO support confirms that it does not work on MacOS or Linux.
* The firmware update requires you to install a specific version of MSVCRT and a ZWO driver package.
* As with all firmware updates, this may damage your camera - reflash it at your own risk.
