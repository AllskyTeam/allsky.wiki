The following tips assume you are using the latest version of AllSky.  If you are not, please upgrade.


### Your RPiHD camera stops taking pictures after a while
This issue is normally resolved by upgrading the firmware on your Pi by executing the following commands in a terminal window:

`sudo apt update`

`sudo apt full-upgrade`

`sudo shutdown - r now`

### You are seeing entries similar to the following in the system logs:

`Sep 15 17:44:28 Pi-Allsky kernel: [108641.695297] usb 1-1.5: reset high-speed USB device number 4 using dwc_otg`

You can ignore these messages.  They are caused by the ZWO software whenever video mode is turned on, which is either once every time you start the AllSky Software, or once ever image is taken, depending on your settings.

### Adding weather and other data to images
With ZWO cameras you can do this if you have a way to get that information into a text file.  The AllSky Software can read that file and overlay the information on your images.  See the `Extra Text File` setting in the WebUI or the `extratext `setting if not using the WebUI.

### Can't access the WebUI or the website
This is usually a settings issue.  Look in `/var/log/lighttpd/error.log` for clues to the problem.

### Uploads using FTP fail
The most common causes of FTP failures are:
* **Certificate errors**
  * `Host key verification failed`: on the Pi, ssh to your web server:  `ssh -p 22 username@host` (replacing "username" and "host" with the appropriate values).  The host will display a message and prompt for "yes" or "no".  Enter "yes".  This only needs to be done once for a given host.
  * `Certificate verification: certificate common name doesn't match requested host name "xyz.com"`: Add this to /etc/lftp.conf: `set ssl:check-hostname false`.  You will need to edit the file
  * `Certificate verification: Not trusted`: Add this to /etc/lftp.conf: `set ssl:verify-certificate no`.
  * If your Pi's IP address changes you may need to remove the previous key from your `~/.ssh/known_hosts` file.
* **Missing directories on the remote server**
  * YOU need to create the necessary directories on the FTP server.  For example, if `ftp-settings.sh` has `KEOGRAM_DIR=/allsky/keogram`, make sure your FTP server has a directory called `/allsky/keogram`.  Note that some FTP servers don't accept the leading "/" so you may need to set `KEOGRAM_DIR=allsky/keogram`.
* **Incorrect settings**
  * Make sure the values you entered into `ftp-settings.sh` are the same as what's on your FTP server, and the username and password are correct.  Try running `scripts/upload.sh` from the command line and see what messages it produces:
`Create a temporary file: echo hi > /tmp/test.txt`
`scripts/upload.sh /tmp/test.txt IMAGE_DIR test.txt    # where "IMAGE_DIR" is what's in your ftp-settings.sh file`

