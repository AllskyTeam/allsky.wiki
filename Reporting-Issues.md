If you have a QUESTION or want to suggest a NEW FEATURE, add a new Discussion via the link at the top of the page; do not submit an Issue.

If you found a BUG or something isn't working right, first look in the Discussions area and at existing Issues.
If no one has already reported the problem, create a new Issue.  The Allsky log file (`/var/log/allsky.log`) file is **extremely** useful in debugging problems so please attach it.  Before doing that, execute the following commands.

~~~
sudo systemctl stop allsky
# Change Debug Level to 4 in the WebUI
sudo truncate -s 0 /var/log/allsky.log   # clears out log file
sudo systemctl start allsky
~~~
Wait until the problem occurs, then attach `/var/log/allsky.log` (do not copy/paste it) to your issue.
The commands above will limit the log file to the time when you were having the problem, which makes it easier for us to find the problem.

In your description, please include the output of `cd ~/allsky; git log | head`.