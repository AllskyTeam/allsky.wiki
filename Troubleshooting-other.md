### RPiHD camera stops taking pictures
<details><summary>Click here</summary>

This issue is normally resolved by upgrading the firmware on your Pi by doing the following:  
   * `sudo apt update`  
   * `sudo apt full-upgrade`  
   * `sudo shutdown -r now`

***
</details>


### USB reset messages in system logs
<details><summary>Click here</summary>

You can ignore entries similar to the following in the system logs:  
`Sep 15 17:44:28 Pi-Allsky kernel: [108641.695297] usb 1-1.5: reset high-speed USB device number 4 using dwc_otg`

They are caused by the ZWO software whenever video mode is turned on, which is either once every time you start the AllSky Software, or every time and image is taken, depending on your settings.

***
</details>


### Can't save image because one is already being saved
<details><summary>Click here</summary>

This message appears in `/var/log/allsky.log` when the time to save and process an image is greater than the time to take an image plus the delay between images.
For example, if it takes 10 seconds to save and process an image but your exposure time is 1 second and your delay between exposures is 2 seconds (for a total of 3 seconds), the software will try to save the second picture while the first one is still being saved.

png files can take 10 or more seconds to save on a Pi 4 because there is no hardware support for them.
You may also see this message if the delay between images is too short, e.g., less than a second.

There also may be messages like these in `/var/log/lighttpd/error.log`:
~~~
2021-10-19 15:17:10: (chunk.c.831) file shrunk: /home/pi/allsky/tmp/image.jpg
2021-10-19 15:17:10 (connections.c.456) connection closed: write failed on fd 8
~~~
This means that a file shrunk in size while the web server was reading it.
With these errors you'll usually see bands of pixels in the images.

To fix this:
* Increase your delay or save to jpg format instead of png.
* If you have an extremely slow SD card try replacing it with a faster one.  Or, make the `allsky/tmp` directory a memory-filesystem.
**NEED INSTRUCTIONS ON HOW TO DO THIS**

***
</details>

### Images are too light or too dark
<details><summary>Click here</summary>

Depending on what camera you have, you can try adjusting the `Gain`, `Brightness`, `Exposure`, and `Bin`.
There are separate exposure-related settings for daytime and nighttime, so make sure you pick the right ones.
During the day you'll normally use `Bin: 1x1` (i.e., binning off), and `Gain: 0` since images are bright enough that you don't need those settings.  If your images are too dark using auto exposure and the exposure length doesn't increase, it may be hitting the maximum exposure limit.  You can set it on the WebUI page but note that ZWO cameras usually have a maximum auto exposure length of 60 seconds.

***
</details>


### Images are corrupted
<details><summary>Click here</summary>

Various forms of image corruption have been observed: the right side of the image is full of repeating pixels, image contains parts of two or more frames, offset lines, etc.

1. Check your power supply and cooling. The Pi will report on undervoltage and/or throttled status on the "System" page of the WebUI. If it doesn't say "No throttling" in green you should investigate and remediate.
1. If you have a ZWO camera it may be experiencing some internal firmware error; reset the camera either by unplugging it or, if you have the `uhubctl` command installed, power cycling the port with <br>`sudo uhubctl -a 2 $(grep -l 03c3 /sys/bus/usb/devices/*/idVendor | cut -d / -f 6 | sed -Ee 's/(.*)[.]([0-9]+)$/-l \1 -p \2/')`

</details>