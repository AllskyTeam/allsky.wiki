### Your Pi isn't using all your disk space
If you have a large SD card, for example, 64 GB but the WebUI shows significantly less, you need to resize it.  For example:

![Not using all space](https://user-images.githubusercontent.com/80650074/137586621-ac1c9547-107f-42b6-b026-37d26fe266d3.png)

To fix this, resize your filesystem:

`resize2fs /dev/sda2`

It may ask you to run an `fsck` command then run the resize again. If so, follow its instructions. After the resize, you should have all your space reporting correctly.