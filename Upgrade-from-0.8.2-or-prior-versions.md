## This only applies if you are **upgrading** from a version _prior_ to 0.8.3.
**If you have never run Allsky before, or do not plan to use your prior settings, you can skip this page.**

Version 0.8.3 added some variables to `config_repo/config.sh.repo` that you **must** incorporate into `config/config.sh` file before running Allsky.

To do so:
~~~shell
sudo systemctl stop allsky     # Stop the Allsky service
# Upgrade the software, but do NOT restart it yet.
cd allsky/config
mv config.sh  config-OLD.sh     # Save your old settings
cp  ../config_repo/config.sh.repo  config.sh
~~~

Now copy your settings from `config-OLD.sh` to `config.sh`, except for these variables:
* `IMG_UPLOAD_FREQUENCY`: The default changed from "0' to "1" and "0" is no longer a valid value.  This variable determines how often an image is uploaded; for example, if you want every 5th image uploaded to save network bandwidth, use `IMG_UPLOAD_FREQUENCY=5`.
* `REMOVE_BAD_IMAGES` Now defaults to "true" since this helps decrease problems when creating startrails, keograms, and timelapse videos.  This only adds a couple seconds every time an image is saved so we recommend leaving it at "true".
* `IMG_PREFIX`: Do not copy - it's no longer used.

## Do NOT simply copy all the contents of the old file to the new one since other changes were made to the new file in addition to what's listed above.