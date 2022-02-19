# Steps to UPDATE the `allsky` and `allsky-portal` packages

## Note:
* Changes to `allsky` often impact `allsky-portal`.
* If you have the `allsky-portal` (the Web Interface) package installed, you should re-install it after updating `allsky` to keep the packages in sync.

## Preparation tasks:
* The following commands stop the AllSky service and empty the logs:
   ```
   sudo systemctl stop allsky
   sudo truncate -s 0 /var/log/allsky.log
   sudo truncate -s 0 /var/log/lighttpd/error.log
   ```

## Backup current files and settings:
* Rename the current `allsky` folder:
   ```
   cd
   mv allsky allsky.bak
   ```
*  If you have the WebUI installed:
   ```
   sudo cp -r /etc/raspap /etc/raspap.bak
   ```
* If you have "allsky-website" installed:
   ```
   sudo mv /var/www/html /var/www/html.bak
   ```

## Re-install the "allsky" package:
* Go through the normal allsky installation:
   ```
   cd
   git clone --recursive https://github.com/thomasjacquin/allsky.git
   cd allsky
   ./install.sh
   ```
* Select a camera when prompted.  Note that `auto` is no longer allowed.
* At the prompt to reboot, type `yes`. 

## Re-install the "allsky-portal" package (WebUI), if already installed:
* Perform the normal allsky-portal install steps:
   ```
   cd ~/allsky
   sudo gui/install.sh
   ```
* On a re-installation you will normally not change the host name (it was changed on the initial installation), but you can.
* Select `yes` to reboot the Pi

## Configure the system:  
* **After rebooting**, go to `http://new_host_name` where "new_host_name" is what was used in the step above.  This will open the WebUI.  
* Enter the default user name ("admin") and password ("secret").
* Click on the `Camera Settings` link.  
* Enter your prior settings.  _We will automate this step in the future._
* Enter information into any **new** fields.  _We will indicate new fields in the future._
* Advanced users can click on the `Show advanced settings` button at the bottom of the page.  Advanced options are highlighted.
* When done, click on the `Save changes` button.
* Click on the `Editor` link.
* Select `config.sh` in the drop-down and update those options based on your prior settings.  _We will automate this step in the future._
* Enter information into any **new **fields.  _We will indicate new fields in the future._
* Do the same for the `ftp-settings.sh` file.
* Advanced users can enter code into the `endOfNight_additionalSteps.sh` drop-down entry that will be executed at the end of every night.


## Restore data:  
* Restore your darks from backup, if you have them:  
   ```
   cd
   mv allsky.bak/darks allsky/
   ```

* Optionally restore your images:  
   ```
   cd
   mv allsky.bak/images allsky/
   ```

* Optionally restore your saved startrails, keograms, and timelapse (if you have "allsky-website" installed):
   ```
   new=/var/www/html/allsky
   cd /var/www/html.bak/allsky
   mv startrails/* ${new}/startrails
   mv keograms/* ${new}/keograms
   mv videos/* ${new}/videos
   ```


## Finishing up:
* Restart the service:
   ```
   sudo systemctl restart allsky
   ```
* Check the log to ensure there are no issues
   ```
   tail -f /var/log/allsky.log
   ```

## Delete the backups after a day or two when you know things are going well.
* Remove the `allsky.bak` directory:
   ```
   cd
   rm -rf allsky.bak
   ```
* Remove the backup WebUI `allsky-portal` folder:
   ```
   sudo rm -rf /var/www/html.bak
   ```