Startrails are images that contain all the images from a night on top of each other.

The startrails program can take arguments:
```
Usage: startrails [-v] -d <dir> -e <ext> [-b <brightness>] [-o <output>] [-S] [-s <width>x<height>]

Arguments:
-h : display this help, then exit
-v : increase log verbosity
-S : print image directory statistics without producing image.
-d <str> : directory from which to read images
-e <str> : filter images to just this extension
-o <str> : output image filename
-s <int>x<int> : restrict processed images to this size
-b <float> : ranges from 0 (black) to 1 (white).
        A moonless sky may be as low as 0.05 while full moon can be as high as 0.4
```

The only configuration option for startrails in `config/config.sh` is `BRIGHTNESS_THRESHOLD` which defaults to 0.1.  Any image with a brightness greater than this will be skipped during startrails image generation, so **almost all daytime images are skipped**. You may need to play around with this to get the best results, as allsky cameras, lenses, and sky brightness's vary from person to person.

Example when running the program manually:
```
./startrails -d ./images/20180223/ -e jpg -b 0.15 -o ./images/20180223/startrails/startrails.jpg
```

To disable automatic startrails, open `config/config.sh` and set

```
STARTRAILS=false
```

**Tip**: if you set the `Image Width` and `Image Height` of your camera in the WebUI `Camera Settings` page to the actual values of your camera, startrails generation will skip any file that's not the correct size.  This will eliminate any garbage images that happen to be generated.