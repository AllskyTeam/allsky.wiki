### Your Pi isn't using all your disk space
If you have a large SD card, for example, 64 GB but your filesystem is only 32 GB, you need to resize it:
`resize2fs /dev/sda2`

It may ask you to run an `fsck` command then run the resize again. If so, follow its instructions. After the resize, you should have all your space reporting correctly.