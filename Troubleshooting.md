The following tips assume you are using the latest version of AllSky.  If you are not, please upgrade.


### Uploads using FTP fail
The most common causes of FTP failures are:
* **Certificate errors**
  * `Host key verification failed`: on the Pi, ssh to your web server:  `ssh -p 22 username@host` (replacing "username" and "host" with the appropriate values).  The host will display a message and prompt for "yes" or "no".  Enter "yes".  This only needs to be done once for a given host.
  * `Certificate verification: certificate common name doesn't match requested host name "xyz.com"`: Add this to /etc/lftp.conf: `set ssl:check-hostname false`.  You will need to edit the file using `sudo`.
  * `Certificate verification: Not trusted`: Add this to /etc/lftp.conf: `set ssl:verify-certificate no`.   You will need to edit the file using `sudo`.
  * If your Pi's IP address changes you may need to remove the previous key from your `~/.ssh/known_hosts` file.
* **Missing directories on the remote server**
  * YOU need to create the necessary directories on the FTP server.  For example, if `ftp-settings.sh` has `KEOGRAM_DIR=/allsky/keogram`, make sure your FTP server has a directory called `/allsky/keogram`.  Note that some FTP servers don't accept the leading "/" so you may need to set `KEOGRAM_DIR=allsky/keogram`.
* **Incorrect settings**
  * Make sure the values you entered into `ftp-settings.sh` are the same as what's on your FTP server, and the username and password are correct.  Try this from the command line and see what messages it produces:

      `echo hi > /tmp/test.txt`

      `scripts/upload.sh /tmp/test.txt IMAGE_DIR test.txt`

      Set `IMAGE_DIR` to what's in your `ftp-settings.sh` file.
      Running this will mention the file that contains the commands used during `lftp`.  You can also look in that file to make sure the username, password, and other information is correct.  If it's not, double check `ftp-settings.sh`.


### Timelapse is not created or Timelapse file is only 48kb
You may see a "malloc() failed" message or the timelapse creation simply dies with no message.
This is usually caused by a lack of memory or swap space.  Try the following, in this order:
1. Increase swap space, especially if you have a Pi Zero or Pi 3 or earlier which have limited memory.  Click [here](https://pimylifeup.com/raspberry-pi-swap-file/) for details.  2 GB of swap is a good amount.
2. Increase GPU memory.
   * `sudo apt-get install rpi-update`    # on Raspbian

   * `sudo rpi-update`
3. Decrease the `TIMELAPSEWIDTH `and `TIMELAPSEHEIGHT `variables in `config/config.sh`.
4. Bin your images 2x2.


### ZWO camera does not take pictures and ASI_ERROR_TIMEOUT messages in log
In prior versions of AllSky Software the camera's video mode was turned on when the AllSky Software started and was turned off when the Software stopped.  This meant the cameras was working all the time, even in between pictures, which resulted in a hotter camera.  Version 0.8 of the AllSky Software changed this to start video mode, take a picture, then stop video mode.  Although this resulted in a large decrease in sensor temperature, on some cameras it resulted in ASI_ERROR_TIMEOUTs which kept images from being saved.
If you are having these problems (an occasional message can be ignored) try the following, in this order:
1. Change the USB settings.  In the WebUI, click on the `Camera Settings` link and look for the `USB Bandwidth` setting.  Try increasing and decreasing it, and try turning `Auto USB Bandwidth` on and off.  If you are not using the WebUI, edit the `usb` and `autousb` settings in the `settings_ZWO.json` file and restart the service.
2. If you have a powered USB hub and easy access to your Pi, plug the hub into your Pi and a power source, and plug the camera into the hub.  The ASI_ERROR_TIMEOUT messages are sometimes caused by insufficient power going to the camera.
3. Revert to the pre-0.8 exposure method.  In the WebUI, click on the `Camera Settings` link.  At the bottom of the page click on the `Show advanced options` link and look for the `Version 0.8 Exposure` setting.  Set it to `No` and click on the `Save settings` button.  If you are not using the WebUI, edit the `newexposure` setting in the `settings_ZWO.json` file and restart the service.
3. The above two changes work for almost everyone.  If they don't work for you, do the following:

   `sudo systemctl stop allsky`

   `sudo rm -f /var/log/allsky.log`

   `sudo systemctl start allsky`

   Let it run until you notice you are not getting pictures.

   `sudo systemctl stop allsky`

   Create an Issue and attach (do not copy/paste) /var/log/allsky.log.


### Your RPiHD camera stops taking pictures after a while
This issue is normally resolved by upgrading the firmware on your Pi by executing the following commands in a terminal window:

`sudo apt update`

`sudo apt full-upgrade`

`sudo shutdown - r now`


### Your Pi 3B+ doesn't run the latest AllSky Software
It either hangs while booting with a camera connected or it gives ASI_ERROR_TIMEOUT messages when connecting the camera after booting.
If you are running the older "stretch" version of Linux, upgrade the GPU firmware:

`sudo apt-get install rpi-update`    # on Raspbian

`sudo rpi-update`


### You are seeing entries similar to the following in the system logs:

`Sep 15 17:44:28 Pi-Allsky kernel: [108641.695297] usb 1-1.5: reset high-speed USB device number 4 using dwc_otg`

You can ignore these messages.  They are caused by the ZWO software whenever video mode is turned on, which is either once every time you start the AllSky Software, or once ever image is taken, depending on your settings.


### After changing the file name or extension you no longer see images on the website
If you change the file name or extension (for example, from "image.jpg" to "myimage.jpg") update the `filename` value in `/var/www/html/allsky/config.js`.


###
You see messages in the log file about not being able to save a file because one is already being saved
png files can take 10 or more seconds to save because there is no hardware support for them, so your `exposure time + delay` should be at least 10 seconds or else you'll get lots of these messages.
You may also see these messages if the delay between images is too short, e.g., less than a second.  This often means the software is trying to read a file after it's been deleted but before it's been re-created, or is trying to read the file while it's being written to.
You can also look in /var/log/lighttpd/error.log to see if there's a "file shrunk" message which means that while the web server was reading the file it shrunk in size.
In any case, increase your delay.  If you have an extremely slow SD card you could try replacing it with a faster one.

### Adding weather and other data to images
With ZWO cameras you can do this if you have a way to get that information into a text file.  The AllSky Software can read that file and overlay the information on your images.  See the `Extra Text File` setting in the WebUI or the `extratext `setting if not using the WebUI.


### Can't access the WebUI or the website
This is usually a settings issue.  Look in `/var/log/lighttpd/error.log` for clues to the problem.

