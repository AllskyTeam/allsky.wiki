If you have a QUESTION or want to suggest a NEW FEATURE, add a new Discussion via the link at the top of the page; do not submit an Issue.

If you found a BUG or something isn't working right, first look in the Discussions area and at existing Issues.
If no one has already reported the problem, create a new Issue.  The Allsky log file (`/var/log/allsky.log`) file is **extremely** useful in debugging problems so please attach it.  Before doing that, execute the following commands which will limit the log file to the time when you were having the problem, making it easier for us to find the problem:
~~~
sudo systemctl stop allsky     # Stop the allsky service
sudo truncate -s 0 /var/log/allsky.log   # clears out log file
# Do NOT restart the service yet
~~~
Change `Debug Level` to 4 in the WebUI.  It is an "advanced" option so go to the bottom of the "Camera settings" page and click on "Show advanced options...".  `Debug Level` is near the bottom.  After changing it, click on the "Save changes" button.  This will restart the service.

**Wait until the problem occurs, then attach `/var/log/allsky.log` (do _not_ copy/paste it) to your Issue in GitHub.**

In your description, please include the output of `cd ~/allsky; git log | head`.