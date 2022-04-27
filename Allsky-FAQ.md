# JUST STARTING THIS
## If you have questions to add, please mention in the Discussions link above.

### The `/var/log/allsky.log` file is gone?  How do I get it back?
* Try restarting the software: `sudo systemctl restart allsky`.
* If that doesn't help, restart the software that controls the log files: `sudo systemctl restart syslog`.
* If that doesn't help, reboot the Pi.
* If that doesn't help, wait until tomorrow - sometimes the log file mysteriously reappears after midnight.
Note this is NOT an Allsky problem since it also happens with other services.

### After starting Allsky, all I get is "Allsky software is starting up"
Most likely Allsky is dropping all images for being overly dark or overly bright due to inappropriate settings.
Check the log to see what it says by running `tail -f /var/log/allsky.log` in a terminal window.

If you are using **manual** exposure/gain try adjusting those values.

If you are using **auto** exposure/gain, the starting values are what you specified as the manual values, and it may take several exposures for the software to home in on the best exposure.  While it's doing that, you'll see the "Allsky software is starting up" message.  This is normal.
If, however the message remains after several minutes follow the instructions [here](https://github.com/thomasjacquin/allsky/wiki/Reporting-Issues) and submit the log file.

You can also temporarily set `REMOVE_BAD_IMAGES="false"` in ~/allsky/config/config.sh to see what the incorrectly exposed images look like - this might give you an idea as to the problem.