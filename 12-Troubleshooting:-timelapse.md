### Timelapse is not created
Symptoms include:
* You may see a "malloc() failed" message
* FFmpeg is killed: `./scripts/timelapse.sh: line 112: #### Killed ffmpeg ...`
* the timelapse creation simply dies with no message
* timelapse file is tiny, less than the size of a single image, and usually 48bytes.

This is usually caused by a lack of memory or swap space.  Try the following, in this order:
1. Install `htop` - it's a nicer version of top, and great for checking ffmpeg's memory use (`sudo apt install htop`). Then run `htop` in one terminal while running `timelapse.sh` in another terminal to check on ffmpeg's memory use.
1. Increase swap space, especially if you have a Pi Zero or Pi 3 or earlier which have limited memory.  Click [here](https://pimylifeup.com/raspberry-pi-swap-file/) for details.  2 GB of swap is a good amount.
1. Increase GPU memory.
   * `sudo apt-get install rpi-update`    # on Raspbian  
   * `sudo rpi-update`
1. Decrease the `TIMELAPSEWIDTH `and `TIMELAPSEHEIGHT `variables in `config/config.sh`.
1. Bin your images 2x2.

### deprecated pixel format used, make sure you did set range correctly
Non-issue - ignore it.