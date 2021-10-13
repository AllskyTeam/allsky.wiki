# Notes that will eventually go into a "how to update" page.

### Preparation tasks:  
* `sudo service allsky stop`  # stops the AllSky service
* `sudo rm -f /var/log/allsky.log`  # AllSky logs
* `sudo rm -f /var/log/lighttpd/error.log`  # web server logs


### Backup current settings:  
* `cd`
* `mv allsky allsky.bak`
*  If you have the WebUI installed
   * `sudo mv /etc/raspap /etc/raspap.bak`
*  If you have allsky-website installed:
   * `sudo mv /var/www/html /var/www/html.bak`


### Install "allsky" package:  
* `cd`
* `git clone --recursive https://github.com/thomasjacquin/allsky.git`
* `cd allsky`
* `./install.sh`
* At the prompt for primary camera type, select an option.  Note that "auto" is no longer allowed.
* At the prompt to reboot, type `yes`. 


### Install "allsky-portal" package (administrative WebUI, previously called "GUI"):
* `cd ~/allsky`
* `sudo gui/install.sh [new_host_name]`
* Enter `yes` to reboot

By default, your Pi will renamed to "allsky".  If you want to change the name, or you have multiple Pi's, specify a different name for `new_host_name`.


### Configure the system:  
* In a web browser window, go to `http://new_host_name` where "new_host_name" is what was used in the step above.  This will open the WebUI.  
* Enter the default user name ("admin") and the password ("secret").
* Click on the `Camera settings` link.  
* Enter your settings based on what you used to have.  We plan to automate this step in the future.
* Enter information into any new fields.  We plan to indicate new fields in the future.
* Advanced users can click on the `Show advanced settings` button at the bottom of the page.  Advanced options are highlighted.
* When done, click on the `Save settings` button.
* Click on the `Editor` link.
* Select `config.sh` in the drop-down and update those options based on what you used to have.  We plan to automate this step in the future.
* Enter information into any new fields.  We plan to indicate new fields in the future.
* Do the same for the `ftp-settings.sh` file.
* Advanced users can enter code into the `endOfNight_additionalSteps.sh` drop-down entry that will be executed at the end of every night.


### Restore data:  
Restore your darks from backup, if you have them:  
* `cd`
* `mkdir allsky/darks`
* `cp -R allsky.bak/darks allsky`

Optionally restore your images:  
* `cd`
* `mv allsky.bak/images allsky`  

Optionally restore your saved startrails, keograms, and timelapse (if you have allsky-website installed):
~~~
* new=/var/www/html/allsky
* cd /var/www/html/bak/allsky
* mv startrails/*.jpg  startrails/thumbnails  $new/startrails
* mv keograms/*.jpg  keograms/thumbnails  $new/keograms
* mv videos/*.mp4  videos/thumbnails  $new/videos
~~~


### Restart the service:  
* `sudo service allsky restart`
* Check `/var/log/allsky.log` to ensure there are no issues:  `tail -f /var/log/allsky.log`.


Delete the backups after a day or two when you know things are going well.