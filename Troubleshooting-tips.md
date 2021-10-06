These tips assume you are using the latest version of AllSky.  If you are not, please upgrade.

### Your RPiHD camera stops taking pictures after a while
This issue is normally resolved by upgrading the firmware on your Pi by executing the following commands in a terminal window:

`sudo apt update`

`sudo apt full-upgrade`

`sudo shutdown - r now`

### You are seeing entries similar to the following in the system logs:

`Sep 15 17:44:28 Pi-Allsky kernel: [108641.695297] usb 1-1.5: reset high-speed USB device number 4 using dwc_otg`

You can ignore these messages.  They are caused by the ZWO software whenever video mode is turned on, which is either once every time you start the AllSky Software, or once ever image is taken, depending on your settings.

### Adding weather and other data to images
With ZWO cameras you can do this if you have a way to get that information into a text file.  The AllSky Software can read that file and overlay the information on your images.  See the `Extra Text File` setting in the WebUI or the `extratext `setting if not using the WebUI.

