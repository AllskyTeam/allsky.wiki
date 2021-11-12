### Your Pi isn't using all your disk space
If you have a large SD card, for example, 64 GB but the WebUI shows significantly less, you need to resize it.  For example:

![Not using all space](https://user-images.githubusercontent.com/80650074/137586621-ac1c9547-107f-42b6-b026-37d26fe266d3.png)

To fix this, resize your filesystem:

`resize2fs /dev/sda2`

It may ask you to run an `fsck` command then run the resize again. If so, follow its instructions. After the resize, you should have all your space reporting correctly.
***
### Pi 3B+ doesn't run the latest AllSky Software
It either hangs while booting with a camera connected or it gives ASI_ERROR_TIMEOUT messages when connecting the camera after booting.
If you are running the older "stretch" version of Linux, upgrade the GPU firmware:  
   * `sudo apt-get install rpi-update`    # on Raspbian  
   * `sudo rpi-update`

