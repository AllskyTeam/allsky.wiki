A **Keogram** is an image giving a quick view of the night activity.
For each nighttime image a central vertical column 1 pixel wide is extracted. All these columns are then stitched together from left to right. This results in a timeline that reads from dusk to dawn.

To get the best results north should be at the top of the image.  If it's not, include `--rotate DEG` in the `KEOGRAM_EXTRA_PARAMETERS` variable in `config.sh`, where "DEG" is the degrees of rotation.
That way, using a fisheye lens, you end up with the bottom of the keogram being the southern horizon and the top being the northern horizon.

Note that the keogram will only show what happens at the meridian during the night and will not display events on the east or west.

The program can take multiple arguments:
```
Usage:  keogram -d <imagedir> -e <ext> -o <outputfile> [KEOGRAM_EXTRA_PARAMETERS]

Arguments:
-d | --directory <str> : directory from which to load images (required)
-e | --extension <str> : image extension to process (required)
-o | --output-file <str> : name of output file (required)
-r | --rotate <float> : number of degrees to rotate image, counterclockwise (0)
-s | --image-size <int>x<int> : only process images of a given size, eg. 1280x960
-h | --help : display this help message
-v | --verbose : Increase logging verbosity
-n | --no-label : Disable hour labels
-C | --font-color <str> : label font color, in HTML format (0000ff)
-L | --font-line <int> : font line thickness (3)
-N | --font-name <str> : font name (simplex)
-S | --font-size <float> : font size (2.0)
-T | --font-type <int> : font line type (1)
-Q | --max-threads <int> : limit maximum number of processing threads. (use all cpus)
-q | --nice-level <int> : nice(2) level of processing threads (10)
-x | --image-expand : expand image to get the proportions of source
-c | --channel-info : show channel infos - mean value of R/G/B
-f | --fixed-channel-number <int> : define number of channels 0=auto, 1=mono, 3=rgb (0=auto)

Font name is one of these OpenCV font names:
        Simplex, Plain, Duplex, Complex, Triplex, ComplexSmall, ScriptSimplex, ScriptComplex
Font Type is an OpenCV line type: 0=antialias, 1=8-connected, 2=4-connected
```

Example when running the program manually:
```
./keogram -d ./images/20180223/ -e jpg -o ./images/20180223/keogram/keogram.jpg --rotate 42 --font-size 2
```

To disable keograms, open `config/config.sh` and set

```
KEOGRAM="false"
```

**Tip**: if you set the `Image Width` and `Image Height` of your camera in the WebUI `Camera Settings` page to the actual values of your camera, keogram generation will skip any file that's not the correct size.  This will eliminate any garbage images that happen to be generated.

**Tip**: use -c for channel infos - Average value of the entire image and the individual channels (RGB)

**Tip**: use -x to avoid tall and narrow keograms