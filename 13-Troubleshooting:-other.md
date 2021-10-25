### Images aren't saved due to ASI_ERROR_TIMEOUT
In prior versions of AllSky Software the ZWO camera's video mode was turned on when the AllSky Software started and was turned off when the Software stopped.  This meant the cameras was working all the time, even in between pictures, which resulted in a hotter camera.  Version 0.8 of the AllSky Software changed this to start video mode, take a picture, then stop video mode.  Although this resulted in a large decrease in sensor temperature, on some cameras it resulted in ASI_ERROR_TIMEOUTs which kept images from being saved.

Additionally, some cameras may have buggy firmware that causes image acquisition to fail, even when other operations succeed. This condition may persist through a restart of allsky.

If you are having these problems (an occasional message can be ignored) try the following, in this order:

1. If you have easy access to your Pi, unplug and replug the camera to fully reboot it. If not, you can power-cycle the port with <br>`sudo uhubctl -a 2 $(grep -l 03c3 /sys/bus/usb/devices/*/idVendor | cut -d / -f 6 | sed -Ee 's/(.*)[.]([0-9]+)$/-l \1 -p \2/')`
1. Change the USB settings.  In the WebUI, click on the `Camera Settings` link and look for the `USB Bandwidth` setting.  Try increasing and decreasing it, and try turning `Auto USB Bandwidth` on and off.  If you are not using the WebUI, edit the `usb` and `autousb` settings in the `settings_ZWO.json` file and restart the service.
1. If you have easy access to your Pi:
   * Move the camera to a different port or from a USB 2 port to USB 3 or vice versa.
   * If you have a powered USB hub plug the hub into your Pi and a power source, and plug the camera into the hub.  The ASI_ERROR_TIMEOUT messages are sometimes caused by insufficient power going to the camera.
1. Revert to the pre-0.8 exposure method.  In the WebUI, click on the `Camera Settings` link.  At the bottom of the page click on the `Show advanced options` link and look for the `Version 0.8 Exposure` setting.  Set it to `No` and click on the `Save settings` button.  If you are not using the WebUI, edit the `newexposure` setting in the `settings_ZWO.json` file and restart the service.
1. The above changes work for almost everyone.  If they don't work for you, do the following:  
   * `sudo systemctl stop allsky`  
   * `sudo rm -f /var/log/allsky.log`  
   * `sudo systemctl start allsky`  
   * Let it run until you notice you are not getting pictures.  
   * `sudo systemctl stop allsky`  
   * Create an Issue and attach (do not copy/paste) /var/log/allsky.log.


***
### RPiHD camera stops taking pictures
This issue is normally resolved by upgrading the firmware on your Pi by doing the following:  
   * `sudo apt update`  
   * `sudo apt full-upgrade`  
   * `sudo shutdown - r now`


***
### Pi 3B+ doesn't run the latest AllSky Software
It either hangs while booting with a camera connected or it gives ASI_ERROR_TIMEOUT messages when connecting the camera after booting.
If you are running the older "stretch" version of Linux, upgrade the GPU firmware:  
   * `sudo apt-get install rpi-update`    # on Raspbian  
   * `sudo rpi-update`


***
### USB reset messages in system logs
You can ignore entries similar to the following in the system logs:  
`Sep 15 17:44:28 Pi-Allsky kernel: [108641.695297] usb 1-1.5: reset high-speed USB device number 4 using dwc_otg`

They are caused by the ZWO software whenever video mode is turned on, which is either once every time you start the AllSky Software, or every time and image is taken, depending on your settings.


***
### After changing the file name you no longer see images on the website
If you change the file name or extension (for example, from "image.jpg" to "myimage.jpg") update the `filename` value in `/var/www/html/allsky/config.js`.  
This also happens if you change the extension, for example, from "image.jpg" to "image.png".

***
### Can't save image because one is already being saved.
This message appears in `/var/log/allsky.log` when the time to save and process an image is greater than the time to take an image plus the delay between images.
For example, if it takes 10 seconds to save and process an image but your exposure time is 1 second and your delay between exposures is 2 seconds (for a total of 3 seconds), the software will try to save the second picture while the first one is still being saved.

png files can take 10 or more seconds to save on a Pi 4 because there is no hardware support for them.
You may also see these messages if the delay between images is too short, e.g., less than a second.

There also may be messages like these in `/var/log/lighttpd/error.log`:
~~~
2021-10-19 15:17:10: (chunk.c.831) file shrunk: /home/pi/allsky/inage.jpg
2021-10-19 15:17:10 (connections.c.456) connection closed: write failed on fd 8
~~~
This means that a file shrunk in size while the web server was reading it.
With these errors you'll also see lots of bands of pixels in the images.

To fix this, increase your delay or save to jpg format instead of png.
If you have an extremely slow SD card you could also try replacing it with a faster one.


***
### Can't access the WebUI or the website
This is usually a settings issue.  Look in `/var/log/lighttpd/error.log` for clues to the problem.


***
### Images are too light or too dark
Depending on what camera you have, you can try adjusting the `Gain`, `Brightness`, `Exposure`, and `Bin`.
There are separate exposure-related settings for daytime and nighttime, so make sure you pick the right ones.
During the day you'll normally use `Bin: 1x1` (i.e., binning off), and `Gain: 0` since images are bright enough that you don't need those settings.  If your images are too dark using auto exposure and the exposure length doesn't increase, it may be hitting the maximum exposure limit.  You can set it on the WebUI page but note that ZWO cameras usually have a maximum auto exposure length of 60 seconds.


***
### Images flicker in brightness
Daytime auto exposures with ZWO cameras use an AllSky algorithm that looks at part of the image (called the `histogram box`) to determine the average brightness, and adjusts exposure to keep the brightness within an acceptable range.  By default the histogram box is centered on the image.  If your camera is positioned such that the Sun or Moon go through that box, your images may flicker, especially if there are clouds outside.  If that's the case, try moving the histogram box to one of the corners (but be sure it's within the image the camera lens produces and NOT in the black border).  You can also try adjusting the histogram box size - it should be around 15% of the width of the camera sensor in pixels.  For a sensor that's 1000 pixels wide, a histogram box of 150 pixels wide is a good place to start.

The exposure algorithm is good but may need some tuning and we will be looking at ways to improve it.

***
### Images are corrupted
Various forms of image corruption have been observed: the right side of the image is full of repeating pixels, image contains parts of two or more frames, offset lines, etc.

1. Check your power supply and cooling. The Pi can report on undervoltage conditions with `vcgencmd get_throttled; if you get any value other than `throttled=0x0` you should investigate and remediate.
1. The camera is experiencing some internal firmware error; reset the camera either by unplugging it or power cycling the port with <br>`sudo uhubctl -a 2 $(grep -l 03c3 /sys/bus/usb/devices/*/idVendor | cut -d / -f 6 | sed -Ee 's/(.*)[.]([0-9]+)$/-l \1 -p \2/')`