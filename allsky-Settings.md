Once you've installed the "allsky" package there are a few configuration files you must modify.
If you have not installed the WebUI, it is **highly** recommended that you do since it simplifies administration of the AllSky software and provides a description of what each option does.  To install it, execute: `sudo gui/install.sh`.

### Camera settings
<details><summary>Click here</summary>
&nbsp;

**IMPORTANT NOTE FOR PEOPLE WITH AN RPiHQ CAMERA ON THE "BULLSEYE" OPERATING SYSTEM**

Several settings have different ranges on Bullseye versus Buster, so you'll need to update them.  For example, "Brightness" in Buster ranged from 0 (black) to 100 (white).  In Bullseye it's -100 to 100.
***

If you do not have the WebUI installed you'll need to determine what setting name corresponds to each WebUI setting below, and then manually edit the appropriate settings_*.json file in `~/allsky/config`.  Good luck.  It's much easier to install the WebUI.

The exact list of settings available depends on the camera you are using; settings specific to a camera type are listed as such.
The range of valid values varies by camera model so may not be shown below.  For example, the ZWO ASI183's maximum gain is 450 but the ASI178's is 510.  To determine your camera's range, set the `Debug Level` in the WebUI to 4 and then look in `/var/log/allsky.log`.  It will list the minimum, maximum, and default values for all the camera's capabilities.

> A future version of Allsky will display minimum and maximum values where appropriate, and will only display settings that the camera supports, like cooler temperature for cooled cameras.

<!-- THIS MAY CHANGE IN THE FUTURE.  THE RPiHQ width AND height BEHAVIOR HAS ONLY BEEN TESTED WITH LIBCAMERA.
the  a "digital zoom" whereby a the specified portion of the camera's sensor is used when taking a picture, but the picture is then expanded so **the final picture resolution is the same as the camera's resolution**.  0 turns off digital zoom and uses the sensor's maximum width. Look up your camera specifications to know what values are supported. If you want the final image to contain only a portion of what strikes the sensor, use the `CROP` setting in the `config/config.sh` file instead. 
-->

| WebUI Setting | Default | Description |
| ------------- | --------| ------------|
| **`Daytime settings`** | **`=====`** | **`The following settings impact daytime images.`** |
| Auto-Exposure| Yes | Turns on/off Auto-Exposure, which delivers properly exposed images even if the overall brightness of the sky changes (cloud cover, sun, etc.). |
| Max Auto-Exposure | 10000 | The maximum exposure in milliseconds when using Auto-Exposure.  Ignored if Auto-Exposure is off. |
| Manual Exposure | 0.5 | Manual exposure time in milliseconds.  If Auto-Exposure is on this value is used as a starting exposure. |
| Mean Target | 0.5 | (RPiHQ only)  The target mean brightness level when Auto-Exposure is on. Ranges from 0.0 (pure black) to 1.0 (pure white). Best used when Auto-Exposure and Auto-Gain are on. |
| Brightness | **note** | This setting changes the amount of light in images. |
| Delay | 5000 | Time in milliseconds to wait between 2 frames. |
| Auto-Gain | No | Should auto-gain be on?  Auto-Gain delivers properly exposed images even if the overall brightness of the sky changes.  With RPiHQ cameras, this should typically be turned on.  With ZWO cameras you'll probably want this off and use the lowest gain possible since daytime images are typically bright and don't need any gain. |
| Maximum Auto-Gain | **note** | Maximum gain when using Auto-Gain.  Ignored if Auto-Gain is off. |
| Gain | **note** | Gain is similar to ISO on regular cameras. When Auto-Gain is on, this value is used as a starting gain.  When Auto-Gain is off, increasing this produces brighter images, but with more noise. |
| Binning | 1x1 | Bin 2x2 collects the light from 4 pixels to form one larger pixel on the image. Bin 3x3 uses 9 pixels, etc. Increasing the bin results in smaller, lower-resolution images and reduces the need for long exposure. Look up your camera specifications to know what values are supported.  This variable is usually only changed during the day for testing. |
| **`Nighttime settings`** | **`=====`** | **`The following settings impact nighttime images.`** |
| Auto-Exposure | Yes | Same as the daytime setting. |
| Max Auto-Exposure | 20000 | Same as the daytime setting.   When Auto-Exposure is on, this value will be used as the delay between frames. |
| Manual Exposure | 10000 | Same as the daytime setting. |
| Mean Target | 0.2 | (RPiHQ only)  Same as the daytime setting. |
| Brightness | **note** | Same as the daytime setting. |
| Delay | 10 | Same as the daytime setting. |
| Auto-Gain | No | Same as the daytime setting.  With ZWO cameras **avoid using Auto-Exposure and Auto-Gain together** as it can produce unpredictable results. |
| Max Auto-Gain | **note** | Same as the daytime setting. |
| Gain | **note** | Same as the daytime setting. |
| Gain Transition Time | 15 | (ZWO only) Number of ***minutes*** over which to increase or decrease the gain when going from day-to-night or night-to-day images.  This helps smooth brightness differences.  Only works if nighttime Auto-Gain is off. 0 disables transitions. |
| Binning | 1x1 | Same as the daytime setting, but can be used at night to decrease exposure length. |
| **`Both settings`** | **`=====`** | **`The following settings impact daytime AND nighttime images.`** |
| Image Width | 0 | `0` uses the sensor's full width in pixels.  Otherwise, with **ZWO** cameras the `Width` and `Height` variables set a crop area around the center of the sensor, the same as the `CROP` setting in `config/config.sh`.  With **RPiHQ** cameras these variables decreases resolution of the full-sensor image, then increases the resolution, thereby negating the changes.  **There is no reason to set the `Width` and `Weight` with RPiHQ cameras. |
| Image Height | 0 |  Same as `Width` but for the sensor's height. |
| Image Type | auto | Image format: **auto**: automatically pick the best type of image based on the camera. If you have a color camera it will use RGB24; mono cameras use RAW16 if the output file is a .png, otherwise RAW8 is used. **RAW8**: 8-bit mono. **RGB24**: color (red, green, blue), 8 bits per channel. **RAW16**: 16-bit mono. bits. |
| Saturation | **note** | (RPiHQ only). Sets saturation from black and white to extra saturated. |
| Gamma | **note** | (ZWO only) This setting increases or decreases contrast between dark and bright areas. Gamma is not supported by all cameras. |
| Offset | 0 | (ZWO only) Adds about 1/10 the specified value to every pixel, which brightens the whole image. |
| Auto White Balance | No | Sets auto white balance.  When used, "Red balance" and "Blue balance" are used as starting points. |
| Red Balance | **note** | The intensity of the red component of the image. |
| Blue Balance | **note** | The intensity of the blue component of the image. |
| Quality | 95 | For JPG images, this specifies the quality - 0 (low quality) to 100 (high quality).  Larger numbers produce higher-quality, but larger, images.  For PNG, this is the amount of compression - 0 for no compression (but quicker to save) to 9 for highest compression (but slowest to save).  If you use very short delays between pictures you may want to play with these numbers to ensure the quickest delay possible. |
| Auto USB Bandwidth | Yes | (ZWO only) Automatically sets the USB bandwidth. |
| USB Bandwidth | 80 | (ZWO only) How much of the USB bandwidth to use. |
| Filename | image.jpg | The name of the image file. Supported extensions are JPG and PNG. If you have the Allsky Website installed, changing this value will also update the website's configuration file. |
| Rotation | None | (RPiHQ only)  How to rotate the image.  On the **Bullseye** operating system images can only be rotated 180 degrees. |
| Flip | No flip | How to flip the image (No flip, Horizontal, Vertical, or Both). |
| **`Image overlay settings`** | **`=====`** | **`The following settings impact image overlays.`**  See [this Wiki page](https://github.com/thomasjacquin/allsky/wiki/Overlays-Explained) for details on the image overlay. |
| Show Time| Yes | Display the time the picture was taken in the overlay? |
| Time Format | %Y%m%d %H:%M:%S | Determines the format of the displayed time.  Run "man 3 strftime" to see the options. |
| Show Temperature | Yes | (ZWO only) Display the camera sensor temperature in the overlay? |
| Temperature Units | Celsius | Determines what unit(s) the temperature will be displayed in (Celsius, Fahrenheit, or Both). |
| Show Exposure | Yes | Display the exposure time in the overlay? If Auto-Exposure is enabled, "(auto)" will appear after the exposure. |
| Show Gain | Yes | Display the gain in the overlay? If Auto-Gain is enabled, "(auto)" will appear after the gain. |
| Show Brightness | No | Display the brightness level in the overlay? |
| Show USB | No | (ZWO only) Display the USB Bandwidth in the overlay? This is primarily for debugging. |
| Show Mean Brightness | No | Display the mean (average) brightness in the overlay?  This value is used to determine the correct auto-exposure and auto-gain levels. 
| Show Focus Metric | No | (RPiHQ only) Display a focus metric in the overlay to help you focus the camera? |
| Text |  | Text overlay that appears below the time, in the same font. |
| Extra Text File| | The FULL path to a text file which will be displayed under other information. The file can contain multiple lines which will be displayed underneath each other. |
| Max Age Of Extra | 600 | If using the extra text file then it must be updated within this number of seconds, if not it will not be displayed. Set to 0 to ignore this check and always display it. |
| Line Height | 60 | The line height of the text displayed in the image.  If you change the font size then adjust this value if required. |
| Text X | 15 | Start of text from the left side, in pixels. |
| Text Y | 30 | tart of text from the top, in pixels. |
| Font Name | Simplex | Font type for the overlay. |
| Font Color | 255 255 255 | Font color in Blue, Green, and Red (BGR). NOTE: When using RAW 16 only the first two values are used i.e. 255 128 0. |
| Small Font Color | 0 0 255 | Small font color in BGR. NOTE: When using RAW 16 only the first two values are used i.e. 255 128 0. |
| Font Smoothness | Antialiased | Controls the smoothness of the fonts. |
| Font Size | 7 | Font size.  This is impacted by the sensor size so you'll need to experiment with this. |
| Font Weight | 1 | Font line thickness. |
| Use Outline Font | No | Should an outline to the text overlay be added to improve contrast? |
| **`Other settings`** | **`=====`** |  |
| Notification Images | Yes | Displays notification images, e.g., "Camera off during day" if daytime images are not being taken. |
| Cooling | No | (ZWO only) Turn on camera cooling for cameras that support it? |
| Target Temp. | 0 | (ZWO only) Sensor's target temperature _when cooler is enabled_. In degrees Celsius. |
| Latitude |  | Latitude of the camera. Must include **N** for North or **S ** for South. If you have the Allsky Website installed, changing this value will also update the website's configuration file. |
| Longitude |  | longitude of the camera. **E** for East or **W** for West. If you have the Allsky Website installed, changing this value will also update the website's configuration file. |
| Angle | -6 | Altitude of the Sun above or below the horizon at which capture should start/stop. Can be negative (Sun below horizon) or positive (Sun above horizon). 0=Sunset, -6=Civil twilight, -12=Nautical twilight, -18=Astronomical twilight.  See [this Wiki page](https://github.com/thomasjacquin/allsky/wiki/Angle-and-sunrise---sunset) for a description of Angle.   If you have the Allsky Website installed, changing this value will also update the website's configuration file.
| Histogram Box | 500 500 50 50 | (ZWO only) X and Y size of histogram box in pixels and the middle point of the box in percent. |
| Show Histogram Box | No | (ZWO only) Show the histogram box on the image? |
| Capture Dark Frames | No | Set to Yes to enable dark frame capture. In this mode, overlays are hidden. Don't forget to cover the lens first! |
| Locale | en_US.UTF-8 | Your locale, used to determine what the thousands and decimal separators are.   Type `locale` at a command prompt to see your choices (use the LC_NUMERIC entry). |
| Debug Level | 0 | Determines the amount of output in the log file (usually `/var/log/allsky.log` also can be viewed with `journalctl -u allsky`). |
| Version 0.8 Exposure | Yes | (ZWO only) Determines if the new version 0.8 exposure method is used (video capture stops between images). This decreases the sensor temperature between 5 - 15 degrees Celsius.  If you see ASI_ERROR_TIMEOUTs in the log file, try turning this off. See [issue 417](https://github.com/thomasjacquin/allsky/issues/417). |
| Always Show Advanced | No | Activate to always show the advanced options, which are typically not used very often, so are hidden. |

**note**: default is camera-dependent

**Allsky Map Settings** are described in the next section.

***
</details>


&nbsp;
### Allsky map settings
<details><summary>Click here</summary>
&nbsp;

If you want your allsky camera's location to display on the global allsky map, the information in the table below will be sent to the map server. This data is sent every other morning to ensure it's fresh.  The server automatically removes old data. Note that only a limited number of updates per day are allowed to catch bogus updates.

| WebUI Setting | Default | Description |
| ------------- | --------| ----------------|
|Show on Map | No | Activate to have your camera appear on the <a href='https://www.thomasjacquin.com/allsky-map'>Allsky map</a>. If off, the following settings are ignored. |
| Location | | The location of your camera.  You can put any level of detail you want, but there's no need to enter the country since it will be obvious by looking at the map. |
| Owner | | The owner of the camera - your name, an association name, an observatory, etc. |
| Website URL | | Your website's URL, for example: https://www.thomasjacquin.com/allsky. If your camera is not accessible on the Internet or you do not want the map page to link to your website, leave this field blank. |
| Image URL | | The URL to your allsky image, for example: https://wwww.thomasjacquin.com/allsky/image.jpg.  Right-click on the image and select _Copy Image Address_.  If you have the Allsky Website installed **on your Pi** and are using its image, you may need to set this field to "&lt;Pi name>/current/tmp/image.jgp" or whatever's in the `imageName` field of your website's `config.js` file. Be careful of using "http" versus "https", and after enabling **Show On Map**, look at the map to ensure you can see your image.  If your camera is not accessible on the Internet or you do not want the image to appear on the map page, leave this field empty. However, one of the main purposes of the map is to show pictures from cameras around the world, so adding your URL is **strongly** encouraged. |
| Camera | | The model of your camera, for example: ASI 224MC or RPiHQ. This field is required. |
| Lens | | The lens you're using on your camera, for example: Arecont 1.55. |
| Computer | | The computer inside your allsky enclosure, for example: Raspberry Pi 3.  This field is required. |
| Latitude & longitude | | These are described in the previous section and are required for your camera to appear on the global allsky map.  Their actual values are not displayed on the map, but users can zoom in to see exactly where the camera is.  If that bothers you, change their values slightly, but beware that the latitude and longitude are also used to determine when your daytime and nighttime are so changing their values too much can impact your daytime/nighttime settings. |
| Machine ID | | This is a unique ID that identifies your Pi and is sent to the server but is not on the WebUI since it is automatically set. |

&nbsp;
> **Note**: If you have the Allsky Website installed on your Pi, changing the **Location**, **Owner**, **Camera**, **Lens**, **Computer**, **Latitude**, **Longitude**, or **Angle** fields will also up update the website's configuration file.

***
</details>


&nbsp;
### Software settings 
<details><summary>Click here</summary>
&nbsp;

The `config/config.sh` file lets you configure the overall behavior of the software.
Options include dark frame subtraction, keogram and timelapse creation, and upload to a web host.
Note that with the WebUI, you can edit the file via the "Editor" link on the left side of the page.

| Configuration | Default | Description  |
| ------------- | --------| -------------|
| CAMERA | | Choose between ZWO and RPiHQ.  You MUST set this prior to using AllSky; if not, you'll receive an error message.
| IMG_UPLOAD | false | Upload the current image to a server (website, blog, host, etc.)? |
| IMG_DIR | current/tmp | Location of the image the website will use.  "current" is an alias for `/home/pi/allsky`. |
| IMG_RESIZE | false | Resize images before cropping, stretching, and saving. Adjust width and height according to your own sensor ratio. |
| IMG_HEIGHT | 2028 | The height of the resized image. |
| IMG_WIDTH | 1520 | The width of the resized image. |
| CROP_IMAGE | false | Crop images before stretching and saving. This is often used to remove most of the dark areas when using a fisheye lens. Note the image is cropped from the center so you will need to experiment with the correct settings. Cropped images on the left or top will likely need the "textx" and/or "texty" settings changed. |
| CROP_WIDTH | 640| The width of the resulting image. |
| CROP_HEIGHT | 480 | The height of the resulting image. |
| CROP_OFFSET_X | 0 | The x offset to use when cropping. To move the crop rectangle left, use a negative CROP_OFFSET_X. |
| CROP_OFFSET_Y | 0 | The y offset to use when cropping. To move the crop rectangle up, use a negative CROP_OFFSET_Y. |
| AUTO_STRETCH | false | Stretch the image? |
| AUTO_STRETCH_AMOUNT | 10 | How much to increase the contrast. 0 is none, 3 is typical and 20 is a lot. |
| AUTO_STRETCH_MID_POINT | 10% | Where the maximum change 'slope' in contrast should fall in the resultant image (0 is white; 50% is middle-gray; 100% is black). |
| RESIZE_UPLOADS | false | Resize uploaded pictures? |
| RESIZE_UPLOADS_SIZE | 962x720 | Sets the width x height of resized images being uploaded. |
| REMOVE_BAD_IMAGES | true | Remove corrupt or too bright/too dark images and their thumbnails before generating keograms and startrails? **We suggest always leaving this turned on**; if images are being removed that you don't want, change the THRESHOLDs below. |
| REMOVE_BAD_IMAGES_THRESHOLD_LOW | 1 | Images whose mean brightness is below this percent will be removed. Set to 0 to disable this check. |
| REMOVE_BAD_IMAGES_THRESHOLD_HIGH | 90 | Images whose mean brightness is above this percent will be removed (max: 100). Set to 0 to disable this check. |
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
| AUTO_DELETE | true | Enables automatic deletion of old images and videos. |
| DAYS_TO_KEEP | 14 | Number of days' data to keep before starting deleting.  If blank (""), then all days' data is kept. |
| WEB_DAYS_TO_KEEP | 28 | Number of days' of web data to keep before starting deleting.  If blank (""), then all days' web data is kept. |
| POST_END_OF_NIGHT_DATA | false | Send data to your server at the end of each night? |
| DARK_FRAME_SUBTRACTION | false | Enable hot pixels subtraction at night? |
| DAYTIME_CAPTURE | true | Capture images during the day? |
| DAYTIME_SAVE | false | Save images during the day?  They are always saved at night. |
| WEBUI_DATA_FILES |  | One or more colon-separated full path names to text files that contain user-supplied data to display on the WebUI's "System" page. See the [allsky-portal (WebUI)](https://github.com/thomasjacquin/allsky/wiki/allsky-portal) Wiki page for more information and an example of this setting. |
| UHUBCTL_PATH |  | If you have the "uhubctl" command installed enter its path name. uhubctl resets the USB bus an can sometimes eliminate ASI_ERROR_TIMEOUTs. |
| UHUBCTL_PORT | 2 | Enter the USB port the camera is on.  Port 1 is USB 2.0 and port 2 is USB 3.0. |
| CAMERA_SETTINGS_DIR | Either `/home/pi/allsky/config` or `/etc/raspap` | Do not change this line. |
| CAMERA_SETTINGS | n/a | Do not change this line. |
| ALLSKY_DEBUG_LEVEL | n/a | Do not change this line. |

***
</details>


&nbsp;
### Upload settings
<details><summary>Click here</summary>
&nbsp;

In order to upload files to your website (on the Pi or a remote site), you'll need to edit connection details in `config/ftp-settings.sh`.  Edit this file via the "Editor" link on the left side of the WebUI web page.

| Configuration | Default | Description |
| ------------- | ------- | ------------|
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
| REMOTE_PORT | | An optional port number for `lftp`.  Is rarely needed.  **NOTE: Not implemented yet**
| LFTP_COMMANDS | | Any additional commands needed by `lftp`. |

If you have the Allsky Website on your Pi, set these variables:
* `PROTOCOL="local"`
* `IMAGE_DIR=""`
* `VIDEOS_DIR="/var/www/html/allsky/videos"`
* `KEOGRAM_DIR="/var/www/html/allsky/keograms"`
* `STARTRAILS_DIR="/var/www/html/allsky/startrails"`

&nbsp;  
If you are using SSH Key with Amazon's Lightsail, copy the `ssh-key.pem.pem` file to your Pi, for example, in `~`, then execute `chmod 400 ~/ssh-key.pem` and set these variables:
* `PROTOCOL="sftp"`
* `REMOTE_HOST="remote host name"`
* `REMOTE_USER="remote user name"`
* `REMOTE_PASSWORD="n/a"`
* `LFTP_COMMANDS="set sftp:connect-program 'ssh -a -x -i  /home/pi/ssh-key.pem'"`

***
</details>

&nbsp;
### WEBUI_DATA_FILES configuration setting
<details><summary>Click here</summary>
&nbsp;

The `WEBUI_DATA_FILES` setting in `~/allsky/config/config.sh` allows you to specify a list of file names that contain information and buttons to add to the WebUI "System" page.  The data can be anything you want, but often contains weather and/or fan data.

> **NOTE: Your `allsky-portal` software must be at version 0.8.3 or later.**

> **NOTE: You need to provide script(s) to create file(s) in the format specified below.**
This tutorial assumes you are familiar with writing scripts; if so, the changes needed to implement WEBUI_DATA_FILES are very easy, despite the length of this tutorial.

Each file listed in the `WEBUI_DATA_FILES` variable contains one or more lines.  Blank lines and lines that begin with "#" are ignored.  The remaining lines must contain the fields listed in the tables below, separated by tabs. Each of these lines has its own entry on the "System" page.

There are three types of lines in a data file.  The first word of a line determines what type of line it is:
1. "data" lines specify basic, two-column information that goes before the first progress bar. These lines are good when the data has no associated status, for example, a simple on/off value, like: "Dew heater: &nbsp; &nbsp; on".  
1. "progress" lines display as progress bars like the CPU temperature bar on the "System" page.  Your bars go after the last system-supplied progress bar and are good when the data has an associated status, for example, when the CPU is too hot its bar turns red.  
1. "button" lines add a button to the page under the last system-supplied button, and are used to initiate an action like turning a dew heater on. 

The fields for each line type are described in the tables below.
The first column lists the purpose of the field.
The second column lists the type of data the field contains.
The third column describes the field.
The fourth column states whether or not the field _typically_ changes when the data is updated.

| "data" Fields | Field Type  | Description | Typically Changes |
| ------------- | ----------- | ------------| ----------------- |
| **type**      | text        | Must be **data**. Defines the line type. | Never. |
| **timeout**   | integer     | Number of seconds after the data file was created that the data should expire.  **0** disables the check. Expired data is displayed in red with "(EXPIRED)" appended to the label. | No. |
| **label**     | text        | The name for this data, for example: "Ambient temperature". | No. |
| **data**      | text        | The actual data - what should appear in the second column on the web page.  For example, for "20 C". | Yes - every time new data is written to the file. |

&nbsp;

| "progress" Fields | Field Type | Description | Typically Changes |
| ----------------- | ---------- | ----------- | ----------------- |
| **type**          | text       | Must be **progress**. | Never. |
| **timeout**       | integer    | Number of seconds after the data file was created that the data should expire.  **0** disables the check. Expired data is displayed in red with "(EXPIRED)" appended to the label. | No. |
| **label**         | text       | The name for this data, for example: "Dew point". | No. |
| **data**          | text       | The actual data to appear in the progress bar.  Typically a number followed by an optional unit specifier, for example, "20 C" for temperature, but could be any text. | Yes - every time new data is written to the file. |
| **minimum value** | integer    | The minimum possible value of **current value**; often 0, but for a temperature will usually be negative. | No. |
| **current value** | integer    | The current value of the data.  This determines how wide the progress bar is. Will typically be the same as **data** without the unit specifier, for example, "20".  This value should be between **minimum value** and **maximum value** inclusive. | Yes - every time new data is written to the file. |
| **maximum value** | integer    | The maximum possible value of **current value**; often 100, especially for percents.  For a temperature, use the highest value you expect the temperature to be. | No. |
| **danger**        | integer    | A **current value** greater than or equal to the **danger** value causes the progress bar to turn red. | No. |
| **warning**       | integer    | A **current value** greater than or equal to the **warning** value and less than the **danger** value causes the progress bar to turn amber. The progress bar will be green for any value less than **warning**. | No. |
            
&nbsp;

| "button" Fields  | Field Type | Description | Typically Changes |
| ---------------- | ---------- | ----------- | ----------------- |
| **type**         | text       | Must be **button**. | Never. |
| **message**      | text       | An optional status message that should appear near the top of the page after the button is pressed and the button command was successful.   For example, "Dew heater turned on". If not successful an error message is displayed containing any output from the command. Use "-" to indicate no message should be displayed on success (error messages will still be displayed). | No. |
| **command**      | text       | The program that should be executed when the button is pressed.  For example, "/home/pi/turn_on_dew_heater.sh". If needed you can prepend "sudo" to the command. | No. |
| **button color** | text       | The button's color.  Choices are: red, green, blue, yellow, cyan, white, and black.  If you want a different color add it to the end of `/var/www/html/dist/css/custom.css`. | No. |
| **FA icon**     | text       | The Fonts Awesome (FA) icon on the button.  For example, the right-facing triangle on the "Start allsky" button has an FA icon of "play".  If you don't want an icon on the button, enter "-". | No. |
| **button label** | text       | What should appear on the button face, for example, "Enable dew heater". | No. |

***


### Example
Let's assume you have a weather station that provides the ambient temperature, humidity, and dew point, and the dome over your camera has a dew heater.

You wrote a script called `/home/pi/weather/getWeatherData.sh` that polls the weather station and writes the ambient temperature, humidity, and dew point to a file called `/home/pi/weather/weatherdata.txt` every minute. You must manually turn the dew heater on and off via a Python script called `/home/pi/dewheater/toggleDewHeater.py`.
The `toggleDewHeater.ph` command toggles the status of the dew heater and writes the new status (either "on" or "off") to `/home/pi/dewheater/status.txt` whenever you call the program.

To get all this working, follow the steps below:

#### Determine what data you want to display.
You want to display the temperature, humidity, dew point, and dew heater status.  You will use both the humidity and dew point numbers to determine if you should turn the dew heater on or off via a toggle button you will add to the web page.  You want the ambient temperature in Celsius and Fahrenheit.

You will add the following to the WebUI's "System" page:
* temperature
* humidity
* dew point
* dew heater status
* a button to toggle the dew heater on/off

#### Determine what you want to call the items
This is pretty easy.  You will set the **label** fields for the temperature, humidity, dew point, and dew heater status to "Ambient temperature", "Humidity", "Dew point", and "Dew heater status" respectively.  The dew heater toggle button will have a **button label** of "Toggle dew heater".

### Determine how you want the data displayed
The temperature is just a number with no "good" or "bad" value so you will display it as "data".

Although the dew point is also just a number, you want to highlight it when it's getting close to the ambient temperature so you'll know it's possible for dew to form.  Hence, you'll display it as a "progress" bar.

If the humidity gets too high you want to call attention to it, so you'll display it as a "progress" bar.

The dew heater toggle switch will be a "button".

#### Determine expiration timeout
If the weather data gets too old it may fool you into turning the dew heater off when it should remain on, so you want its data to expire.  Your weather station provides new data every minute.  If it misses a minute or two you don't want the data on the "System" page to turn red, so you will set the temperature and dew point **timeout** fields to 300 (5 minutes).  Just for fun you will set the humidity **timeout** value to 600 (10 minutes).

The dew heater status information doesn't change unless you manually turn it on or off, so you don't want it's status to expire, hence will use 0 for its **timeout** value.

Timeout values don't apply to buttons.

#### For "progress" bars, determine the "danger" and "warning" cutoffs and "minimum value" and "maximum value"
You've noticed that when the humidity gets above 90% you get dew on the inside of the dome, so you will set the dew heater **danger** value to 85.  You aren't sure what to use for the **warning** value so you'll initially set it to 75, and will adjust it later if needed.  
By definition humidity ranges from 0% to 100% so use 0 and 100 for its **minimum value** and **maximum value** respectively.

The cutoffs for the dew point will vary based on the temperature so will require some logic in `getWeatherData.sh`.  Let's say you decide to set the dew point **danger** cutoff to be 90% _of the ambient temperature_, and the **warning** cutoff to be 80%.  This means if the ambient temperature is 20 C, the dew point **danger** cutoff would be 18 C (20 * 0.9) and the **warning** cutoff would be 16 C (20 * 0.8).  
You aren't interested in dew point values significantly less than the ambient temperature since the chance of dew in those cases is almost zero, so you'll set the dew point **minimum value** to the ambient temperature minus 5 degrees.
Likewise, you aren't interested in dew point values significantly greater than the ambient temperature since it's almost certain there will be dew, so you'll set the **maximum value** to the dew point **danger** value plus 3 degrees.  This in effect sets the left side of the progress bar to be (ambient - 5) and the right side of the bar to be (**danger** + 3).  
[This may be confusing now, but will clear up when you see what it looks like and play around with different values.]


The other items are of type "data" and "button" so this step doesn't apply to them.

#### Determine what button(s) should look like
You like green so will make the dew heater toggle button green by specifying its **button color** as "green".

You want an icon on the button since the other buttons have icons, so you go to the [Font Awesome](https://fontawesome.com/v4/icons/) web page to look for an icon (Allsky uses Font Awesome version 4.7).  You pick the "random" icon so will set the button's **FA icon** field to "random".

#### Modify the `WEBUI_DATA_FILES` variable
You need to enter the names of your files in the `WEBUI_DATA_FILES` variable of the `config/config.sh` file, but how many files should you have? You could put everything in one file but you have two scripts that create files and would need to coordinate between them so they don't overwrite each other.  You decide on three data files - one with the weather data, one with the dew heater status, and one with the dew heater button information.  You could have put the button information in the first or second file, but to simplify the `toggleDewHeater.ph` script you put it in a 3rd file that will never change.  You call the 3rd file `/home/pi/dewheater/button.txt`. 

This is what you use:
~~~
WEBUI_DATA_FILES="/home/pi/weather/weatherdata.txt:/home/pi/dewheater/status.txt:/home/pi/dewheater/button.txt
~~~
**Note**: the file names must be full path names and must be separated by colons (":").

The "data", "progress", and "button" lines in the first file will come first on the "System" page; those in the second file will come second on the "System" page, etc.  You can change the order items appear on the "System" page by changing the order of files in the `WEBUI_DATA_FILES` variable.

#### Create/modify scripts to update the data file(s)
The `getWeatherData.sh` script needs to write the three weather "data" lines to `/home/pi/weather/weatherdata.txt`.
It helps if you have the script create header lines in the output file so you remember what field is what.

The program's logic would be:
1. Get the data from the hardware.
1. Optionally write the "data" header line to `/home/pi/weather/weatherdata.txt`.
1. Calculate the Fahrenheit ambient temperature based on the Celsius value returned by the hardware. 
1. Append the Ambient temperature "data" line to the file.
1. Optionally append the "progress" header line to the file.
1. Calculate new **danger**, **warning**, **minimum value**, and **maximum value** numbers for the Dew point based on the ambient temperature.
1. Append the Dew point "progress" line to the file.
1. Append the Humidity "progress" line to the file.
1. Wait for the next update from the hardware, then go back to step 1.

Using the decisions you made above, the `/home/pi/weather/weatherdata.txt` would look like the following, assuming the temperature was 20 C, the dew point was 17 C, and the humidity was 87%.
~~~
# Type	 timeout Label                  Data
data	 300	Ambient temperature	20 C (68 F)

# Type	        timeout Label           Data    Min     Current Max     Danger  Warning
progress	300	Dew point	17 C	12	17	21	18	16
progress	600	Humidity	87%	0	87	100	85	75
~~~
Note all fields are separated by **tabs**.  The header lines (which are ignored since they begin with "#") can be in any format, so to make it easier to make sure you have the correct fields you added multiple spaces between their columns to line them up with the data fields below.

The `toggleDewHeater.py` program needs to write the "data" line for the dew heater status to `/home/pi/dewheater/status.txt` every time it is executed.
Its logic is:
1. Get the dew heater status from the hardware.
1. Toggle the status.
1. Optionally write the "data" header line to `/home/pi/dewheater/status.txt`.
1. Append the new dew heater status "data" line to the file.
1. Output "Dew heater turned on" or "Dew heater turned off".
1. Exit.

The `/home/pi/dewheater/status.txt` file will look like the following after clicking the button, assuming the dew heater is currently off.

~~~
# Type	 Timeout Label                  Data
data	 0	Dew heater status	on
~~~

Since the toggle button won't change, create the `/home/pi/dewheater/button.txt` file manually:
~~~
# Type  message command                                 Color   FA icon Button label
button	-	/home/pi/dewheater/toggleDewHeater.py	green	random	Toggle dew heater
~~~
Notice the **message** field is "-" which means there's no message to display on success.  This is because the `toggleDewHeater.py` command outputs "Dew heater turned on" or "Dew heater turned off", and that output is displayed as a message.  Remember that if `toggleDewHeater.py` exits with a failure (i.e., a non-0 exit code) any error message it outputs will be displayed as an error message on the web page so you should make sure those error messages are useful.

When you press the "Toggle dew heater" button or call `toggleDewHeater.py` from the command line, it will update the `/home/pi/dewheater/status.txt` file by changing the "off" to "on" or vice versa.  The rest of the file remains the same.

**Note**: Commands listed in a button's **command** field must be executable by the web server running as group **www-data**, and must be in a directory that web server has permissions to get to.  `chmod g+x /home/pi/dewheater/toggleDewHeater.py` will fix permissions on the command.


#### Test, test, test.  Then test some more.
To get a feel for what things look like and how the above actually works, copy/paste the above file examples to `/home/pi/weather/weatherdata.txt`, `/home/pi/dewheater/status.txt`, and `/home/pi/dewheater/button.txt` files on your Pi.  Then add
~~~
WEBUI_DATA_FILES="/home/pi/weather/weatherdata.txt:/home/pi/dewheater/status.txt
~~~
to `allsky/config/config.sh`.  Now, go to the "System" page in the WebUI and in addition to the normal information you should see the items you added.  Refreshing the screen won't change those items since the data files are not being updated yet.

Clicking the "Toggle dew heater" button should display a red message at the top of the web page that says "'/home/pi/dewheater/toggleDewHeater.py' failed: sh: 1: /home/pi/dewheater/toggleDewHeater.py: not found".  That's the output when the web page tried to execute '/home/pi/dewheater/toggleDewHeater.py' which doesn't exist.

Try making changes to the three files you created.  For example, change the **command** for the button to "echo Hello, world!".  When you next click on the button you should see a green message at the top saying "Hello, world!".  Now change it to "echo Hello, world!; exit 1".  What happens now?

After you understand what's happening and why, start modifying your script(s) to put your own data into the required format.

#### Tips
To see what the button colors look like, add the following lines to `/home/pi/dewheater/button.txt`:
~~~
button	-	/home/pi/dewheater/toggleDewHeater.py	red	random	red
button	-	/home/pi/dewheater/toggleDewHeater.py	green	random	green
button	-	/home/pi/dewheater/toggleDewHeater.py	blue	random	blue
button	-	/home/pi/dewheater/toggleDewHeater.py	yellow	random	yellow
button	-	/home/pi/dewheater/toggleDewHeater.py	cyan	random	cyan
button	-	/home/pi/dewheater/toggleDewHeater.py	white	random	white
button	-	/home/pi/dewheater/toggleDewHeater.py	black	random	black
~~~

#### Troubleshooting
If you get a message about the first field needing to be "data", "progress", or "button" but those words ARE at the beginning of a line, the fields probably aren't separated by tabs.  If you get a message saying you don't have the correct number of fields, count them to verify, and make sure the fields are separated by tabs, not spaces.

***
</details>
&nbsp;


### [MORE TO COME ...]
<details><summary>Click here</summary>
&nbsp;

These color balances work for some people on Buster (raspistill):
* RPiHQ Red: 3.24,  Blue: 1.47
* RPiHQ no AWB, Red: 2.8, Blue: 2.2, Saturation: 40

Luc Bodson uses these with RPiHQ and libcamera:
* IR filter in place: Saturation: 1.4, AWB, Red: 3.47, Blue: 1.6
* IR filter removed: Saturation: 0.5, no AWB, Red: 1.0, Blue 1.6

</details>