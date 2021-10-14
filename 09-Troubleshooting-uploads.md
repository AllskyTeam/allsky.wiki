The following tips assume you are using the latest version of AllSky.  If you are not, please upgrade.

***
### Uploads using FTP/SFTP fail
The most common causes of FTP/SFTP failures are:
* **Certificate errors**
  * `Host key verification failed`: on the Pi, ssh to your remote server:  `ssh -p 22 username@host` (replacing "username" and "host" with the appropriate values).  The host will display a message and prompt for "yes" or "no".  Enter "yes".  This only needs to be done once for a given host.
  * `Certificate verification: certificate common name doesn't match requested host name "xyz.com"`: There are two ways to fix this:
     1. Create a file called `~/.lftprc` and add `set ssl:check-hostname false` to it.
     2. Set the `LFTP_COMMANDS` variable in `ftp-settings.sh` to `set ssl:check-hostname false`.
     If you expect to execute `lftp` manually the first method is better, otherwise use the second method so all your configuration changes are in one place.
  * `Certificate verification: Not trusted`: Add `set ssl:verify-certificate no` to `LFTP_COMMANDS` or the `~/.lftprc` file as above.
  * If your Pi's IP address changes you may need to remove the previous key from your `~/.ssh/known_hosts` file.
* **Missing directories on the remote server**
  * YOU need to create the necessary directories on the remote server.  For example, if `ftp-settings.sh` has `KEOGRAM_DIR=/allsky/keogram`, make sure your remote server has a directory called `/allsky/keogram`.  Note that some servers don't accept the leading "/" so you may need to set `KEOGRAM_DIR=allsky/keogram`.
* **Incorrect settings**
  * Make sure the values you entered into `ftp-settings.sh` are the same as what's on your FTP server, and the username and password are correct.  Single quotes in the password can cause a problem.

**Still having problems uploading?**  
Try this from the command line and see what messages it produces (replace `IMAGE_DIR` with what's in your `ftp-settings.sh` file):  
   * `echo hi > /tmp/test.txt`  
   * `scripts/upload.sh /tmp/test.txt IMAGE_DIR`    
This should upload the `/tmp/test.txt` file to the same directory where your images go.
Running it will create the `lftp_cmds.txt` file that contains the commands used during `lftp`.
Look in that file to make sure the username, password, and other information are correct.  If not, fix them in `ftp-settings.sh`.

To see lftp messages line-by-line, enter `lftp `followed by `enter`, then copy each line from the `lftp_cmds.txt` and paste into the terminal window.


***
### Timelapse is not created
You may see a "malloc() failed" message or the timelapse creation simply dies with no message or the timelapse file may only be 48kb large.
This is usually caused by a lack of memory or swap space.  Try the following, in this order:
1. Increase swap space, especially if you have a Pi Zero or Pi 3 or earlier which have limited memory.  Click [here](https://pimylifeup.com/raspberry-pi-swap-file/) for details.  2 GB of swap is a good amount.
2. Increase GPU memory.
   * `sudo apt-get install rpi-update`    # on Raspbian  
   * `sudo rpi-update`
3. Decrease the `TIMELAPSEWIDTH `and `TIMELAPSEHEIGHT `variables in `config/config.sh`.
4. Bin your images 2x2.


***
### Images aren't saved due to ASI_ERROR_TIMEOUT
In prior versions of AllSky Software the ZWO camera's video mode was turned on when the AllSky Software started and was turned off when the Software stopped.  This meant the cameras was working all the time, even in between pictures, which resulted in a hotter camera.  Version 0.8 of the AllSky Software changed this to start video mode, take a picture, then stop video mode.  Although this resulted in a large decrease in sensor temperature, on some cameras it resulted in ASI_ERROR_TIMEOUTs which kept images from being saved.
If you are having these problems (an occasional message can be ignored) try the following, in this order:
1. Change the USB settings.  In the WebUI, click on the `Camera Settings` link and look for the `USB Bandwidth` setting.  Try increasing and decreasing it, and try turning `Auto USB Bandwidth` on and off.  If you are not using the WebUI, edit the `usb` and `autousb` settings in the `settings_ZWO.json` file and restart the service.
2. If you have easy access to your Pi:
   * Move the camera to a different port or from a USB 2 port to USB 3 or vice versa.
   * If you have a powered USB hub plug the hub into your Pi and a power source, and plug the camera into the hub.  The ASI_ERROR_TIMEOUT messages are sometimes caused by insufficient power going to the camera.
3. Revert to the pre-0.8 exposure method.  In the WebUI, click on the `Camera Settings` link.  At the bottom of the page click on the `Show advanced options` link and look for the `Version 0.8 Exposure` setting.  Set it to `No` and click on the `Save settings` button.  If you are not using the WebUI, edit the `newexposure` setting in the `settings_ZWO.json` file and restart the service.
3. The above changes work for almost everyone.  If they don't work for you, do the following:  
   * `sudo systemctl stop allsky`  
   * `sudo rm -f /var/log/allsky.log`  
   * `sudo systemctl start allsky`  
   * Let it run until you notice you are not getting pictures.  
   * `sudo systemctl stop allsky`  
   * Create an Issue and attach (do not copy/paste) /var/log/allsky.log.


***
### RPiHD camera stops taking pictures
This issue is normally resolved by upgrading the firmware on your Pi by doing the following:  
   * `sudo apt update`  
   * `sudo apt full-upgrade`  
   * `sudo shutdown - r now`


***
### Pi 3B+ doesn't run the latest AllSky Software
It either hangs while booting with a camera connected or it gives ASI_ERROR_TIMEOUT messages when connecting the camera after booting.
If you are running the older "stretch" version of Linux, upgrade the GPU firmware:  
   * `sudo apt-get install rpi-update`    # on Raspbian  
   * `sudo rpi-update`


***
### USB reset messages in system logs
You can ignore entries similar to the following in the system logs:  
`Sep 15 17:44:28 Pi-Allsky kernel: [108641.695297] usb 1-1.5: reset high-speed USB device number 4 using dwc_otg`

They are caused by the ZWO software whenever video mode is turned on, which is either once every time you start the AllSky Software, or every time and image is taken, depending on your settings.


***
### After changing the file name you no longer see images on the website
If you change the file name or extension (for example, from "image.jpg" to "myimage.jpg") update the `filename` value in `/var/www/html/allsky/config.js`.  
This also happens if you change the extension, for example, from "image.jpg" to "image.png".

***
### Can't save image because one is already being saved.
This message appears in the log file when the time to save an image is more than the time to take an image plus the delay between images.
For example, if it takes 10 seconds to save an image but your exposure time is 1 second and your delay between exposures is 2 seconds (for a total of 3 seconds), the software will try to save the second picture while the first one is still being saved.
png files can take 10 or more seconds to save on a Pi 4 because there is no hardware support for them.
You may also see these messages if the delay between images is too short, e.g., less than a second.
There may be "file shrunk" messages in `/var/log/lighttpd/error.log` which means that a file shrunk in size while the web server was reading it.
To fix this, increase your delay or save to jpg format instead of png.
If you have an extremely slow SD card you could also try replacing it with a faster one.


***
### Can't access the WebUI or the website
This is usually a settings issue.  Look in `/var/log/lighttpd/error.log` for clues to the problem.


***
### Images are too light or too dark
Depending on what camera you have, you can try adjusting the `Gain`, `Brightness`, `Exposure` and `Bin`.
There are separate exposure-related settings for daytime and nighttime, so make sure you pick the right ones.
During the day you'll normally use `Bin: 1x1` (i.e., binning off), and `Gain: 0` since images are bright enough that you don't need those settings.  If your images are too dark using auto exposure and the exposure length doesn't increase, it may be hitting the maximum exposure limit.  You can set it on the WebUI page but note that ZWO cameras usually have a maximum auto exposure length of 60 seconds.


***
### Images flicker in brightness
Daytime auto exposures use an AllSky algorithm that looks at part of the image (called the `histogram box`) to determine the average brightness, and adjusts exposure to keep the brightness within an acceptable range.  By default the histogram box is centered on the image.  If your camera is positioned such that the Sun or Moon go through that box, your images may flicker, especially if there are clouds outside.  If that's the case, try moving the histogram box to one of the corners (but be sure it's within the image the camera lens produces and NOT in the black border).  You can also try adjusting the histogram box size - it should be around 15% of the width of the camera sensor in pixels.  For a sensor that's 1000 pixels wide, a histogram box of 150 pixels wide is a good place to start.

The exposure algorithm is good but may need some tuning and we will be looking at ways to improve it.