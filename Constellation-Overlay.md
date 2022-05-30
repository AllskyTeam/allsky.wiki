The Allsky Website allows an overlay to appear on the image which can contain constellations, stars, objects, and other items.  You can view the overlay by clicking on the icon of Cassiopeia on the left side of the Website page.

## Adjusting image size

The default maximum width of the image  ​that's displayed on the website is 960 pixels.  The part of that image that contains the sky is usually smaller and round, possibly with the top and bottom cut off.  If you have a large monitor you may wish to increase that size.

To change the maximum size of the image displayed:
* If the website is on your Pi, get into the `/var/www/html/allsky` directory.  If the website is on a remote server get into the `allsky` directory.
* Change both occurrences of **max-width: 960px** in the `allsky.css` file to the image size you want.
* Refresh your browser by pressing Shift-F5.
* If you set **RESIZE_UPLOADS="true"** in `allsky/config/config.sh` that size should be the same or greater than the size of the **max-width** value you set above.

***
## Centering the overlay

> NOTE: Getting the overlay to be placed over the sky image in the correct size and orientation is a trial-and-error effort and takes time.

* Change the **width** and **height** in `virtualsky.json`.  These should be roughly the size of the circular portion of the image your lens produces (not the whole image).  At night it can be difficult to determine where the border of the lens image is, so this step may be easier during the day.
* In `allsky.css`, search for **#starmap_container**.  Increase **height** - start setting it to the height of the size of the image you uploaded to the website.  If it's not large enough, the overlay will be cut off at the bottom.
* Center the overlay, then make it the correct size:
  * THE FOLLOWING HASN'T BEEN TESTED YET:
  * Determine the center of the lens image (not the center of the sensor).
  * Remember where the center is - possibly measure it from the top and side of your monitor.
  * Set `"keyboard":true` in `virtualsky.json`.
  * Refresh your browser and get into the overlay.
  * With the mouse on the overlay, press `z` to toggle the Az/El gridlines so you can easily see where the center of the overlay currently is.
  * Modify the **overlayOffsetLeft** and **overlayOffsetTop** settings to get the overlay center to match the center of the lens image. NOTE: You may need to add those variables and delete the **overlaySize** variable (which assumed a square overlay).
  * Modify **overlayWidth** and **overlayHeight** so the overlay is the correct size.  You may need to re-center the overlay as you do this.
* Rotate the overlay to match the stars.  Increasing the **az** in `config.js` rotates the overlay clockwise.


### Tips:
* Increase the opacity of the overlay.  In `allsky.css`, search for **opacity** and increase it up to 1.0 (pure white).  It makes it easier to see the overlay.
* Optionally set **showOverlayAtStartup** in `config.js` to true.  It will eliminate the need to manually display the overlay every time you refresh the screen.
* Set **constellationlabels**, **showgalaxy**, and **gridlines_eq** to **false** in `virtualsky.json` so it's easier to compare the overlay with the actual sky.  Keeping **constellations** on can help identify stars, though.
* Setting **mouse** in `virtualsky.json` can be useful to allow you to rotate the sky overlay with the mouse.  This will give an indication if the overlay size and position are correct, and you just need to modify **az**.
* In your browser, press F12 and click the checkbox to disable the cache.  The two files you'll be editing often aren't re-read when you refresh your browser; checking this box will force a re-read.
* Have multiple windows open:
  ​* One to edit `config.js`
  ​* One to edit `virtualsky.json`
 ​ * A big one that shows the full-size of the image (whatever you will use instead of 960 pixels).