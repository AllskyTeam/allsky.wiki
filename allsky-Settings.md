Once you've installed the "allsky" package there are a few configuration files you must modify.
If you have not installed the WebUI, it is **highly** recommended that you do since it simplifies administration of the AllSky software and provides a description of what each option does.  To install it, execute: `sudo gui/install.sh`.

### Camera settings
<details><summary>Click here</summary>

**IMPORTANT NOTE FOR PEOPLE WITH AN RPiHQ CAMERA ON THE "BULLSEYE" OPERATING SYSTEM**

Several settings have different ranges on Bullseye versus Buster, so you'll need to update them.  For example, "Brightness" in Buster ranged from 0 (black) to 100 (white).  In Bullseye it's -100 to 100.
***

The first configuration file is called `settings_RPiHQ.json` or `settings_ZWO.json`, depending on which camera type you have. It contains the camera parameters such as exposure, gain, delay, etc.  Many settings have both a daytime ("dayXXXX") and nighttime ("nightXXXX") version.
If you have the WebUI installed you don't need to know anything about the files themselves as the WebUI hides those details.  If you do NOT have the WebUI those files are in `~/allsky/config` and need to be edited manually.

The exact list of settings available depends on the camera you are using, but in general, the RPiHQ camera has fewer settings.
The range of valid values varies by camera model so is not shown below.  For example, the ZWO ASI183's maximum gain is 450 but the ASI178's is 510.  To determine your camera's range, set the `Debug Level` in the WebUI to 4 and then look in `/var/log/allsky.log`.  It will list the minimum, maximum, and default values for all the camera's capabilities.

If you do NOT have the WebUI installed, use "0" for "No" and "1" for "Yes" when manually editing the appropriate `settings_*.json` file.  Also, use "1" for "1x1" binning, "2" for "2x2", etc.

The table below gives the label in the WebUI as well as the variable name in the settings_CAMERA.json file.

| WebUI Setting (variable)    | Default     | Additional Info |
| ----------- | ----------- | ----------------|
| width | 0 | 0 means max width. Look up your camera specifications to know what values are supported. |
| height | 0 |  0 means max height. Look up your camera specifications to know what values are supported. |
| dayautoexposure | Yes | Should auto-exposure be on during **daytime**? Auto-exposure delivers properly exposed images throughout the day even if the overall brightness of the sky changes (cloud cover, sun, etc). Since daytime exposures are short, there is no daytime "maxexposure". This option is usually only disabled for testing. |
| dayexposure | 0.5 | **Day**time manual exposure time in milliseconds.  Normally daytime auto-exposure will be used; if so, this value is used as a starting exposure. |
| daybrightness | 50 | This setting changes the amount of light in **daytime** images. |
| daydelay | 5000 | Time in milliseconds to wait between 2 frames during the day. |
| daybin | 1x1 | Bin 2x2 collects the light from 4 photosites to form 1 pixel on the image. bin 3 uses 9 photosites, etc. Increasing the bin results in smaller images and reduces the need for long exposure. Look up your camera specifications to know what values are supported.  This variable is usually only changed during the day for testing. |
| nightautoexposure | Yes | Should auto-exposure be on at **night**? When on, *maxexposure* value will be used as the delay between timelapse frames. |
| nightmaxexposure | 20000 | This is the maximum exposure for **night** images when using auto-exposure.
| nightexposure | 10000 | **Night**time manual exposure in milliseconds. |
| nightautogain | No | Should auto-gain be on at **night**? This mode will adjust the gain of night images when the overall brightness of the sky changes (cloud cover, moon, aurora, etc). **Avoid using autoexposure and autogain together** as it can produce unpredictable results (dark frames, but not always).|
| nightmaxgain | 200 | Maximum gain for **night** images when using auto-gain.|
| nightgain | 50 | Gain for **Night** images. During the day, gain is always set to 0. |
| nightdelay | 10 | Time in milliseconds to wait between 2 frames at night. |
| nightbin | 1x1 | Similar to "daybin" but for night. |
| nightbrightness | 50 | This setting changes the amount of light in **nighttime** images. |
| gaintransitiontime | 15 | Number of minutes to transition gain between daytime and nighttime, i.e., ramp up or ramp down gain. |
| gamma | 50 | This setting increases or decreases contrast between dark and bright areas. Gamma is not supported by all cameras. |
| autowhitebalance | No | Sets auto white balance.  When used, "wbr" and "wbb" are used as starting points. |
| wbr | 53 | This is the intensity of the red component of the image. |
| wbb | 90 | This is the intensity of the blue component of the image. |
| type | 99 | Image format. 0=RAW 8 bits, 1=RGB 24 bits, 2=RAW 16 bits, 99=auto (if you have a color camera it will use RGB; mono cameras use RAW16 if the output file is a .png, otherwise they use RAW8). |
| quality | 95 | Compression of the image. 0 (low quality) to 100 (high quality) for JPG images, 0 to 9 for PNG. |
| autousb | Yes | Automatically determine the USB bandwidth? |
| usb | 80 | How much of the USB bandwidth to use. |
| filename | image.jpg | This is the name of the image file. Supported extensions are JPG and PNG. |
| flip | No flipping | How to flip the image (No flipping, Horizontal, Vertical, or Both). |
| text |  | Text overlay that appears below the time, in the same font. |
| extratext | | (ZWO ONLY) The FULL path to a text file which will be displayed under other information. The file can contain multiple lines which will be displayed underneath each other. |
| extratextage | 600 | (ZWO ONLY) If using the extra text file then it must be updated within this number of seconds, if not it will not be displayed. Set to 0 to ignore this check and always display it. |
| textlineheight | 60 | (ZWO ONLY) The line height of the text displayed in the image, if you change the font size then adjust this value if required. |
| textx | 15 | Horizontal text placement from the left. |
| texty | 30 | Vertical text placement from the top. |
| fontname | 0 | Font type for the overlay. 0=Simplex, 1=Plain, 2=Duplex, 3=Complex, 4=Triplex, 5=Complex small, 6=Script simplex, 7=Script complex. |
| fontcolor | 255 255 255 | Font color in Blue, Green, and Red (BGR). NOTE: When using RAW 16 only the first two values are used i.e. 255 128 0. |
| smallfontcolor | 0 0 255 | Small font color in BGR. NOTE: When using RAW 16 only the first two values are used i.e. 255 128 0. |
| fontsize | 7 | Font size. |
| fonttype | 0 | Controls the smoothness of the fonts. 0=Anti-aliased, 1=8 Connected, 2=4 Connected. |
| fontline | 1 | font line thickness. |
| outlinefont | No | Should an outline to the text overlay be added to improve contrast? |
| latitude | 60.7N | Latitude of the camera. N for North and S for South. |
| longitude | 135.05W | longitude of the camera. E for East and W for West. |
| angle | -6 | Altitude of the Sun above or below the horizon at which capture should start/stop. Can be negative (Sun below horizon) or positive (Sun above horizon). 0=Sunset, -6=Civil twilight, -12=Nautical twilight, -18=Astronomical twilight.
| showTime | Yes | Display the time the picture was taken? |
| timeformat | %Y%m%d %H:%M:%S | Determines the format of the displayed time.  Run "man 3 strftime" to see the options. |
| showTemp | Yes | Display the camera sensor temperature? |
| temptype | C | Determines what unit(s) the temperature will be displayed in: C=Celsius, F=Fahrenheit, B=Both. |
| showExposure | Yes | Display the exposure time in the overlay? If auto-exposure is enabled, "(auto)" will appear after the exposure. |
| showGain | Yes | Display the gain in the overlay? If auto-gain is enabled, "(auto)" will appear after the gain. |
| showBrightness | No | Display the brightness level in the overlay? |
| showHistogram | No | Display the histogram mean level in the overlay? |
| darkframe | No | Set to Yes to enable dark frame capture. In this mode, overlays are hidden. |
| histogrambox | 500 500 50 50 | X and Y size of histogram box in pixels and the middle point of the box in percent. |
| showhistogrambox | No | Show the histogram box on the image? |
| notificationimages | Yes | Set to No to disable notification images, e.g., "Camera off during day" if daytime images are not being taken. |
| newexposure | Yes | Determines if the new version 0.8 exposure method is used. If you see ASI_ERROR_TIMEOUTs in the log file, try setting this to 0. See [issue 417](https://github.com/thomasjacquin/allsky/issues/417). |
| debuglevel | 1 | Determines the amount of output in the log file (usually `/var/log/allsky.log` also can be viewed with `journalctl -u allsky`). |

***
</details>

### Software settings 
<details><summary>Click here</summary>

The `config/config.sh` file lets you configure the overall behavior of the software.
Options include dark frame subtraction, keogram and timelapse creation, and upload to a web host.
Note that with the WebUI, you can edit the file via the "Editor" link on the left side of the page.

| Configuration | Default     | Additional Info |
| ------------- | ----------- | ----------------|
| CAMERA | | Choose between ZWO and RPiHQ.  You MUST set this prior to using AllSky; if not, you'll receive an error message.
| IMG_UPLOAD | false | Upload the current image to a server (website, blog, host, etc.)? |
| IMG_DIR | current/tmp | Location of the image the website will use.  "current" is an alias for `/home/pi/allsky`. |
| IMG_RESIZE | false | Resize images before cropping, stretching, and saving. Adjust width and height according to your own sensor ratio. |
| IMG_HEIGHT | 2028 | The height of the resized image. |
| IMG_WIDTH | 1520 | The width of the resized image. |
| CROP_IMAGE | false | Crop images before stretching and saving. This can be used, for example, to crop out most of the dark border when using a fisheye lens. Note the image is cropped from the center so you will need to experiment with the correct settings. Cropped images may need the "textx" and/or "texty" settings changed. |
| CROP_WIDTH | 640| The width of the resulting image. |
| CROP_HEIGHT | 480 | The height of the resulting image. |
| CROP_OFFSET_X | 0 | The x offset to use when cropping. |
| CROP_OFFSET_Y | 0 | The y offset to use when cropping. |
| AUTO_STRETCH | false | Stretch the image? |
| AUTO_STRETCH_AMOUNT | 10 | How much to increase the contrast. 0 is none, 3 is typical and 20 is a lot. |
| AUTO_STRETCH_MID_POINT | 10% | Where the maximum change 'slope' in contrast should fall in the resultant image (0 is white; 50% is middle-gray; 100% is black). |
| RESIZE_UPLOADS | false | Resize uploaded pictures? |
| RESIZE_UPLOADS_SIZE | 962x720 | Sets the width x height of resized images being uploaded. |
| REMOVE_BAD_IMAGES | true | Remove corrupt or too bright/too dark images and their thumbnails before generating keograms and startrails? |
| REMOVE_BAD_IMAGES_THRESHOLD_LOW | 1 | Images whose mean brightness is below this percent will be removed. |
| REMOVE_BAD_IMAGES_THRESHOLD_HIGH | 90 | Images whose mean brightness is above this percent will be removed (max: 100). |
| TIMELAPSE | true | Build a timelapse video at the end of the night? |
| TIMELAPSEWIDTH | 0 | Overwrite the width of the generated timelapse, must be divisible by 2. |
| TIMELAPSEHEIGHT | 0 | Overwrite the height of the generated timelapse, must be divisible by 2. |
| TIMELAPSE_BITRATE | 2000k | Bitrate the timelapse video will be created with.  Higher values produce better quality video but larger files.  Make sure to include the trailing "k". |
| FPS | 25 | The timelapse video frame rate (Frames Per Second). |
| VCODEC | libx264 | Encoder used to create the timelapse video. |
| FFLOG | warning | Level of debugging information output when creating a timelapse.  Set to "info" for more output. |
| KEEP_SEQUENCE | false | Keep the sequence of symbolic links created when creating a timelapse? |
| TIMELAPSE_PARAMETERS | | Any additional timelapse parameters.  Run `ffmpeg -?` to see the options. |
| UPLOAD_VIDEO | false | Upload the timelapse video to a server? |
| KEOGRAM | true | Build a keogram at the end of the night? |
| KEOGRAM_EXTRA_PARAMETERS | various | Additional keogram parameters.  Execute `./keogram --help` for a list. |
| UPLOAD_KEOGRAM | false | Upload the keogram image to your server? |
| STARTRAILS | true | Stack images to create a startrail at the end of the night? |
| BRIGHTNESS_THRESHOLD | 0.1 | Brightness level above which images are discarded (moon, head lights, aurora, etc.). |
| UPLOAD_STARTRAILS | false | Upload the startrails image to your server? |
| THUMBNAIL_SIZE_X | 100 | Sets the width of thumbnails. |
| THUMBNAIL_SIZE_Y | 75 | Sets the height of thumbnails. |
| AUTO_DELETE | true | Enables automatic deletion of old images and videos |
| NIGHTS_TO_KEEP | 14 | Number of nights to keep before starting deleting. Needs AUTO_DELETE=true to work. |
| POST_END_OF_NIGHT_DATA | false | Send data to your server at the end of each night? |
| DARK_FRAME_SUBTRACTION | false | Enable hot pixels subtraction at night? |
| DAYTIME_CAPTURE | true | Capture images during the day? |
| DAYTIME_SAVE | false | Save images during the day?  They are always saved at night. |
| WEBUI_DATA_FILES |  | One or more colon-separated full path names to text files that contain additional data to display on the WebUI's "System" page. Each file contains one or more data lines - each one will have its own line on the "System" page.  Blank lines and lines that begin with "#" are ignored.  Each data line must contain the fields listing in the tables below, separated by tabs. |
| UHUBCTL_PATH |  | If you have the "uhubctl" command installed enter its path name. uhubctl resets the USB bus an can sometimes eliminate ASI_ERROR_TIMEOUTs. |
| UHUBCTL_PORT | 2 | Enter the USB port the camera is on.  Port 1 is USB 2.0 and port 2 is USB 3.0. |
| CAMERA_SETTINGS_DIR | Either `/home/pi/allsky/config` or `/etc/raspap` | Path to the camera settings file.  Set automatically. |
| CAMERA_SETTINGS | n/a | Do not change this line. |
| ALLSKY_DEBUG_LEVEL | n/a | Do not change this line. |

&nbsp;

"data" lines go before the first system-supplied progress bar. These lines are good when the data has no associated status.  
"progress" bars go after the last system-supplied progress bar and are good when the data has an associated status.  
"buttons" go under the last system-supplied button and are used to initiate some action.  

| "data" Fields | Field Type        | Meaning |
| ------------- | ----------- | --------|
| **type** | text | Must be "data". Describes the type of line this is.
| **date/time** | text | The date and time the data was created, in the format: yyyy-mm-dd hh:mm:ss. |
| **timeout** | integer | Number of seconds after **date/time** the data should expire.  **0** disables the check. Expired data will be silently ignored. 
| **label** | text| The name for this data, for example: "Ambient temperature". |
| **data** | text | What should appear in the second column on the web page.  Typically a number followed by an option unit specifier, for example, "20 C" for temperature, but could be any text. |

&nbsp;

| "progress" Fields | Field Type        | Meaning |
| ------------- | ----------- | --------|
| **type** | text | Must be "progress".  Describes the type of line this is.
| **date/time** | text | The date and time the data was created, in the format: yyyy-mm-dd hh:mm:ss. |
| **timeout** | integer | Number of seconds after **date/time** the data should expire.  **0** disables the check. Expired data will be silently ignored. 
| **label** | text| The name for this data, for example: "Ambient temperature". |
| **data** | text | What should appear in the progress bar.  Typically a number followed by an option unit specifier, for example, "20 C" for temperature, but could be any text. |
| **minimum value** | integer | The minimum possible value; often 0. |
| **current value** | integer | The current value.  This determines how wide the progress bar is. Will typically be the same as **data** without the unit specifier, for example, "20".  This value should be between "minimum value" and "maximum value" inclusive. |
| **maximum value** | integer | The maximum possible value; often 100. |
| **danger** | integer | A "current value" greater than or equal to "danger" causes the progress bar to turn red.
| **warning** | integer | A "current value" less than "danger" but greater than or equal to "warning" causes the progress bar to turn amber. Any value below "warning" causes the progress bar to be green. |

&nbsp;

| "button" Fields | Field Type        | Meaning |
| ------------- | ----------- | --------|
| **type** | text | Either "data", "progress", or "button".  Describes the type of line this is.
| **date/time** | text | The date and time the data was created, in the format: yyyy-mm-dd hh:mm:ss. |
| **timeout** | integer | Number of seconds after **date/time** the data should expire.  **0** disables the check. Expired data will be silently ignored. 
| **message** | text| A message that should appear when the button is pressed.  For example, "Turning on dew heater". |
| **action** | text | The program that should be executed when the button is pressed.  For example, "/home/pi/turn_on_dew_heater.sh". |
| **button class** | text | The button's class, usually used to determine the color of the button.  Common classes are "btn-success" (green), "button-warning" (amber), and "btn-danger" (red). |
| **fa class** | text | The Fonts Awesome class that creates an icon on the button.  For example, the right-facing triangle on the "Start allsky" button has an fa class of "fa-play". |
| **button label** | text | What should appear on the button face, for example, "Enable dew heater". |

***
</details>

### Upload settings
<details><summary>Click here</summary>

In order to upload files to your website, you'll need to edit connection details in `config/ftp-settings.sh`.  Edit this file via the "Editor" link on the left side of the page.

| Configuration     | Default     | Additional Info |
| ----------- | ----------- | ----------------|
| PROTOCOL |  | How the file should be uploaded. Choose between `ftp`, `sftp`, `S3`, `scp`, or `local`. |
| IMAGE_DIR |  | The remote directory where the current "image.jpg" file should go. NOTE: You must create these directories on the remote host. |
| VIDEOS_DIR |  | The remote directory where the timelapse video should go. |
| VIDEOS_DESTINATION_NAME | | Remote name of the timelapse video file.  If not specified it's the same as on the Pi. |
| WEB_VIDEOS_DIR | | Location on the Pi to copy the timelapse video to, _in addition to_ uploading it. |
| KEOGRAM_DIR |  | The remote directory where the keogram image should go. |
| KEOGRAM_DESTINATION_NAME | | Remote name of the keogram image file.  If not specified it's the same as on the Pi. |
| WEB_KEOGRAM_DIR | | Location on the Pi to copy the keogram file to, _in addition to_ uploading it. |
| STARTRAILS_DIR |  | The remote directory where the startrails image should go. |
| STARTRAILS_DESTINATION_NAME | | Remote name of the startrails file.  If not specified it's the same as on the Pi. |
| WEB_STARTRAILS_DIR | | Location on the Pi to copy the startrails file to, _in addition to_ uploading it. |
| REMOTE_HOST |  | Your remote host server or IP. |
| REMOTE_USER |  | Your remote user name. |
| REMOTE_PASSWORD |  | Your ftp / sftp password. |
| LFTP_COMMANDS | | Any additional commands needed by `lftp`. |

***
</details>

### [MORE TO COME ...]
<details><summary>Click here</summary>

These color balances work for some people:
* RPiHQ Red: 3.24,  Blue: 1.47
* RPiHQ AWB: Disabled, Red: 2.8, Blue: 2.2, Gamma: 40

</details>