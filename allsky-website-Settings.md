The "allsky-website" package allows you to display your images on a website, either on your Pi or on another machine.  It can optionally add an overlay of constellations and other objects, as well as optional Aurora data from NOAA.  

## Configuration

To configure the website edit the `config.js` and `virtualsky.json` files.
On the Pi they are in `/var/www/html/allsky` unless you installed the website somewhere else (which is rare).

### `config.js` options
<details><summary>Click here</summary>

&nbsp;  
Any option whose default is **XX_need_to_update_XX** needs to be updated prior to using the website.  The latitude and longitude also need to be updated.  

| Option         | Default              | Description  |
| :------------- | :-------------       | :-----|
| title          | XX_need_to_update_XX | Title displayed next to the logo.  Can be anything you want, but keep it short. It is also displayed on the tab in your browser. |
| imageName      | /current/tmp/image.jpg | The image uploaded from your allsky camera.  On a remote web server this should normally by **image.jpg**. |
| * location       | XX_need_to_update_XX | The location of your camera. |
| * latitude       | **[Note]**           | Latitude of the camera as a decimal number, negative is Southern Equator. |
| * longitude      | **[Note]**           | Longitude of the camera, negative is west of the prime meridian. |
| az             | 0                    | Azimuth at the bottom of the image (0 is north, 90 is east, 180 is south, 270 is west). |
| * camera         | XX_need_to_update_XX | Your camera model. |
| * lens           | XX_need_to_update_XX               | Your camera's lens, for example, brand, mm, etc. |
| * computer       | **[Note]**           | Your Raspberry Pi model. |
| * owner          | XX_need_to_update_XX | The camera owner |
| overlaySize	 | 875                  | Size of the overlay, used for width and height. |
| overlayOffsetLeft | 0                 | Horizontal adjustment of the overlay in pixels (+/-) |
| overlayOffsetTop  | 0                 | Vertical adjustment of the overlay in pixels (+/-) |
| showOverlayAtStartup | false          | Determines whether or not the overlay should be displayed when the page is loaded |
| auroraForecast | false                | Displays the 3-day aurora forecast in the top right corner when set to `true` |
| auroraMap      | **[Note]**           | Aurora oval map for the "north" or "south" hemisphere |
| intervalSeconds | 10                  | Number of seconds between checks for new image.  Suggest to set to half the time between exposures. |

Items preceded by an asterisk are sent to the map server if you camera is on the [global allsky map](https://github.com/thomasjacquin/allsky/wiki/Putting-your-camera-on-the-global-allsky-map).

**[Note]** - On the Pi, these values are automatically set during installation based on what's in your camera settings and your detected Pi model. You can still change if you wish.  On remote servers these need to be updated manually.

***
</details>

&nbsp;
### `virtualsky.json` options
<details><summary>Click here</summary>

A complete list of options is [here](https://slowe.github.io/VirtualSky/#options).

| Option        | Default        | Description  |
| :------------ | :------------- | :----------  |
| id            | starmap        | This is used by the web page; **do not change**. |
| projection    | fisheye        | Leave at the default if your Allsky camera has a fisheye lens (most do). |
| width         | 960            | Width of constellation overlay in pixels. |
| height        | 960            | Height of constellation overlay in pixels. |
| constellations| true           | Show constellation lines? |
| mouse         | false          | Allow the mouse to rotate the overlay? Can be useful when trying to get the overlay to fit properly over your image. |
| gridlines_eq  | true           | Show the RA/Dec grid lines? |
| gridlineswidth| 0.75           | Width of RA/Dec grid lines. |
| keyboard      | true           | Allow keyboard controls? See the `virtualsky/virtualsky.js` file around line 3065 for a list of keyboard commands. If set to "true", type "?" when over the image for help information. |
| showdate      | false          | Show the date and time?  Not really needed if you add the date and time to your images. |
| showposition  | false          | Show/hide the latitude/longitude.  Not very useful since clicking on the camera icon on the left displays this information. |
| constellationlabels| true      | Show the constellation labels? |
| constellationboundaries| false | Show the constellation boundaries? |
| constellationboundarieswidth| 0.75 | Width of constellation boundary lines. |
| sky_gradient  | false          | Should the sky lighten toward the horizon? |
| gradient      | false          | Reduce the brightness of stars near the horizon? |
| transparent   | false          | Makes the sky background transparent. |
| showgalaxy    | true           | Show galaxies? |
| galaxywidth   | 0.75           | Width of the galaxy outline. |
| live          | true           | Update the display in real time? |
| lang          | en             | Language the object names should be in? Look in the `virtualsky/lang` directory for available languages. |
| objects       | virtualsky/messier.json   | Name of one or more file(s) that contains other objects to display. File names must be separated by semi-colons. |
| opacity       | 0.5            | Opacity of the constellation overlay, from 0.0 (invisible) to 1.0 (full brightness). |

</details>

&nbsp;  
***

## Adjusting image size and sky overlay
<details><summary>Click here</summary>

The default maximum width of the rectangular image from your camera that's displayed on the website is 960 pixels.  The part of that image that contains the sky is usually smaller and round, possible with the top and bottom cut off.  If you have a large monitor you may wish to increase that size.

To change maximum size of the image displayed:
* If the website is on your Pi, get into the `/var/www/html/allsky` directory.  If the website is on a remote server get into the `allsky` directory.
* Change both occurrences of **max-width: 960px** in the `allsky.css` file to the image size you want.
* Refresh your browser.  If the size doesn't change, press F12 in the browser, and on the right side, click on **Network**, then refresh the page.  If you don't see **Network** click on the **>>** to move the menu bar until you see it.
* If you set **RESIZE_UPLOADS="true"** in `allsky/config/config.sh` that size should be the same or greater than the size of the **max-width** value you set above.

If you display the sky overlay, you'll notice it no longer fits the image.  To fix that:
* Change the **width** and **height** in `virtualsky.json`.  These should be roughly the size of the circular image your lens produces (not the whole image) and width and height should normally be the same value.  At night it can be difficult to determine where the border of the lens image is, so this step may be easier during the day.
* Change  **overlaySize** in `config.js` to the same as the previous step.
* In `allsky.css`, search for **#starmap_container**.  Increase **height** - start setting it to the height of the size of the image you uploaded to the website.  If it's not large enough, the overlay will be cut off at the bottom.
* Adjust **overlayOffssetLeft** and **overlayOffsetTop** in `config.js` as needed.
* Change **az** in `config.js` in needed.

Getting the overlay to be placed over sky image in the correct size and orientation is a trial-and-error effort and may take some time.

### Tips:
* Increase the opacity of the overlay.  In `allsky.css`, search for **opacity** and increase it up to 1.0 (pure white).  It makes it easier to see the overlay.
* Optionally set **showOverlayAtStartup** in `config.js` to true.  It will eliminate the need to manually display the overlay every time you refresh the screen.
* Set **constellationlabels**, **showgalaxy**, and **gridlines_eq** to **false** in `virtualsky.json` so it's easier to compare the overlay with the actual sky.  Keeping **constellations** on can help identify stars, though.
* Setting **mouse** in `virtualsky.json` can be useful to allow you to rotate the sky overlay with the mouse.  This will give an indication if the overlay size and position are correct.
* In your browser, press F12 and click the checkbox to disable the cache.  The two files you'll be editing often aren't re-read when you refresh your browser; checking this box will force a re-read.
* Have multiple windows open:
  * One with where you are editing `config.js`
  * One where you are editing `virtualsky.json`
  * A big one that shows the full-size of the image (whatever you will use instead of 960 pixels).
* Get the size and placement of the overlay correct before dealing with the rotation (**az**).
* Increasing the **az** in `config.js` rotates the overlay clockwise.

</details>