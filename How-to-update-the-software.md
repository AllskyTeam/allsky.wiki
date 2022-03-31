# Steps to UPDATE the `allsky` and `allsky-portal` packages

## Preparation tasks:
* The following commands stop the AllSky service and empty the logs:
   ```
   sudo systemctl stop allsky
   sudo truncate -s 0 /var/log/allsky.log
   sudo truncate -s 0 /var/log/lighttpd/error.log
   ```

## Backup current files and settings:
* Backup the current `allsky` folder:
   ```shell
   cd
   mv allsky allsky.bak
   ```
*  If you have the WebUI installed:
   ```shell
   sudo cp -r /etc/raspap /etc/raspap.bak
   ```

## Re-install the "allsky" package:
* Go through the normal allsky installation:
   ```shell
   cd
   git clone --recursive https://github.com/thomasjacquin/allsky.git
   cd allsky
   ./install.sh
   ```
* Select a camera when prompted.
* At the prompt to reboot, type `no`. 

## Re-install the "allsky-portal" package, if already installed:
* Perform the normal allsky-portal install steps:
   ```shell
   cd ~/allsky
   sudo gui/install.sh
   ```
* On a re-installation you will normally not change the host name (it was changed on the initial installation), but you can.
* Select `yes` to reboot the Pi

## Configure the system:  
* **After rebooting**, go to the WebUI.
* Click on the `Camera Settings` link.  
* Enter your prior settings.
* Enter information into any **new** fields.
* Advanced users can click on the `Show advanced settings` button at the bottom of the page.  Advanced options are highlighted.
* When done, click on the `Save changes` button.
* Click on the `Editor` link.
* Select `config.sh` in the drop-down and update those options based on your prior settings.
* Enter information into any **new **fields.
* Do the same for the `ftp-settings.sh` file.
* Advanced users can enter code into the `endOfNight_additionalSteps.sh` drop-down entry that will be executed at the end of every night.


## Restore data:  
* Restore your darks from backup, if you have them:  
   ```shell
   cd
   mv allsky.bak/darks allsky/
   ```

* Optionally restore your images:  
   ```shell
   cd
   mv allsky.bak/images allsky/
   ```


## Finishing up:
* Restart the service:
   ```shell
   sudo systemctl restart allsky
   ```
* Check the log to ensure there are no issues
   ```
   tail -f /var/log/allsky.log
   ```

## Delete the backups after a day or two when you know things are going well.
* Remove the `allsky.bak` directory:
   ```shell
   cd
   rm -fr allsky.bak
   ```
* Remove the backup WebUI folder:
   ```shell
   sudo rm -fr /var/www/html.bak
   ```