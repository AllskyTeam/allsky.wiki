Problems with your Raspberry Pi are not an issue with the AllSky software, but we're providing this page as a service to Allsky users.

### Your Pi isn't using all your disk space
<details><summary>Click here</summary>

If you have a large SD card like 64 GB but the WebUI shows significantly less, you need to resize the card.  For example you see this:

![Not using all space](https://user-images.githubusercontent.com/80650074/137586621-ac1c9547-107f-42b6-b026-37d26fe266d3.png)

To fix this, resize your filesystem:

`sudo resize2fs /dev/sda2`

It may ask you to run an `fsck` command then run the resize again. If so, follow its instructions - you'll need to use `sudo`. After the resize, you should have all your space reporting correctly.
***
</details>


### Pi 3B+ doesn't run the latest AllSky Software
<details><summary>Click here</summary>

If your Pi either hangs while booting with a camera connected or it gives ASI_ERROR_TIMEOUT messages when connecting the camera after booting, read on.

If you are running the older "Stretch" version of Linux, upgrade the firmware:  
   * `sudo apt-get install rpi-update`    # on Raspbian  
   * `sudo rpi-update`

***
</details>


### Lenses
<details><summary>Click here</summary>

Lenses need to be matched to your camera and your environment. If you're in an urban canyon, maybe you don't need a 180&deg; lens. If you have light interference near the horizon you can create an artificial horizon, with a piece of black PVC pipe for example. If you're unsure of the field of view you can use a tool like [Bintel](https://www.bintel.com.au/tools/astronomy-calculator/) to calculate the field of view on the sensor, or [Stellarium](https://stellarium.org/) to simulate the field of view. (#459)
***
</details>

### Moisture on dome
<details><summary>Click here</summary>

If you are getting moisture on the inside of your allsky dome, consider adding a heater.  Click [here](https://github.com/thomasjacquin/allsky/issues/113) and [here](https://www.instructables.com/Raspberry-Pi-Dew-Heater-for-All-sky-Camera/).

You can also add a fan to the enclosure that sends air warmed by the Pi into the dome via one hole, and out via another.
***
</details>