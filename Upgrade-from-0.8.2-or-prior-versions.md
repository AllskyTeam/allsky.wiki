## This only applies if you are **upgrading** from a version _prior_ to 0.8.3 which was released on January 7, 2022.
**If you have never run Allsky before, or do not plan to use your prior settings, you can skip this page.**

Version 0.8.3 added some variables to `config_repo/config.sh.repo` that you **must** incorporate into `config/config.sh` file before running Allsky.
It also deleted a couple files so it's HIGHLY recommended that you do a complete re-install of the Allsky software.

### === Installing new Allsky software

~~~shell
sudo systemctl stop allsky     # Stop the Allsky service
sudo truncate -s 0 /var/log/allsky.log   # clean out the old log file
cd
mv allsky allsky.OLD   # Save the current software
git clone --recursive https://github.com/thomasjacquin/allsky.git  # puts the new software in "allsky"
cd allsky
./install.sh
# Select a camera when prompted.
# At the prompt to reboot, type "no".
~~~


### === Update config/config.sh

Copy your settings from `~/allsky-OLD/config/config.sh` to `allsky/config/config.sh`, **except** for these variables:
* **`IMG_DIR`**: The `image.jpg` file is now stored in "allsky/tmp" which required changing the `IMG_DIR` variable.  **If you have the Allsky website (the "allsky-website" package) installed on your Pi** set "imageName" in `/var/www/html/allsky/config.js` to  `imageName: "/current/tmp/image.jpg",`
* **`IMG_UPLOAD_FREQUENCY`**: The default changed from "0' to "1" and "0" is no longer a valid value.  This variable determines how often an image is uploaded; for example, if you want every 5th image uploaded to save network bandwidth, use `IMG_UPLOAD_FREQUENCY=5`.
* **`REMOVE_BAD_IMAGES`**: Now defaults to "true" since this helps decrease problems when creating startrails, keograms, and timelapse videos.  This only adds a couple seconds every time an image is saved so we recommend leaving it at "true".
* **`IMG_PREFIX`**: Do not copy - it's no longer used.  The name of the final image is now whatever you specify in the WebUI.

### Do NOT simply copy all the contents of the old file to the new one since other changes were made to the new file in addition to what's listed above.


### === Update config/ftp-settings.sh
If upgrading from version 0.7 or earlier, copy your settings from `~/allsky-OLD/scripts/ftp-settings.sh` to `allsky/config/ftp-settings.sh`.

If upgrading from version 0.8 or later, copy your settings from `~/allsky-OLD/config/ftp-settings.sh` to `allsky/config/ftp-settings.sh`.

### === Restore darks, if using them
~~~shell
mv ~/allsky-OLD/darks ~/allsky
~~~


### === Re-install the "allsky-portal" package (WebUI), if already installed:
~~~shell
cd ~/allsky
sudo gui/install.sh
# On a re-installation you will normally not change the host name (it was changed on the initial installation).
# Enter `yes` to reboot.  Allsky will start automatically.
~~~