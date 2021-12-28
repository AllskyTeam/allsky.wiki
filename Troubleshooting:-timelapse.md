### Timelapse video is not created
The first thing to do is check that `TIMELAPSE="true"` is set in `config/config.sh`.

If it is, then when there's a problem creating the timelapse video you should see a message in `/var/log/allsky.log` like this:
```
*** timelapse.sh: ERROR: ffmpeg failed.
Error log is in '/home/pi/allsky/tmp/timelapseTMP.txt'.
```

Look in the `timelapseTMP.txt` file - usually at the very end - for an error message that often looks like this:
```
x264 [error]: malloc of size 38600544 failed
```
or this:
```
/home/pi/allsky/scripts/timelapse.sh: line 128: 6546 Killed ffmpeg -y -f image2 -loglevel ...
```
**This is usually caused by a lack of memory or swap space.**  Try the following:
1. Install `htop` - it's a nicer version of top, and great for checking ffmpeg's memory use (`sudo apt install htop`). Then run `htop` in one terminal while running `scripts/generateForDay.sh -t DATE` in another terminal to check on ffmpeg's memory use.
1. If you see the "killed" error, increase swap space, especially if you have a Pi Zero or Pi 3 or earlier which have limited memory.  Click [here](https://pimylifeup.com/raspberry-pi-swap-file/) for details.  1 GB (1024 MB) of swap is a good amount.
1. If you see the "malloc" error do one of the following:
   1. Decrease the `TIMELAPSEWIDTH `and `TIMELAPSEHEIGHT` variables in `config/config.sh`.
   1. Use the "libx265" video codec (VCODEC) in `config/config.sh` along with `TIMELAPSE_EXTRA_PARAMETERS="-x265-params crf=30"`.  The default VCODEC is libx264 which has a maximum resolution of 4096 × 2304, but the RPiHQ camera's resolution is 4096 x **3040** so will cause the "malloc" error.  Note that the "libx265" VCODEC creates HUGE files, but file size can be adjusted by changing the `crf=30` - lower numbers mean larger, higher-quality videos, while higher numbers mean smaller, lower-quality videos.
1. Bin your images 2x2.

If the number in the "VIRT" (virtual memory) column of `htop` hits a maximum of around **2900M** and then the timelapse fails, adding swap space will unlikely fix the issue so you'll need to try one of the other workarounds.

***
### "deprecated pixel format used, make sure you did set range correctly"
You can safely ignore this message.