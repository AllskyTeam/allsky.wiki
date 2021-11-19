Problems with your Raspberry Pi are not an issue with the AllSky software, but we're providing this page as a service to Allsky users.

### Your Pi isn't using all your disk space
<details><summary>Click here</summary>

If you have a large SD card like 64 GB but the WebUI shows significantly less, you need to resize the card.  For example you see this:

![Not using all space](https://user-images.githubusercontent.com/80650074/137586621-ac1c9547-107f-42b6-b026-37d26fe266d3.png)

To fix this, resize your filesystem:

`resize2fs /dev/sda2`

It may ask you to run an `fsck` command then run the resize again. If so, follow its instructions. After the resize, you should have all your space reporting correctly.
***
</details>


### Pi 3B+ doesn't run the latest AllSky Software
<details><summary>Click here</summary>

If your Pi either hangs while booting with a camera connected or it gives ASI_ERROR_TIMEOUT messages when connecting the camera after booting, read on.

If you are running the older "Stretch" version of Linux, upgrade the firmware:  
   * `sudo apt-get install rpi-update`    # on Raspbian  
   * `sudo rpi-update`
</details>
