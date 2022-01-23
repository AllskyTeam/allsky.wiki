**This page contains miscellaneous tips that don't neatly fall into one of the other pages.**
***

### Reducing wear on your SDcard
<details><summary>Click here</summary>

SDcards have a limited number of writes they can handle before they wear out.  Although this is usually a very large number you may wish nonetheless to minimize writes to the SDcard.  One way to do this is by making Allsky's "tmp" directory a memory-based filesystem, i.e., instead of residing on the SDcard it resides in RAM memory.

**NOTE 1:** In order to do this you'll need enough free RAM memory, so this may not work well with systems with very limited memory, for example, 512 MB.

**NOTE 2:** The contents of this directory will be erased every time you reboot your Pi.  This should be ok since it's only used for temporary log files and to hold images as they come out of the camera, before they are stored in `allsky/images/DATE`

It's simple to create a memory-based filesystem:
~~~
sudo systemctl stop allsky     # Stop allsky
rm -fr allsky/tmp/*            # Delete everything in the directory, but not the directory itself
~~~
Add the following line to "/etc/fstab" (you'll need sudo for this):
~~~
tmpfs /home/pi/allsky/tmp tmpfs size=50M,user,noatime,lazytime,nodev,nosuid,mode=1777
~~~
Run:
~~~
sudo mount -a
~~~
You will now have a 50 MB memory-based filesystem on /home/pi/allsky/tmp.
You can make the filesystem any size you want, but 50 MB should be more than sufficient.
***
</details>

### Focusing
<details><summary>Click here</summary>

Try get your camera at least roughly focused during the day. It'll be easier to see your focus ring, and exposure duration will be much shorter. (#580)
***
</details>


### Allsky-website: adjust image size and constellation overlay
<details><summary>Click here</summary>

The default maximum width of the rectangular image from your camera that's displayed on the website is 960 pixels.  The part of that image that contains the sky is usually smaller and round, possible with the top and bottom cut off.  If you have a large monitor you may wish to increase that size.

To change maximum size of the image displayed:
* If the website is on your Pi, get into the `/var/www/html/allsky` directory.  If the website is on a remote server get into the `allsky` directory.
* Change both occurrences of **max-width: 960px** in the `allsky.css` file to the image size you want.
* Refresh your browser.  If the size doesn't change, press F12 in the browser, and on the right side, click on **Network**, then refresh the page.  If you don't see **Network** click on the **>>** to move the menu bar until you see it.
* If you set **RESIZE_UPLOADS="true"** in `allsky/config/config.sh` that size should be the same or greater than the size of the **max-width** value you set above.

If you display the constellation overlay, you'll notice it no longer fits the image.  To fix that:
* Change the **width** and **height** in `virtualsky.json`.  These should be roughly the size of the circular image your lens produces (not the whole image) and width and height should normally be the same value.  At night it can be difficult to determine where the border of the lens image is, so this step may be easier during the day.
* Change  **overlaySize** in `config.js` to the same as the previous step.
* In `allsky.css`, search for **#starmap_container**.  Increase **height** - start setting it to the height of the size of the image you uploaded to the website.  If it's not large enough, the overlay will be cut off at the bottom.
* Adjust **overlayOffssetLeft** and **overlayOffsetTop** in `config.js` as needed.
* Change **az** in `config.js` in needed.

Getting the overlay to be placed over sky image in the correct size and orientation is a trial-and-error effort and may take some time.

### Tips:
* Increase the opacity of the overlay.  In `allsky.css`, search for **opacity** and increase it up to 1.0 (pure white).  It makes it easier to see the overlay.
* Optionally set **showOverlayAtStartup: ** in `config.js`.  It will eliminate the need to manually display the overlay every time you refresh the screen.
* Set **constellationlabels**, **showgalaxy**, and **gridlines_eq** to **false** in `virtualsky.json` so it's easier to compare the overlay with the actual sky.  Keeping **constellations** on can help identify stars, though.
* In your browser, press F12 and click the checkbox to disable the cache.  The two files you'll be editing often aren't re-read when you refresh your browser; checking this box will force a re-read.
* Have multiple windows open:
  * One with where you are editing `config.js`
  * One where you are editing `virtualsky.json`
  * A big one that shows the full-size of the image (whatever you will use instead of 960 pixels).
* Get the size and placement of the overlay correct before dealing with the rotation (**az**).
* Increasing the **az** in `config.js` rotates the overlay clockwise.

***
</details>

### Pro-tip: install `gh` on your Pi so you can easily collaborate using Github Gists
<details><summary>Click here</summary>

Click [here](https://cli.github.com/) for the full details or download the latest release from [here](https://github.com/cli/cli/releases/latest). Once you have the Command Line Interface (CLI) installed, you can easily upload a script you wrote with something like:

* `gh gist create -d "a tool to find alien spaceships" < my_awesome_allsky_script.py`

or share logs using something like
* `journalctl --since 05:00 -u allsky | gh gist create`
* `gh gist create < log.txt`

***
</details>