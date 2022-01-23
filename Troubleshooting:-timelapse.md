### Message in log file: "deprecated pixel format used, make sure you did set range correctly"
You can safely ignore this message.

***
### Timelapse video is not created
Check that `TIMELAPSE="true"` is set in `config/config.sh`.  If it is, then you should see a message in `/var/log/allsky.log` like this:
```
*** timelapse.sh: ERROR: ffmpeg failed.
Error log is in '/home/pi/allsky/tmp/timelapseTMP.txt'.
```

Look at the end of the `timelapseTMP.txt` file for an error message that looks like one of the following:
```
/home/pi/allsky/scripts/timelapse.sh: line 128: 6546 Killed ffmpeg -y -f image2 -loglevel ...
  OR
x264 [error]: malloc of size 38600544 failed
```
**These errors are almost always caused by either not enough RAM memory and swap space, or by having a large camera sensor (e.g., the RPiHQ).**

To fix, do the following:
1. Install `htop` via `sudo apt install htop`.  It's a nicer version of `top`, and great for checking ffmpeg's memory use. Run `htop` in one terminal while running `scripts/generateForDay.sh -t DATE` in another terminal to check on ffmpeg's memory use.

1. If you saw the **Killed** error in `timelapseTMP.txt`, increase swap space (or buy a Pi with more memory).  The Linux kernel will kill any process that is taking "too much" memory and swap space to avoid system issues. Click [here](https://github.com/thomasjacquin/allsky/wiki/Increase-swap-space) for details on how to increase swap.  Start with 1 GB (1024 MB) of swap and if that doesn't work, try 2 GB (2048 MB).   
If the number in the "VIRT" (virtual memory) column of `htop` hits a maximum of around **2900M** and the timelapse fails, adding swap space will unlikely fix the issue so you'll need to try one of the other workarounds.

1. The **malloc** error is often caused by using high-resolution camera.  The default video codec (VCODEC) in `config/config.sh` is "libx264" which has a maximum resolution of 4096 × 2304 at level 5.2.  However, the RPiHQ, ASI183, and some newer cameras have resolutions higher than the "libx264" limit.  If you saw the **malloc** error do one of the following:
   1. Decrease the `TIMELAPSEWIDTH `and `TIMELAPSEHEIGHT` variables in `config/config.sh`.  For the RPiHQ camera (and likely any other camera), the maximum that works is 3810 x 2828 (which is 93% of the RPiHQ's native size and is above the maximum for the "libx264" VCODEC, but it still works - go figure).  Few monitors can display a high-resolution video in its native resolution so there's no benefit in having a video at full resolution.
   1. Use the "libx265" VCODEC in `config/config.sh` along with `TIMELAPSE_EXTRA_PARAMETERS="-x265-params crf=30"`.  This VCODEC takes a _long_ time to create a video (over 3 hours on a PI 4b with 1650 RPiHQ images versus about 15 minutes with "libx264").  Lower crf numbers mean larger, higher-quality videos, while higher numbers mean smaller, lower-quality videos.  Note that small changes to the number can result in huge difference in file size, for example, going from crf=30 to crf=25 can increase the video size by over **five** times.
