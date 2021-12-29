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
To fix, do the following:
1. Install `htop` via `sudo apt install htop`.  It's a nicer version of `top`, and great for checking ffmpeg's memory use. Run `htop` in one terminal while running `scripts/generateForDay.sh -t DATE` in another terminal to check on ffmpeg's memory use.
1. If you saw the "killed" error in `timelapseTMP.txt`, increase swap space.  Click [here](https://pimylifeup.com/raspberry-pi-swap-file/) for details.  Start with 1 GB (1024 MB) of swap.
1. If you saw the "malloc" error do one of the following.  This error is often caused by using a sensor with a resolution higher than 4096 x 2304 in either height, width, or both.  The default video codec (VCODEC) in `config/config.sh` is "libx264" which has a maximum resolution of 4096 × 2304.  However, the RPiHQ, ASI183, and some newer cameras have resolutions higher than the "libx264" limit.
   1. Decrease the `TIMELAPSEWIDTH `and `TIMELAPSEHEIGHT` variables in `config/config.sh`.  For the RPiHQ camera, try 3110 x 2304; this will keep the same aspect ratio as the original images, but put the resolution under the maximum for the "libx264" VCODEC.
   1. Bin your images 2x2.  This is similar to halving the `TIMELAPSEWIDTH `and `TIMELAPSEHEIGHT` variables.
   1. Use the "libx265" VCODEC in `config/config.sh` along with `TIMELAPSE_EXTRA_PARAMETERS="-x265-params crf=30"`.  Note that this VCODEC takes a _long_ time to create a video (x hours on a PI 4b with 1650 RPiHQ images).  It is also **very** sensitive to changes in the crf value - lower numbers mean larger, higher-quality videos, while higher numbers mean smaller, lower-quality videos.  For example, going from crf=30 to crf=25 can increase the video size by over five times.

If the number in the "VIRT" (virtual memory) column of `htop` hits a maximum of around **2900M** and then the timelapse fails, adding swap space will unlikely fix the issue so you'll need to try one of the other workarounds.

***
### "deprecated pixel format used, make sure you did set range correctly"
You can safely ignore this message.