**This page contains miscellaneous tips that don't neatly fall into one of the other pages.**
***

### Reducing wear on your SDcard
<details><summary>Click here</summary>

SDcards have a limited number of writes they can handle before they wear out.  Although this is usually a very large number you may wish nonetheless to minimize writes to the SDcard.  One way to do this is by making Allsky's "tmp" directory a memory-based filesystem, i.e., instead of residing on the SDcard it resides in RAM memory.

**NOTE 1:** In order to do this you'll need enough free RAM memory, so this may not work well with systems with very limited memory, for example, 512 MB.

**NOTE 2:** The contents of this directory will be erased every time you reboot your Pi.  This should be ok since it's only used for temporary log files and to hold images as they come out of the camera, before they are stored in `allsky/images/DATE`

It's simple to create a memory-based filesystem:
~~~
sudo systemctl stop allsky     # Stop allsky
rm -fr allsky/tmp/*            # Delete everything in the directory, but not the directory itself
~~~
Add the following line to "/etc/fstab" (you'll need sudo for this):
~~~
tmpfs /home/pi/allsky/tmp tmpfs size=50M,user,noatime,lazytime,nodev,nosuid,mode=1777
~~~
Run:
~~~
sudo mount -a
~~~
You will now have a 50 MB memory-based filesystem on /home/pi/allsky/tmp.
You can make the filesystem any size you want, but 50 MB should be more than sufficient.
***
</details>

### Focusing
<details><summary>Click here</summary>

Try get your camera at least roughly focused during the day. It'll be easier to see your focus ring, and exposure duration will be much shorter. (#580)
***
</details>


### Allsky-website: adjust image size
<details><summary>Click here</summary>

Adjusting the image size that appears on the allsky-website page is tricky, because the constellation overlay doesn't adjust its size when the image size changes.  To change the image size, change the width and height in `/var/www/html/allsky/virtualsky.json` (or wherever the file is on your server).

If that doesn't help, change the couple occurrences of `max-width: 960px` in the "allsky.css" file.

To change the overlay size, edit `overlaySize` in `/var/www/html/allsky/config.js`.  The size and rotation need to be adjusted manually to match the image size.  This is a trial-and-error effort and may take some time.

**THIS NEEDS TO BE TESTED**

***
</details>

### Pro-tip: install `gh` on your Pi so you can easily collaborate using Github Gists
<details><summary>Click here</summary>

Click [here](https://cli.github.com/) for the full details or download the latest release from [here](https://github.com/cli/cli/releases/latest). Once you have the Command Line Interface (CLI) installed, you can easily upload a script you wrote with something like:

* `gh gist create -d "a tool to find alien spaceships" < my_awesome_allsky_script.py`

or share logs using something like
* `journalctl --since 05:00 -u allsky | gh gist create`
* `gh gist create < log.txt`

***
</details>